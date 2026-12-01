# Cloudflare Edge & MCP Ecosystem — Technical Architecture

This document summarizes the live Cloudflare infrastructure built and deployed between **November 18 and November 30, 2026** (verified via Cloudflare Workers & D1 GraphQL Analytics on December 1, 2026).

---

## 1. Service Inventory & Verified Analytics

| Service | Runtime & Bindings | Versions / Deploys | Requests (18 Nov – 1 Dec) | Subrequests | Errors | CPU p50 / p99 |
| :--- | :--- | :--- | ---: | ---: | ---: | :--- |
| **`personal-life-mcp`** | Worker (Smart Placement) + D1 (`personal-life-db`) + Observability | 10 versions | 7,790 | 0 | 0 | 0.71 ms / 4.74 ms |
| **`research-mcp-server`** | Worker (Smart Placement) + D1 (`academic-research-db`) + Observability | 4 versions | 3,971 | 15 | 0 | 0.62 ms / 2.13 ms |
| **`ortoblanchon`** | Worker (Smart Placement) + Static Assets + D1 + Browser Rendering + Zero Trust + Gemini Proxy | 10 versions | 1,662 | 274 | 0 | 2.72 ms / 290.66 ms |
| **`artcraft-mcp-gateway`** | Worker + KV (`artcraft-mcp-config`) + OAuth 2.1 DCR | 5 versions | 977 | 715 | 0 | 1.44 ms / 9.28 ms |
| **`antigravity-prompt-studio`** | Cloudflare Pages + Pages Functions + D1 (`prompt-studio-db`) + Zero Trust | 8 prod deploys | Live | — | — | — |
| **Total** | **4 Workers · 1 Pages · 3 D1 · 1 KV · 2 Zero Trust Apps** | **37 deploys/versions** | **14,400** | **1,004** | **0** | **< 3 ms p50** |

---

## 2. Deep Dive per Production System

### A. `artcraft-mcp-gateway` — OAuth 2.1 MCP Reverse Proxy & Visual Preview Bridge
* **Purpose:** Exposes a local desktop Live GUI Bridge (PhotoCraft, VectorCraft, FigCraft, FilmCraft, CADCraft, etc.) securely to remote AI clients over the public internet.
* **Implemented Standards & Routes:**
  * RFC 9728 & RFC 8414 Discovery: `/.well-known/oauth-protected-resource`, `/.well-known/oauth-protected-resource/mcp`, `/.well-known/oauth-authorization-server`, `/.well-known/openid-configuration`.
  * Full OAuth 2.1 Flow: Dynamic Client Registration (`/oauth/register`), authorization consent (`/oauth/authorize`), token issuance & refresh (`/oauth/token`).
  * Dynamic Upstream Routing: `/admin/upstream` persists active tunnel/origin configuration in Cloudflare KV (`artcraft-mcp-config`).
  * Temporary Visual Asset Bridge: `/preview/<id>.<ext>` serves short-lived canvas renders so sandboxed AI clients can inspect visual edits even when an MCP host strips binary image payloads.
* **Performance:** Handled **977 requests** and **715 proxied subrequests** in its first 24 hours with **0 errors** and **1.44 ms p50 CPU**.

---

### B. `research-mcp-server` — Multi-Source Academic Literature & FTS5 Knowledge Server
* **Purpose:** Gives any MCP-compatible AI agent direct programmatic access to scholarly APIs paired with a persistent, full-text searchable research vault.
* **11 Exposed MCP Tools:**
  * Literature Discovery: `search_openalex`, `get_openalex_work`, `search_doaj`, `search_hal`, `search_books`, `build_mandumah_sdl_link`.
  * Persistent Research Notes CRUD: `save_research_note`, `search_research_notes`, `update_research_note`, `delete_research_note`, `list_research_topics`.
* **Storage & Indexing (`academic-research-db`):**
  * **SQLite FTS5 Virtual Table:** `research_notes_fts` kept automatically synchronized via 3 triggers (`research_notes_ai`, `research_notes_au`, `research_notes_ad`).
  * **API Response Caching:** `api_cache` table indexed by expiration (`idx_api_cache_expires`) and provider (`idx_api_cache_provider_type`) to cut redundant upstream API calls.
  * **Managed Migrations:** Tracked via `d1_migrations`.
* **Performance:** **3,971 requests**, **0 errors**, **0.62 ms p50 CPU**.

---

### C. `personal-life-mcp` + `ortoblanchon` — CQRS Edge Architecture (Write Plane vs. Read Plane)
Instead of mixing write mutations and heavy dashboard analytics inside one monolithic app, the system splits cleanly into two Cloudflare Workers sharing a single D1 database (`personal-life-db`):

