# AI Systems, Cloudflare Edge Infrastructure & Agent Governance

A sanitized public showcase of the **Cloudflare Edge + Remote MCP + Multi-Agent Governance** ecosystem I built from scratch in **12 days** (November 18–30, 2026)—starting from zero prior programming background.

All metrics below are verified directly from Cloudflare Workers & D1 GraphQL Analytics across **November 18 – December 1, 2026**.

---

## Verified Production Telemetry (18 Nov – 1 Dec 2026)

| Metric | Production Value |
| :--- | :--- |
| **Total Edge Requests** | **14,400 requests** (+ 1,004 outbound subrequests) |
| **Runtime Error Rate** | **0 errors (100% success rate)** |
| **Median Edge CPU Latency (p50)** | **0.62 ms – 2.72 ms** across all 4 Workers |
| **Total D1 Queries Executed** | **6,679 queries** (6,386 reads · 293 writes) |
| **Total D1 Rows Processed** | **72,846 rows read · 948 rows written** |
| **Live Cloudflare Services** | **4 Workers · 1 Full-Stack Pages App · 3 D1 Databases · 1 KV Namespace · 2 Zero Trust Access Apps** |
| **Database Engineering** | **15 SQL indexes · 15 SQLite triggers · SQLite FTS5 full-text search · D1 migrations** |
| **Automated Test Discipline** | **18 test suites (142 passing unit & integration tests)** + CI prod-guard scripts |

---

## System Topology (Sanitized)

```mermaid
flowchart TB
    subgraph Clients["AI & Web Clients"]
        C1["AI Chat & Coding Agents (Parallel Sessions)"]
        C2["Web / iPadOS / Mobile Browser"]
    end

    subgraph EdgeSecurity["Security & Auth Edge Layer"]
        ZT["Cloudflare Zero Trust Access (RS256 JWT + JWKS Rotation)"]
        OAUTH["OAuth 2.1 + Dynamic Client Registration (RFC 8414 / 9728)"]
    end

    subgraph Workers["Cloudflare Workers & Pages (Smart Placement)"]
        W1["personal-life-mcp\n(Write Plane · Streamable HTTP MCP)\n7,790 req · 0 err · p50 0.71 ms"]
        W2["ortoblanchon\n(Read-Only CQRS Companion · React 19 + Hono)\n1,662 req · 0 err · p50 2.72 ms"]
        W3["research-mcp-server\n(11 Academic MCP Tools)\n3,971 req · 0 err · p50 0.62 ms"]
        W4["artcraft-mcp-gateway\n(OAuth 2.1 Reverse Proxy + /preview/ Bridge)\n977 req · 715 subreq · 0 err · p50 1.44 ms"]
        P1["antigravity-prompt-studio\n(Pages + Functions · 8 Prod Deploys)"]
    end

    subgraph Data["Cloudflare Edge Data & Bindings"]
        D1A[("D1: personal-life-db\n5 tables · 7 indexes · 12 data_rev triggers\n72,120 rows read")]
        D1B[("D1: academic-research-db\nFTS5 + 3 triggers + api_cache + 4 indexes")]
        D1C[("D1: prompt-studio-db\n2 tables · 4 indexes · 19 custom presets")]
        KV[("KV: artcraft-mcp-config\nOAuth clients, tokens & upstream state")]
        BR["Cloudflare Browser Rendering\n(Streaming PDF A4 Export)"]
    end

    C1 -->|Streamable HTTP| W1
    C1 -->|Streamable HTTP| W3
    C1 -->|OAuth 2.1 + DCR| OAUTH --> W4
    C2 -->|Zero Trust| ZT --> W2
    C2 -->|Zero Trust| ZT --> P1

    W1 -->|Write + DDL| D1A
    W2 -->|SELECT-Only + ETag 304| D1A
    W2 --> BR
    W3 -->|FTS5 + Cache| D1B
    W4 --> KV
    P1 --> D1C
```

---

## Repository Index

| Category | Path | What It Demonstrates |
| :--- | :--- | :--- |
| **Cloudflare Architecture** | [`architecture/cloudflare-edge-ecosystem.md`](./architecture/cloudflare-edge-ecosystem.md) | Deep dive into all 4 Workers, 1 Pages app, 3 D1 schemas (indexes, triggers, FTS5), Zero Trust RS256 auth, OAuth 2.1 DCR gateway, and live telemetry. |
| **Repo-Level Guardrails** | [`AGENTS.md`](./AGENTS.md) | Hard invariants enforced on every coding agent: mandatory pre-edit schema read (`SCHEMA.md`), strict `SELECT`-only CQRS boundary, same-commit doc sync, and 4-step pre-deploy verification gate. |
| **Write-Time Semantic Indexing** | [`skills/vault-archiver/SKILL.md`](./skills/vault-archiver/SKILL.md) | Anti-drift write contract for Remote MCP servers: preview-first context budgeting, deduplication (`update` vs `create`), canonical `kebab-case` tags, uniform `snake_case` metadata, and validated `[[wikilink]]` graph edges. |
| **Strict JSON Schema Enforcement** | [`skills/structured-telemetry-logger/SKILL.md`](./skills/structured-telemetry-logger/SKILL.md) | Deterministic 7-key JSON schema contract preventing unmapped UI fallback bugs and enforcing calculated metrics across LLM sessions. |
| **Multimodal MCP Bridge** | [`skills/artcraft-mcp-preview-viewer/SKILL.md`](./skills/artcraft-mcp-preview-viewer/SKILL.md) | Reliable visual inspection bridge for MCP clients that strip binary image blocks, paired with the Cloudflare OAuth 2.1 Gateway `/preview/` endpoint. |

---

## Why This Pattern Scales to Business Operations

1. **Parallel Sessions Without Context Drift:** Multiple AI agents can ship features, query APIs, or log operational records concurrently without corrupting shared D1 schemas or fragmenting taxonomies.
2. **CQRS Read/Write Isolation:** Analytical dashboards remain strictly `SELECT`-only with O(1) `data_rev` ETag 304 caching and isolate-level LRU caches; all mutations pass through validated MCP endpoints.
3. **Production-Grade Edge Performance at Zero Server Overhead:** Smart Placement, SQLite composite indexes, FTS5, and streaming PDF passthrough keep median CPU time under 3 ms without managing VMs.

> **Sanitization Policy:** Private production subdomains (`<WORKER_URL>`), database UUIDs (`<D1_DATABASE_ID>`), secrets/tokens, and personal dataset contents have been omitted or replaced with clean placeholders while preserving exact production architecture and verified Cloudflare telemetry.
