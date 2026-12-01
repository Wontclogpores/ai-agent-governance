# AI Agent Governance — Anti-Drift Contracts (`AGENTS.md` & `SKILL.md`)

Sanitized production governance contracts extracted from my **Cloudflare Workers + D1 + Remote MCP** ecosystem.

When running multiple AI coding and operational sessions in parallel across different clients, the main failure mode is not raw model intelligence—it is **context drift**: inconsistent JSON keys, accidental write queries against read-only apps, broken ETag caches, unlinked knowledge-graph nodes, or stripped binary payloads across MCP clients.

This repository shows how I solve that using two complementary contract layers:

| Layer | File | Purpose |
| :--- | :--- | :--- |
| **Repo-Level Guardrails** | [`AGENTS.md`](./AGENTS.md) | Hard invariants enforced on every coding agent before editing code: mandatory pre-edit schema read (`SCHEMA.md`), strict `SELECT`-only D1 boundary, same-commit schema sync, and pre-deploy verification gates (`test`, `typecheck`, `guard:prod`, `build`). |
| **Write-Time Data Governance** | [`skills/vault-archiver/SKILL.md`](./skills/vault-archiver/SKILL.md) | Deterministic write-time semantic indexing for Remote MCP servers: context-budget auditing (preview-first), revision vs. new-entry deduplication, canonical `kebab-case` tag contracts, uniform `snake_case` JSON metadata, and validated `[[wikilink]]` graph edges. |
| **Multimodal MCP Bridge** | [`skills/artcraft-mcp-preview-viewer/SKILL.md`](./skills/artcraft-mcp-preview-viewer/SKILL.md) | Reliable visual inspection workflow for MCP clients that strip binary image content blocks, pairing a Cloudflare Workers OAuth 2.1 MCP Gateway (`/preview/<id>.<ext>`) with sandboxed download & inspection. |

---

## Why This Pattern Scales to Business Operations

1. **Parallel Sessions Without Chaos:** Multiple AI sessions can modify features, archive SOPs/notes, or call external APIs concurrently without corrupting shared D1 schemas or fragmenting tags.
2. **Separation of Concerns (Read vs. Write):** The read-only web companion (`SELECT`-only) never owns DDL or mutative SQL; all writes pass through a validated Remote MCP write channel.
3. **Token & Latency Efficiency:** Agents audit existing categories and metadata in preview mode before writing, avoiding redundant tool turns and full-content token bloat.

> **Sanitization Note:** Private subdomains (`<WORKER_URL>`), database IDs (`<D1_DATABASE_ID>`), and personal vault categories/entries have been replaced with clean placeholders while preserving the exact production governance rules.
