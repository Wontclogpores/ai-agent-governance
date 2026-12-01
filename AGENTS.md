# AGENTS.md — Aturan Wajib Pengembang & AI Agent (`ortoblanchon`)

Dokumen ini mengikat seluruh kontributor manusia maupun AI coding agent yang bekerja pada repositori **`ortoblanchon`** (`<WORKER_URL>`).

> *Catatan: Versi sanitasi dari kontrak produksi. URL Worker, ID database D1, dan detail sensitif diganti placeholder.*

---

## 1. Wajib Baca `SCHEMA.md` Sebelum Mengedit (WAJIB)

Sebelum membaca mendalam atau mengubah file apa pun di `worker/`, `src/`, `tests/`, `scripts/`, maupun `wrangler.jsonc`, Anda **WAJIB membaca `SCHEMA.md` terlebih dahulu secara penuh** untuk memahami dan menjaga:

1. Struktur tabel, indeks, trigger `data_rev`, dan konvensi kolom JSON (`metrics_json`, `metadata_json`, `tags`, `supplements`, `content_hash`) di database Cloudflare D1 `<D1_DATABASE_NAME>` (`<D1_DATABASE_ID>`).
2. Kontrak format **ETag** (`ov-`, `r`, `vg-`, `ve-`, `wo-`, `nu-`, `rc-`) dan aturan invalidasi cache in-isolate di `worker/index.ts` serta `worker/middleware/access.ts`.
3. Kontrak payload TypeScript (`worker/types.ts`), batas validasi input (`64 KiB`, `<= 366` hari, `<= 50` ID laporan, `<= 100` batch ID, `<= 10` item embed), serta amplop error HTTP & header keamanan `API_SECURITY_HEADERS`.
4. Skema penyimpanan klien `IndexedDB` (`ortoblanchon-vault-v1`, versi `3`) dan seluruh kunci `localStorage` / `sessionStorage`.
5. Konfigurasi binding (`DB`, `BROWSER`, `ASSETS`), secret (`POLICY_AUD`, `TEAM_DOMAIN`, `GEMINI_API_KEY`), serta observability di `wrangler.jsonc`.

> **Dilarang** mengubah asumsi kolom SQL, bentuk respons API, format ETag, atau store lokal tanpa terlebih dahulu memverifikasi dampaknya terhadap kontrak pada `SCHEMA.md`.

---

## 2. Invarian Read-Only terhadap D1 (`SELECT`-Only)

* `ortoblanchon` **tidak pernah memiliki `schema.sql` sendiri** dan **dilarang keras** menjalankan `INSERT`, `UPDATE`, `DELETE`, `REPLACE`, `CREATE`, `ALTER`, `DROP`, `PRAGMA` mutatif, atau `ATTACH` terhadap D1 `<D1_DATABASE_NAME>`.
* Seluruh DDL dan operasi tulis menjadi tanggung jawab repositori pasangan Remote MCP (**`personal-life-mcp`**, privat).

---

## 3. Wajib Sinkronkan `SCHEMA.md` Saat Perubahan Terjadi

Setiap kali sebuah perubahan menyentuh salah satu hal berikut, Anda **wajib memperbarui `SCHEMA.md` pada commit yang sama**:

* Query SQL, pemanfaatan indeks, atau kolom/konvensi JSON D1 yang dibaca Worker.
* Endpoint `/api/*`, parameter query, tipe payload (`worker/types.ts`), batas validasi, kode error HTTP, atau `API_SECURITY_HEADERS`.
* Format ETag, cache in-isolate, atau mekanisme `data_rev`.
* Object store / migrasi `IndexedDB` atau kunci `localStorage` / `sessionStorage`.
* Binding, environment variable, secret, Smart Placement, atau konfigurasi `observability` pada `wrangler.jsonc`.

---

## 4. Keamanan & Gerbang Verifikasi Pra-Deploy / Pra-Push

* **Anti-Kebocoran Dev Bypass:** Jangan pernah commit `.dev.vars*` atau menanamkan `DEV_BYPASS_ACCESS` ke konfigurasi produksi.
* **Gerbang Wajib Lulus Sebelum `wrangler deploy` atau `git push`:**
  ```bash
  npm test
  npm run typecheck
  npm run guard:prod
  npm run build
  ```
* Catat seluruh rilis produksi beserta Cloudflare Version ID di `CHANGELOG.md`.