1. **Write Plane (`personal-life-mcp`):**
   * Owns all DDL, schema migrations, and write operations via Streamable HTTP MCP.
   * Maintains **12 SQLite triggers** (`data_rev_*_ai/au/ad` across 4 domain tables) that increment monotonic revision counters in `data_rev` on every mutation.
   * Enforces write-time `content_hash` and `updated_at` computation to enable O(1) client delta-sync manifests.
   * **Performance:** **7,790 requests**, **0 errors**, **0.71 ms p50 CPU**.

2. **Read Plane (`ortoblanchon` v2.0.0 — *Atelier Taktil*):**
   * **Strictly `SELECT`-only** (`AGENTS.md` invariant verified by automated SQL assertions in tests).
   * **Security:** Fail-closed Cloudflare Zero Trust Access middleware verifying `Cf-Access-Jwt-Assertion` via native **WebCrypto RS256** (`crypto.subtle`) with JWKS key-rotation edge-cache bypass and bounded per-isolate verified-JWT LRU cache (`max 32`, TTL `<= 5 min`).
   * **Multi-Layer Caching & Local-First Sync:**
     * Deterministic `ETag` (`ov-*`, `r*`, `vg-*`, `ve-*`, `wo-*`, `nu-*`, `rc-*`) with O(1) `304 Not Modified` short-circuit against `data_rev`.
     * Bounded in-isolate JSON & active direct-graph caches (`createBoundedStringCache`).
     * Browser-side **IndexedDB v3** (`meta`, `entries`, `ai_cache`, `embeddings`) synchronized via delta-sync inside a dedicated **Web Worker**.
   * **5-Layer Knowledge Graph & Hybrid Search:** Direct wikilinks (`[[...]]`), shared tags, normalized entities (with Arabic/Latin honorific & patronymic parsing), unlinked mentions, and optional **Layer-5 Semantic Graph** (768-dim cosine similarity via Gemini proxy).
   * **Streaming PDF Reports:** Uses Cloudflare **Browser Rendering** (`env.BROWSER`) with `setJavaScriptEnabled: false`, SSRF request blocking (`rejectRequestPattern`), and zero-buffer `ReadableStream` passthrough.
   * **Observability & Quality:** Structured metadata-only JSON logs, 20% sampled distributed traces, query-string redaction, and **18 automated test suites (142 passing tests)**.

---

### D. `antigravity-prompt-studio` — Full-Stack Internal Creative Tool
* **Stack:** React + Vite on **Cloudflare Pages**, backed by **Pages Functions** and **D1 (`prompt-studio-db`)**, protected by **Cloudflare Zero Trust Access** (24h session policy).
* **Purpose:** Internal studio tool built on Day 2 of the sprint (8 production deployments across 17 hours) storing structured project states and **19 custom presets** for programmatic video & storyboard generation (Remotion + Google Flow pipeline).

---

## 3. Cloudflare D1 Database Engineering & Telemetry (18 Nov – 1 Dec 2026)

| Database | Tables | Indexes | Triggers | Read Queries | Write Queries | Rows Read | Rows Written |
| :--- | :---: | :---: | :---: | ---: | ---: | ---: | ---: |
| **`personal-life-db`** | 5 | 7 (incl. composite & partial) | 12 (`data_rev` sync) | 6,276 | 236 | 72,120 | 786 |
| **`academic-research-db`** | 3 + FTS5 | 4 (cache TTL + topic/date) | 3 (FTS5 sync) | 49 | 22 | 129 | 64 |
| **`prompt-studio-db`** | 2 | 4 (slug, status, category, updated) | 0 | 61 | 35 | 597 | 98 |
| **Total** | **10 + FTS5** | **15** | **15** | **6,386** | **293** | **72,846** | **948** |

### Selected Performance Optimizations Applied
* **Eliminating Full Table Scans:** Split cardio lookup SQL into 4 indexed `UNION ALL ... LIMIT 1` branches so `EXPLAIN QUERY PLAN` confirms `idx_workout_type_date` hits across all 4 branches.
* **Single-Pass Aggregation & Lazy Parsing:** Removed duplicate `SUM/COUNT` SQL queries in favor of single-pass JS aggregation on already-fetched day rows, and deferred `JSON.parse` on `metrics_json` until needed.
* **Single-Pass Dual Hashing:** Combined FNV-1a + DJB2 fingerprinting into a single character loop (`dualHashHex`) for deterministic 64-bit manifest fingerprints.
* **Fast-Path Unicode Word Boundaries:** Implemented numeric code-point fast paths for Latin-1 and Arabic characters (excluding diacritics `U+064B..U+065F`), verified against `/[\p{L}\p{N}]/u` with 100% parity across `U+0000..U+07FF` plus surrogate pairs.
