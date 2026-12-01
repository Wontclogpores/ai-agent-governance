---
name: vault-archiver
description: Arsipkan atau perbarui notulensi diskusi, file catatan (.md/.txt/.pdf/.docx), dan ringkasan riset ke Remote MCP Server (save_life_entry / update_entry) dengan kontrak skema anti-drift dan tautan silang [[...]] untuk graf pengetahuan.
---

# Vault Archiver — Write-Time Semantic Indexing Contract

Skill ini menegakkan kontrak penulisan (*write-time semantic indexing*) saat mengarsipkan atau memperbarui catatan di database Cloudflare D1 melalui Remote MCP Server. Tujuannya mencegah *tag drift*, duplikasi catatan, inkonsistensi kunci `metadata`, dan pemborosan kuota *preview* agar graf pengetahuan serta *backlink* di aplikasi web companion (`ortoblanchon`) tetap saling terhubung rapi.

> *Catatan: Versi sanitasi untuk portofolio publik — kategori contoh dan payload fiktif menggantikan isi vault pribadi.*

## Kapan Digunakan

- Pengguna mengunggah file notulensi atau dokumen catatan (`.md`, `.txt`, `.pdf`, `.docx`) untuk disimpan ke Knowledge Vault via MCP.
- Pengguna meminta mengarsipkan hasil diskusi chat, ringkasan riset, atau catatan analisis ke Vault / MCP.
- Pengguna mengunggah versi revisi dari catatan yang sudah pernah diarsipkan atau meminta merapikan `tags` dan `metadata` catatan di tabel `life_entries`.

## Alur Kerja Pengarsipan

### 1. Audit Konteks dan Kosakata Existing (Hemat Turn)

Periksa data yang sudah ada di Vault sebelum menulis, tanpa mengulang panggilan tool yang tidak perlu:

1. Jika `get_context_snapshot` sudah dipanggil pada turn atau sesi yang sama dan daftar `categories` beserta `recent_life_entries` sudah memuat konteks yang dibutuhkan, gunakan data tersebut langsung tanpa memanggil `list_categories` ulang.
2. Jika belum ada snapshot di konteks, panggil `list_categories` untuk memeriksa `category_slug` aktif (contoh: `arsitektur-sistem`, `riset-produk`, `catatan-diskusi`, `ide-eksperimen`). Gunakan kembali slug yang sudah ada bila topiknya satu payung; buat slug baru hanya jika domainnya benar-benar berbeda.
3. Jalankan satu panggilan `search_life_entries(query="<kata-kunci-utama>")` dalam mode *preview* default (jangan aktifkan `include_full_content: true`) untuk mengecek judul catatan terkait, ejaan kanonik `tags`, dan nama tokoh/entitas yang sudah dipakai sebelumnya.

### 2. Deteksi Revisi vs. Catatan Baru (`update_entry` vs. `save_life_entry`)

Bandingkan judul, tanggal, dan tesis utama dokumen yang masuk dengan hasil audit pada langkah 1:

- **Jika merupakan revisi atau perluasan catatan lama** (judul mirip atau membahas sesi diskusi/file yang sama yang sudah tercatat di Vault), gunakan `update_entry(table="life_entries", id=<id_lama>, fields={...})` agar tidak terjadi duplikasi entri.
- **Jika merupakan catatan baru yang berdiri sendiri**, gunakan `save_life_entry` dengan `status: "active"`.

### 3. Bersihkan Judul, Struktur `content`, dan Tautan Silang `[[...]]`

1. Buat `title` yang spesifik dan informatif tanpa awalan tanggal (contoh: `Notulensi Riset: Arsitektur Edge Cache dan Local-First Sync`).
2. Mulai `content` langsung dari bagian substantif pertama (misalnya `## 1. Latar Masalah`). Jangan mengulang `# <Judul>`, `**Tanggal:**`, `**Kategori:**`, atau garis `---` pembuka di awal `content` karena kolom tersebut sudah tersimpan terpisah dan duplikasinya akan memakan jendela `content_preview` (180–240 karakter).
3. Pertahankan kedalaman analisis, istilah teknis, dan struktur argumen dari sumber notulensi tanpa memangkas nuansa penting.
4. **Rajut Tautan Langsung (`[[...]]`):** Jika pada langkah audit ditemukan catatan lama di Vault yang memiliki keterkaitan konseptual langsung, tambahkan bagian ringkas `## Tautan Terkait` di akhir `content` berisi referensi berformat `[[Judul Catatan Persis]]` (menggunakan judul persis seperti di database) agar engine graf membentuk koneksi langsung dan *backlink* antar-catatan.

### 4. Terapkan Kontrak `tags` Kanonik (3 hingga 6 Tag)

Gunakan aturan ketat berikut pada parameter `tags`:

- Format wajib: huruf kecil semua, gaya *kebab-case* (`a-z`, `0-9`, tanda hubung `-`), dipisah koma dan spasi (`, `), berjumlah **3 sampai 6 tag**.
- Buang tag meta generik seperti `notulensi`, `catatan`, `diskusi`, atau `ringkasan` (jenis dokumen dicatat di `metadata.type`).
- Jangan menumpuk nama tokoh di `tags` karena nama tokoh memiliki tempat khusus di `metadata.key_figures`; fokuskan `tags` pada disiplin ilmu, sistem, dan konsep payung.
- Samakan ejaan dengan tag kanonik yang sudah ada di Vault untuk mencegah fragmentasi graf (contoh: gunakan `local-first` secara konsisten, jangan mencampur `localfirst` dan `offline-first` untuk konsep yang sama).
- Gabungkan konsep payung dengan istilah spesifik agar pencarian `LIKE` di MCP maupun klastering *hub* di aplikasi graf saling terhubung.

### 5. Terapkan Skema `metadata` Standar

Selalu isi parameter `metadata` sebagai objek JSON dengan kunci bahasa Inggris *snake_case* yang seragam:

- `type`: `"notulensi-diskusi"`, `"ringkasan-riset"`, `"audit-teknis"`, atau `"sintesis-bacaan"`.
- `language`: `"id"`, `"ar"`, `"en"`, atau `"mixed"`.
- `themes`: array berisi 3 sampai 6 frasa tema utama atau tesis inti.
- `key_figures`: array nama tokoh/penulis lengkap dalam format kanonik (contoh: `["Nassim Nicholas Taleb", "Martin Kleppmann"]`). Hapus kunci ini jika tidak ada tokoh yang dibahas.
- `key_concepts`: array istilah kunci, protokol, atau konsep khusus (contoh: `["ETag 304", "IndexedDB delta-sync", "OAuth 2.1 DCR"]`). Hapus kunci ini jika tidak relevan.
- `source`: `"upload-file"`, `"chat-discussion"`, atau `"research-notes"`.

Contoh payload `save_life_entry` yang valid (ilustrasi sanitasi):

```json
{
  "category_slug": "arsitektur-sistem",
  "title": "Notulensi Riset: Arsitektur Edge Cache dan Local-First Sync",
  "content": "## 1. Latar Masalah\n...\n\n## Tautan Terkait\n- [[Audit Teknis: Optimasi Query D1 dan In-Isolate Caching]]",
  "tags": "edge-computing, local-first, cloudflare-workers, d1-sqlite, caching",
  "metadata": {
    "type": "notulensi-diskusi",
    "language": "id",
    "themes": [
      "Eliminasi query duplikat pada Cloudflare D1",
      "Short-circuit ETag 304 berbasis tabel data_rev",
      "Sinkronisasi delta IndexedDB di Browser Web Worker"
    ],
    "key_figures": [
      "Martin Kleppmann"
    ],
    "key_concepts": [
      "ETag 304",
      "IndexedDB delta-sync",
      "data_rev trigger"
    ],
    "source": "chat-discussion"
  },
  "status": "active"
}
```

### 6. Eksekusi dan Laporkan Ringkasan Arsip

1. Pastikan `log_date` memakai format `YYYY-MM-DD` (gunakan tanggal hari ini zona waktu standar sistem kecuali dokumen unggahan mencantumkan tanggal peristiwa spesifik).
2. Jalankan `save_life_entry` atau `update_entry`.
3. Sampaikan konfirmasi ringkas berisi `id` entri, mode operasi (`baru` atau `diperbarui`), `category_slug`, `log_date`, `tags` final, dan daftar catatan atau *hub* yang kini terhubung.

## Hal yang Harus Dihindari

- Jangan memakai kunci `metadata` berbahasa Indonesia seperti `tokoh_utama`, `tema_utama`, atau `jenis_catatan` karena memecah konsistensi kueri lintas catatan.
- Jangan memecah kata penghubung patronimik (seperti `bin`, `binti`, `ibn`, `abu`) menjadi tag terpisah; tulis nama tokoh utuh di `metadata.key_figures` agar mesin graf mengekstraknya dengan batas kata Unicode yang akurat.
- Jangan membuat tautan `[[...]]` ke judul catatan yang tidak ada di hasil audit karena akan memunculkan *unresolved link* di graf.
- Jangan mengaktifkan `include_full_content: true` saat mengecek tag lama lewat `search_life_entries` karena respons *preview* sudah menyertakan `tags` dan `metadata` tanpa membebani konteks token.
