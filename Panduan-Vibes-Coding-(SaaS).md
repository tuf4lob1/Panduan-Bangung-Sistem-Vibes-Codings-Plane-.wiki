Welcome to the Panduan-Bangung-Sistem-Vibes-Codings-Plane- wiki!
# PANDUAN MEMBANGUN SISTEM / SaaS DENGAN AI
Versi 1.0 — template yang di-copy per proyek, lalu isi bagian `{{...}}`

---

## 0. CARA PAKAI DOKUMEN INI

1. Buka dokumen ini saat memulai proyek baru. Buat folder proyek, salin dokumen ini ke `docs/PANDUAN.md`.
2. Kerjakan fase berurutan: 00 → 11. Jangan masuk fase berikutnya sebelum **gerbang keluar** terpenuhi.
3. Di tiap fase: (a) edit bagian `{{...}}` di prompt, (b) paste ke AI, (c) simpan hasilnya sebagai file output fase itu, (d) cek checklist gerbang keluar.
4. Selalu lampirkan `CONTEXT.md` (Fase 00) di awal setiap sesi AI baru. AI tidak ingat sesi sebelumnya.
5. **Kamu yang memutuskan, AI yang mengusulkan.** Setiap keputusan penting dicatat sebagai ADR.

### Contoh proyek yang dipakai di seluruh dokumen
**KasirKu** — SaaS kasir untuk UMKM, multi-tenant (satu aplikasi melayani banyak toko). Ganti dengan proyekmu.

### Aturan emas (berlaku di semua fase)
| # | Aturan | Alasan |
|---|--------|--------|
| 1 | Satu fase = satu output yang bisa diperiksa | Mencegah kerja menggantung |
| 2 | Tidak ada fitur di luar PRD | Scope creep penyebab utama proyek molor |
| 3 | Keamanan dirancang di Fase 2–3, bukan ditambal di Fase 8 | Menambal belakangan 10x lebih mahal |
| 4 | Semua keputusan teknis punya ADR | Enam bulan lagi kamu lupa alasannya |
| 5 | Tidak ada deploy tanpa rollback teruji | Rilis tanpa rollback = berjudi |
| 6 | Tidak ada data produksi tanpa restore teruji | Backup yang tak pernah di-restore = belum punya backup |
| 7 | Rahasia (password, API key) tidak pernah masuk repo atau prompt AI | Kebocoran paling sering lewat sini |
| 8 | Ukur sebelum mengoptimasi, tapi tetapkan anggaran performa sejak awal | Skala ribuan user harus direncanakan, bukan diharapkan |

---

## 1. PETA FASE (dengan tambahan)

<img width="1692" height="3552" alt="mermaid-diagram" src="https://github.com/user-attachments/assets/c7bcadc0-759b-42b3-aa62-0a6f97f4b2d8" />


| Fase | Nama | Output | Gerbang keluar | Tambahan dari saya |
|------|------|--------|----------------|--------------------|
| 00 | Konteks | CONTEXT.md | Aturan kerja AI & stack default jelas | + larangan keras (secrets, data nyata) |
| 0 | Intake | BRIEF.md | Bisa dijelaskan 30 detik, ada tanggal target | + kill criteria awal |
| 1 | Scope | PRD.md | Story Must muat dalam timebox | + non-goals, + target skala |
| 2 | Arsitektur | ARCHITECTURE.md, adr/ | Stack dipilih, anggaran performa ada | + threat model, + capacity plan, + keputusan hosting |
| 3 | Data & API | ERD.md, openapi.yaml | Tiap story Must punya endpoint & tabel | + model tenancy, + matriks hak akses |
| 4 | UI/UX | UX.md, wireframe | Happy path tanpa celah | + state error/kosong/loading, + aksesibilitas dasar |
| 5 | Roadmap | ROADMAP.md, backlog | Tiket milestone 1 siap dikerjakan | + estimasi dan urutan risiko |
| 6 | Skeleton & CI/CD | repo, pipeline, deploy kosong | Commit di main otomatis tayang di staging | + IaC, secret management, security scan |
| 7 | Build loop | fitur per tiket | Definition of Done terpenuhi | + PR kecil, review keamanan per PR |
| 8 | Testing | test + quality gate | Semua kriteria Must lolos | + load test, + uji isolasi tenant |
| 9 | Rilis | produksi, CHANGELOG.md | Rollback sudah diuji | + canary/feature flag, + migrasi aman |
| 10 | Operasi | RUNBOOK.md, monitoring | Backup & restore teruji | + SLO, alert, incident response, patching |
| 11 | Review | keputusan lanjut/berhenti | Metrik & kill criteria dicek | + postmortem dan biaya per user |

---

## FASE 00 — KONTEKS

**Tujuan:** memberi AI aturan kerja tetap supaya hasil konsisten di semua sesi.
**Output:** `CONTEXT.md`
**Gerbang keluar:** aturan kerja AI dan stack default jelas.

### Template CONTEXT.md (edit lalu simpan di root repo)

```markdown
# CONTEXT.md

## Proyek
Nama: {{KasirKu}}
Ringkasan 1 kalimat: {{SaaS kasir untuk UMKM, multi-tenant}}
Pemilik/pengambil keputusan: {{nama saya}} (AI hanya mengusulkan)

## Stack default (ubah di ADR jika berganti)
- Bahasa/Framework: {{TypeScript + NestJS}} / {{Python + FastAPI}}
- Database: {{PostgreSQL}}
- Cache/antrean: {{Redis}}
- Frontend: {{React + Vite}}
- Hosting: {{PaaS/VPS/On-prem — lihat Fase 2}}
- CI/CD: {{GitHub Actions}}

## Aturan kerja AI
1. Jangan menambah fitur di luar PRD.md. Jika ada ide, tulis di bagian "Usulan" saja.
2. Tanyakan dulu jika ada ambiguitas; jangan menebak diam-diam.
3. Untuk perubahan besar (struktur folder, skema DB, ganti library), tunjukkan rencana dan tunggu konfirmasi.
4. Tulis kode yang bisa dites; sertakan test untuk logika bisnis.
5. Semua query memakai parameter (anti SQL injection); semua input divalidasi di server.
6. Tidak ada secret di kode. Pakai environment variable; sediakan .env.example.
7. Setiap tabel milik tenant wajib punya kolom tenant_id dan diisolasi.
8. Jelaskan trade-off singkat untuk setiap keputusan teknis (maks 5 baris).
9. Jawab dalam bahasa Indonesia; kode dan nama variabel dalam bahasa Inggris.

## Larangan keras
- Jangan minta atau memproses data pengguna nyata, password, atau token di chat.
- Jangan menjalankan perintah destruktif (DROP, rm -rf, force push) tanpa konfirmasi eksplisit.
- Jangan menambah dependency tanpa menyebut alasan, lisensi, dan alternatifnya.

## Definition of Done (ringkas)
Kode ter-review, test lolos, tanpa secret, log terstruktur, dokumentasi terbarui, bisa di-rollback.

## Referensi dokumen
BRIEF.md, PRD.md, ARCHITECTURE.md, adr/, ERD.md, openapi.yaml, UX.md, ROADMAP.md
```

### Prompt pembuka sesi (paste di awal setiap percakapan baru dengan AI)

```text
Baca CONTEXT.md berikut dan patuhi sebagai aturan kerja. Jika ada yang bertentangan dengan permintaanku, beri tahu dulu sebelum mengerjakan.

[paste CONTEXT.md]

Dokumen pendukung yang relevan untuk tugas ini:
[paste hanya bagian yang perlu, misalnya PRD.md atau ERD.md]

Tugas hari ini: {{tugas}}
```

---

## FASE 0 — INTAKE

**Tujuan:** memastikan ide jelas, layak, dan ada batas waktu.
**Output:** `BRIEF.md`
**Gerbang keluar:** bisa dijelaskan dalam 30 detik, ada tanggal target.

### Prompt

```text
Peran: product coach yang kritis.
Aku punya ide: {{deskripsi ide, bebas}}.
Wawancarai aku maksimal 10 pertanyaan (satu per satu, tunggu jawabanku) untuk menggali: masalah, pengguna, alternatif yang ada, alasan orang mau bayar, risiko terbesar, batas waktu dan biaya.
Setelah selesai, susun BRIEF.md dengan format di bawah. Tantang asumsi lemah, jangan hanya setuju.

Format:
# BRIEF
## Penjelasan 30 detik (maks 3 kalimat)
## Masalah & pengguna
## Solusi singkat
## Alternatif yang sudah ada & bedanya
## Cara menghasilkan nilai (bayar/hemat/dll)
## Tanggal target MVP: {{YYYY-MM-DD}}
## Anggaran waktu & biaya per bulan
## Asumsi paling berisiko (3)
## Kill criteria (kapan proyek dihentikan, angka & tanggal)
```

### Contoh isi (singkat)
> KasirKu membantu pemilik warung/toko kecil mencatat penjualan lewat HP tanpa kertas. Target MVP 2026-12-15. Kill criteria: kurang dari 20 toko aktif mingguan setelah 3 bulan rilis.

**Checklist gerbang:** ☐ 30 detik jelas ☐ ada tanggal ☐ ada kill criteria berangka.

---

## FASE 1 — SCOPE

**Tujuan:** memotong ide menjadi hal yang muat dalam waktu.
**Output:** `PRD.md`
**Gerbang keluar:** total story Must muat dalam timebox.

### Prompt

```text
Berdasarkan BRIEF.md berikut, susun PRD.md.
[paste BRIEF.md]

Aturan:
- Story format: "Sebagai {peran}, saya ingin {aksi}, agar {manfaat}".
- Beri prioritas MoSCoW (Must/Should/Could/Won't). Must maksimal {{8}} story.
- Tiap story punya kriteria penerimaan berformat Given/When/Then.
- Beri estimasi ukuran (S/M/L) tiap story dan jumlahkan story Must dalam hari kerja.
- Sertakan: Non-goals, Target skala (jumlah tenant, user aktif, request puncak), Kebutuhan non-fungsional (keamanan, ketersediaan, performa, kepatuhan data pribadi).
- Jika total Must melebihi timebox {{N minggu}}, usulkan story mana yang diturunkan ke Should.
```

### Template ringkas PRD.md

```markdown
# PRD
## Target skala (isi angka, bukan "banyak")
- Tenant: {{500}} dalam 12 bulan | User aktif harian: {{5.000}}
- Request puncak: {{50}} req/detik | Ukuran data: {{20 GB}} tahun pertama
## Story
### US-01 [Must][M] Tambah transaksi penjualan
Sebagai kasir, saya ingin mencatat penjualan, agar omzet tercatat.
- Given kasir login, When mengisi item dan menekan simpan, Then transaksi tersimpan dan stok berkurang.
## Non-goals
- {{Tidak ada integrasi marketplace di MVP}}
## Non-fungsional
- Ketersediaan target {{99,5%}} | p95 API < {{300 ms}} | RPO {{1 jam}} | RTO {{4 jam}}
- Data pribadi: patuhi UU PDP (persetujuan, hak hapus, minimisasi data)
```

**Checklist gerbang:** ☐ semua Must punya kriteria penerimaan ☐ total hari ≤ timebox ☐ target skala berangka.

---

## FASE 2 — ARSITEKTUR

**Tujuan:** memilih stack, anggaran performa, model keamanan, dan tempat hosting.
**Output:** `ARCHITECTURE.md`, folder `adr/`
**Gerbang keluar:** stack dipilih, anggaran performa ada.

### 2.1 Prinsip arsitektur agar ribuan user tidak membuat server tumbang

1. **Mulai dengan modular monolith**, bukan microservices. Satu deployable, modul terpisah jelas. Pecah hanya jika ada bukti beban.
2. **Aplikasi stateless**: sesi di Redis/JWT, file di object storage. Dengan begitu instance bisa ditambah tanpa drama.
3. **Pekerjaan berat lewat antrean** (laporan PDF, impor Excel, email): API menjawab cepat, worker mengerjakan di belakang.
4. **Cache** untuk data yang sering dibaca; **CDN** untuk file statis.
5. **Database adalah titik sempit utama**: pakai connection pooling (misalnya PgBouncer), indeks sesuai query, hindari N+1, pagination wajib.
6. **Rate limiting per tenant dan per IP**: satu tenant nakal tidak boleh menjatuhkan yang lain (noisy neighbor).
7. **Timeout, retry dengan backoff, circuit breaker** untuk semua panggilan ke luar.
8. **Load shedding**: saat kelebihan beban, tolak sebagian request dengan 429/503 yang rapi, jangan biarkan semuanya lambat lalu mati.
9. **Health check dan graceful shutdown** supaya deploy tidak memutus request.

### 2.2 Rumus capacity plan (kasar, untuk awal)

```text
Request puncak/detik ≈ (user aktif bersamaan × aksi per menit) / 60
Contoh: 5.000 user aktif harian, 10% bersamaan = 500 user.
        Tiap user ±6 request/menit → 500 × 6 / 60 = 50 req/detik.
Beri margin 3x untuk lonjakan → rancang untuk 150 req/detik.
```
Satu server menengah dengan aplikasi yang dioptimasi biasanya sanggup beberapa ratus req/detik untuk beban CRUD biasa; **buktikan lewat load test (Fase 8)**, jangan percaya angka teori.

### 2.3 Pilihan hosting: PaaS vs IaaS vs server fisik

| Aspek | PaaS (Railway, Render, Fly.io, App Platform, dll) | IaaS/VPS/Cloud VM (AWS EC2, GCP, DO, VPS lokal) | Server fisik sendiri |
|-------|------|------|------|
| Kecepatan mulai | Tercepat | Sedang | Paling lambat |
| Beban operasional | Rendah | Sedang (patch OS, firewall) | Tinggi (listrik, jaringan, hardware, UPS) |
| Skala otomatis | Mudah | Perlu diatur | Manual, tergantung hardware |
| Kontrol | Terbatas | Tinggi | Penuh |
| Risiko down | Dikelola penyedia | Kamu + penyedia | **Semua di kamu**: listrik, ISP, disk rusak |
| Biaya awal | Kecil | Kecil–sedang | Besar di muka |
| Cocok untuk | MVP s.d. ribuan user | Pertumbuhan, butuh kontrol | Data wajib lokal, tim operasi ada |

**Rekomendasi default:** MVP di PaaS atau satu VPS terkelola + **managed database** + object storage + CDN. Server fisik hanya jika ada alasan kuat (regulasi, biaya skala besar), dan itu butuh redundansi: dua server, UPS, dua jalur internet, backup di luar lokasi.
**Jangan** menaruh server fisik langsung terbuka ke internet: letakkan di belakang proxy/CDN (misalnya Cloudflare) agar serangan DDoS dan bot tersaring, dan sembunyikan IP asal.

Gunakan portabilitas: bungkus aplikasi dengan **Docker** supaya pindah dari PaaS ke VPS ke fisik tidak perlu menulis ulang.

### 2.4 Anggaran performa (isi angka di ARCHITECTURE.md)

| Metrik | Target |
|--------|--------|
| p95 latensi API baca | < {{200 ms}} |
| p95 latensi API tulis | < {{400 ms}} |
| Waktu muat halaman awal (mobile 4G) | < {{3 s}} |
| Error rate | < {{1%}} |
| Query DB terlama | < {{100 ms}} |
| Throughput desain | {{150}} req/detik |

### 2.5 Threat model ringkas (STRIDE)
Untuk tiap komponen, tanya: Spoofing (pemalsuan identitas), Tampering (data diubah), Repudiation (menyangkal aksi), Information disclosure (data bocor), Denial of service, Elevation of privilege. Risiko tertinggi SaaS multi-tenant: **tenant A membaca data tenant B**.

### Prompt

```text
Berdasarkan CONTEXT.md dan PRD.md berikut, usulkan arsitektur.
[paste CONTEXT.md] [paste PRD.md]

Hasilkan ARCHITECTURE.md berisi:
1. Diagram konteks dan komponen (Mermaid).
2. Pilihan stack dengan 2 alternatif dan trade-off tiap keputusan besar.
3. Capacity plan dari target skala di PRD (tunjukkan hitungan).
4. Anggaran performa (tabel).
5. Strategi skala: cache, antrean, pooling, rate limit, load shedding.
6. Threat model STRIDE per komponen + mitigasi.
7. Keputusan hosting: PaaS vs VPS vs fisik, dengan estimasi biaya bulanan per skenario 100 / 1.000 / 5.000 user aktif. Tandai angka biaya sebagai estimasi yang harus kuhitung ulang dengan harga terkini.
8. Rencana backup (RPO/RTO), observability, dan rencana jika beban melonjak 10x.
Pisahkan fakta dari asumsi. Untuk tiap keputusan besar tuliskan draft ADR terpisah (format di bawah).
Jangan mengerjakan kode.
```

### Template ADR (`adr/0001-pilih-database.md`)

```markdown
# ADR-0001: {{Pilih PostgreSQL sebagai database utama}}
Tanggal: {{2026-10-13}} | Status: {{Diterima}}
## Konteks
{{Data relasional, butuh transaksi, multi-tenant}}
## Opsi
1. {{PostgreSQL}} 2. {{MySQL}} 3. {{MongoDB}}
## Keputusan
{{PostgreSQL}} karena {{transaksi ACID, row-level security, ekosistem}}
## Konsekuensi
Positif: {{...}} | Negatif/risiko: {{...}} | Kapan ditinjau ulang: {{bila > 1 TB atau > 2.000 req/detik}}
```

**Checklist gerbang:** ☐ stack final ☐ anggaran performa berangka ☐ threat model ada ☐ keputusan hosting dengan ADR ☐ rencana RPO/RTO.

---

## FASE 3 — DATA & API

**Tujuan:** merancang tabel dan endpoint agar tiap story Must punya wadah.
**Output:** `ERD.md`, `openapi.yaml`
**Gerbang keluar:** tiap story Must punya endpoint dan tabel.

### Keputusan inti: model tenancy

| Model | Isolasi | Biaya | Kapan |
|-------|---------|-------|-------|
| Satu DB, satu skema, kolom `tenant_id` + Row-Level Security | Sedang | Termurah | **Default MVP** |
| Satu skema per tenant | Tinggi | Sedang | Tenant besar/regulasi |
| Satu DB per tenant | Tertinggi | Mahal | Enterprise khusus |

### Aturan desain data
- Primary key UUID (atau ULID), `created_at`, `updated_at`, `deleted_at` (soft delete bila perlu).
- Setiap tabel tenant: `tenant_id` NOT NULL + indeks yang diawali `tenant_id`.
- Aktifkan Row-Level Security di PostgreSQL sebagai lapisan kedua, bukan hanya filter di kode.
- Simpan uang sebagai integer (satuan terkecil) atau DECIMAL, **bukan float**.
- Password: hash dengan Argon2id atau bcrypt, tidak pernah dienkripsi balik.
- Data sensitif (NIK, telepon): enkripsi kolom atau minimisasi; jangan masuk log.
- Migrasi selalu berversi dan bisa dibalik; pola aman: tambah kolom dulu, isi data, baru hapus kolom lama (expand/contract).

### Aturan desain API
- Versi di path (`/v1/...`), pagination (cursor), filter dan sort yang dibatasi.
- Idempotency-Key untuk POST yang sensitif (pembayaran, transaksi).
- Format error seragam: `{ "code": "...", "message": "...", "request_id": "..." }`.
- Otentikasi (siapa) dan otorisasi (boleh apa) terpisah. Cek hak akses di server di setiap endpoint.
- Batas ukuran body dan rate limit di tiap endpoint.

### Prompt

```text
Berdasarkan PRD.md dan ARCHITECTURE.md, buat:
1. ERD.md: diagram Mermaid, daftar tabel, kolom, tipe, indeks, constraint, dan kebijakan Row-Level Security (model tenancy: {{kolom tenant_id + RLS}}).
2. openapi.yaml (OpenAPI 3.1): semua endpoint untuk story Must, skema request/response, kode error, skema keamanan, rate limit yang disarankan per endpoint.
3. Matriks keterlacakan: tiap story Must → endpoint → tabel. Tandai story yang belum tertutup.
4. Matriks hak akses: peran (owner, admin, kasir, dst.) × aksi.
5. Daftar indeks yang dibutuhkan dari pola query utama dan perkiraan pertumbuhan data per tahun.
[paste PRD.md] [paste ARCHITECTURE.md]
```

### Contoh potongan matriks keterlacakan

| Story | Endpoint | Tabel |
|-------|----------|-------|
| US-01 Tambah transaksi | `POST /v1/sales` | `sales`, `sale_items`, `stock_movements` |

**Checklist gerbang:** ☐ matriks tanpa baris kosong ☐ RLS terdefinisi ☐ matriks hak akses ada ☐ openapi lolos linter.

---

## FASE 4 — UI/UX

**Tujuan:** memastikan alur pengguna utuh sebelum coding.
**Output:** `UX.md`, wireframe (gambar/Figma/ASCII)
**Gerbang keluar:** happy path tanpa celah.

### Prompt

```text
Berdasarkan PRD.md dan openapi.yaml, susun UX.md:
1. Peta layar dan alur navigasi (Mermaid).
2. Happy path tiap story Must langkah demi langkah, tunjuk endpoint yang dipakai tiap langkah.
3. Untuk tiap layar: state loading, kosong, error, dan offline/koneksi lambat.
4. Wireframe ASCII per layar utama.
5. Aturan aksesibilitas dasar (kontras, ukuran tap target, label form) dan responsif mobile-first.
6. Daftar celah: langkah yang butuh data/endpoint yang belum ada.
```

**Checklist gerbang:** ☐ tiap story bisa ditelusuri dari layar pertama sampai selesai ☐ tidak ada langkah tanpa endpoint ☐ state error ada.

---

## FASE 5 — ROADMAP

**Tujuan:** mengubah dokumen jadi tiket kerja berurutan.
**Output:** `ROADMAP.md`, backlog
**Gerbang keluar:** tiket milestone 1 siap dikerjakan.

### Prompt

```text
Berdasarkan PRD.md, ARCHITECTURE.md, ERD.md, openapi.yaml, dan UX.md, susun ROADMAP.md.
Milestone: M1 = jalur tipis end-to-end (login → satu transaksi tersimpan → tampil), M2 = semua Must, M3 = hardening + rilis.
Untuk tiap tiket: ID, judul, deskripsi, kriteria penerimaan, estimasi (jam), dependensi, risiko, test yang dibutuhkan.
Urutkan dengan risiko tertinggi lebih dulu. Maks 1 tiket = 1 hari kerja; pecah jika lebih.
Format tiket:
T-001 | judul | estimasi | depends: - | AC: ...
```

**Checklist gerbang:** ☐ tiap tiket ≤ 1 hari ☐ M1 tanpa dependensi menggantung ☐ risiko tertinggi di depan.

---

## FASE 6 — SKELETON & CI/CD

**Tujuan:** pipeline sudah hidup sebelum fitur ada. Deploy kosong yang otomatis.
**Output:** repo, pipeline, deploy kosong
**Gerbang keluar:** commit di `main` otomatis tayang di staging.

### Struktur repo yang disarankan

```text
/src               kode aplikasi (modul per domain)
/tests             unit, integration, e2e
/migrations        migrasi DB berversi
/infra             IaC (Terraform/Docker Compose), konfigurasi
/docs              CONTEXT, BRIEF, PRD, ARCHITECTURE, adr/, ERD, UX, ROADMAP, RUNBOOK
/.github/workflows pipeline CI/CD
.env.example       daftar variabel tanpa nilai rahasia
Dockerfile
```

### Pipeline minimum
1. Lint + format + type check
2. Unit test + integration test (DB nyata di container)
3. Scan dependency (kerentanan) dan scan secret
4. Build image Docker
5. Deploy otomatis ke **staging** dari `main`
6. Smoke test setelah deploy (cek `/health`)
7. Deploy ke produksi dengan **persetujuan manual** (Fase 9)

### Aturan keamanan skeleton
- Branch `main` diproteksi: wajib PR dan CI hijau.
- Secret di secret manager penyedia/CI, bukan di repo. Rotasi berkala.
- Dependabot/Renovate aktif. Kunci versi dependency (lockfile).
- Image Docker: base image kecil, jalan sebagai non-root, tanpa secret di layer.
- Staging terpisah dari produksi (DB, kredensial, domain berbeda). Jangan pakai data nyata di staging.

### Prompt

```text
Berdasarkan CONTEXT.md dan ARCHITECTURE.md, buat skeleton proyek:
- Struktur folder sesuai daftar di bawah, endpoint /health dan /ready, logging JSON dengan request_id, config via environment variable dan .env.example.
- Dockerfile multi-stage non-root, docker-compose untuk lokal (app, db, redis).
- Workflow CI/CD {{GitHub Actions}}: lint, test, scan dependency, scan secret, build, deploy ke staging, smoke test.
- Skrip migrasi DB dan seed data palsu.
Tunjukkan dulu rencana struktur dan daftar file, tunggu konfirmasiku, baru tulis isinya satu per satu. Jangan menaruh secret apa pun.
[paste struktur folder]
```

**Checklist gerbang:** ☐ push ke main → staging otomatis ☐ `/health` hijau ☐ secret scan aktif ☐ proteksi branch aktif.

---

## FASE 7 — BUILD LOOP

**Tujuan:** membangun fitur per tiket dengan siklus pendek dan aman.
**Output:** fitur per tiket
**Gerbang keluar:** Definition of Done terpenuhi.

### Siklus per tiket
1. Ambil tiket → tulis test gagal dulu (atau minimal daftar skenario).
2. Minta AI mengusulkan rencana singkat → kamu setujui.
3. Implementasi kecil → jalankan test → review diff sendiri.
4. PR kecil (maks ~300 baris) → CI hijau → merge → otomatis ke staging.
5. Verifikasi manual di staging → tutup tiket.

### Definition of Done (per tiket)
☐ Kriteria penerimaan terpenuhi ☐ Test baru lolos, test lama tidak rusak ☐ Validasi input & cek hak akses di server ☐ Query tenant memakai `tenant_id` ☐ Tidak ada secret/PII di log ☐ Index/query dicek (tanpa N+1) ☐ Dokumen (openapi/ERD) terbarui ☐ Bisa di-rollback

### Prompt implementasi tiket

```text
Ikuti CONTEXT.md. Kerjakan tiket berikut.
[paste tiket T-xxx dari ROADMAP.md]
Konteks relevan: [paste potongan ERD / openapi yang terkait saja]

Langkah:
1. Ringkas pemahamanmu dan daftar file yang akan diubah. Tunggu konfirmasiku.
2. Tulis test terlebih dahulu (skenario normal, batas, error, dan akses lintas-tenant yang harus ditolak).
3. Implementasi minimal agar test lolos.
4. Daftar risiko keamanan dan performa pada kode ini, dan cara memeriksanya.
Jangan mengubah file di luar tiket ini.
```

### Prompt review kode (jalankan sebelum merge)

```text
Review diff berikut sebagai reviewer keamanan dan performa. Periksa: injection, otorisasi yang hilang, kebocoran data lintas tenant, secret di kode, N+1 query, query tanpa indeks, tanpa pagination, race condition, penanganan error, log yang membocorkan PII, dan kesesuaian dengan tiket. Beri daftar temuan berurut tingkat keparahan dan saran perbaikan konkret.
[paste diff]
```

**Checklist gerbang:** ☐ semua poin DoD tercentang per tiket.

---

## FASE 8 — TESTING

**Tujuan:** membuktikan semua kriteria Must lolos, termasuk keamanan dan beban.
**Output:** test + quality gate
**Gerbang keluar:** semua kriteria Must lolos.

### Piramida dan jenis uji

| Jenis | Isi | Alat contoh |
|-------|-----|-------------|
| Unit | Logika bisnis | Jest, pytest |
| Integration | API + DB nyata | Testcontainers, supertest |
| E2E | Happy path Must | Playwright |
| **Isolasi tenant** | User tenant A mencoba akses data B → harus 403/404 | skrip khusus |
| **Keamanan** | OWASP Top 10: injection, auth rusak, IDOR, XSS, CSRF, misconfig | OWASP ZAP, Semgrep |
| **Beban** | Mensimulasikan puncak 3x target | k6, Locust |
| **Ketahanan** | Matikan DB/Redis, lihat perilaku (degradasi rapi?) | uji manual/chaos ringan |

### Skenario beban minimum
1. **Baseline:** 1x target (misal 50 req/detik) selama 10 menit — p95 sesuai anggaran.
2. **Puncak:** 3x target selama 10 menit — error < 1%.
3. **Stress:** naikkan bertahap sampai gagal — catat titik patahnya dan komponen yang patah pertama (biasanya DB).
4. **Soak:** 1x target selama 2–4 jam — cek kebocoran memori dan koneksi.
5. **Noisy neighbor:** satu tenant mengirim 10x lalu — tenant lain tetap normal (bukti rate limit bekerja).

### Quality gate (CI menolak merge jika gagal)
Cakupan test logika bisnis ≥ {{70%}} | nol kerentanan Critical/High | lint bersih | performa tidak turun > {{10%}} dari baseline.

### Prompt

```text
Berdasarkan PRD.md (kriteria penerimaan Must), openapi.yaml, dan ARCHITECTURE.md (anggaran performa), susun rencana dan kode test:
1. Matriks: tiap kriteria penerimaan Must → test yang membuktikan → status.
2. Daftar skenario uji keamanan (OWASP Top 10 + isolasi tenant + IDOR) beserta cara menjalankannya.
3. Skrip k6 untuk 5 skenario beban di atas dengan ambang lulus/gagal sesuai anggaran performa.
4. Konfigurasi quality gate untuk CI.
5. Laporan: apa yang diuji, hasil, titik patah, dan rekomendasi.
Tunjukkan rencana dulu, tunggu konfirmasiku.
```

**Checklist gerbang:** ☐ semua Must hijau ☐ uji isolasi tenant lolos ☐ beban 3x lolos ☐ titik patah didokumentasikan ☐ nol temuan Critical/High terbuka.

---

## FASE 9 — RILIS

**Tujuan:** naik ke produksi dengan aman dan bisa mundur.
**Output:** produksi, `CHANGELOG.md`
**Gerbang keluar:** rollback sudah diuji.

### Strategi rilis aman
- **Feature flag**: fitur baru dimatikan dulu, dinyalakan bertahap.
- **Canary/bertahap**: 5% → 25% → 100% sambil memantau error dan latensi.
- **Migrasi DB aman** (expand/contract): kode lama dan baru harus bisa jalan di skema yang sama selama transisi.
- **Rollback**: redeploy versi sebelumnya (image bertag) < {{10 menit}}. Uji di staging, catat waktunya.
- **Rilis saat tim siaga** (hindari Jumat malam).

### Checklist pra-rilis (go/no-go)
☐ CI hijau di commit yang dirilis ☐ Backup produksi terbaru dan restore teruji ☐ Rollback diuji ☐ Monitoring dan alert aktif ☐ Secret produksi terpisah dan dirotasi ☐ HTTPS + HSTS, header keamanan aktif ☐ Rate limit aktif ☐ Halaman status/kontak darurat siap ☐ CHANGELOG terisi ☐ Kebijakan privasi dan syarat layanan tayang

### Template CHANGELOG.md

```markdown
## [1.0.0] - {{2026-12-15}}
### Ditambah
- {{Pencatatan transaksi (US-01)}}
### Diubah / Diperbaiki / Keamanan
- {{...}}
### Migrasi
- {{0007_add_sales_index: aman, tanpa downtime}}
### Cara rollback
- {{Redeploy tag v0.9.3; migrasi 0007 kompatibel mundur}}
```

### Prompt

```text
Buat rencana rilis versi {{1.0.0}} berdasarkan ROADMAP.md dan ARCHITECTURE.md:
1. Checklist go/no-go yang disesuaikan dengan proyekku.
2. Langkah deploy bertahap (canary/feature flag) dengan metrik pantau dan ambang berhenti.
3. Langkah rollback terperinci + estimasi waktunya + cara menguji di staging.
4. Analisis migrasi DB: apakah kompatibel mundur? Urutan eksekusinya.
5. Draft CHANGELOG.md dari daftar tiket yang selesai: [paste daftar tiket].
```

**Checklist gerbang:** ☐ rollback diuji dan waktunya tercatat ☐ go/no-go lengkap.

---

## FASE 10 — OPERASI

**Tujuan:** sistem tetap hidup, aman, dan bisa dipulihkan.
**Output:** `RUNBOOK.md`, monitoring
**Gerbang keluar:** backup dan restore teruji.

### Pilar operasi

**A. Observability (3 sinyal)**
- Metrik: CPU, memori, latensi p50/p95/p99, error rate, req/detik, koneksi DB, panjang antrean, hit rate cache.
- Log terstruktur JSON dengan `request_id` dan `tenant_id` (tanpa PII/secret).
- Trace untuk jalur lambat (OpenTelemetry).

**B. SLO dan alert**
- SLO contoh: ketersediaan 99,5% / bulan, p95 < 300 ms.
- Alert hanya yang butuh tindakan (gejala pengguna), bukan semua angka. Tiap alert punya tautan ke bagian RUNBOOK.

| Alert | Ambang contoh | Tindakan |
|-------|---------------|----------|
| Error rate | > 2% selama 5 menit | Cek deploy terakhir, rollback |
| p95 latensi | > 600 ms selama 10 menit | Cek DB lambat, cache, antrean |
| Disk DB | > 80% | Bersihkan/perbesar |
| Koneksi DB | > 80% pool | Cek kebocoran, naikkan pooling |
| Antrean | umur pesan tertua > 10 menit | Tambah worker |
| Sertifikat | kedaluwarsa < 14 hari | Perbarui |

**C. Backup dan pemulihan**
- Aturan 3-2-1: 3 salinan, 2 media berbeda, 1 di luar lokasi/penyedia.
- Backup harian penuh + point-in-time recovery (WAL) sesuai RPO.
- **Restore diuji berkala** (minimal tiap kuartal), waktu dicatat dan dibandingkan dengan RTO.
- Backup dienkripsi dan aksesnya dibatasi.

**D. Keamanan operasional**
- Patch OS dan dependency terjadwal (bulanan; kritis < 48 jam).
- Akses produksi pakai MFA, prinsip hak minimum, log audit.
- Rotasi secret, tinjau akun/akses tiap kuartal.
- Rencana respons insiden: deteksi → tahan → basmi → pulihkan → postmortem. Untuk kebocoran data pribadi, siapkan prosedur pemberitahuan sesuai UU PDP.

**E. Skala dan biaya**
- Pantau biaya per tenant dan per 1.000 request.
- Urutan skala saat beban naik: (1) optimasi query/indeks → (2) cache → (3) tambah instance aplikasi → (4) pisahkan worker → (5) read replica → (6) naikkan spesifikasi DB → (7) partisi/pisah tenant besar.
- Pasang **kuota/paket** per tenant (batas request, penyimpanan) supaya biaya terkendali.

**F. Jika memakai server fisik sendiri** (tambahan wajib)
UPS dan genset/baterai, pendingin, RAID + monitoring disk (SMART), dua jalur internet, firewall, akses fisik terkunci, server cadangan siap ganti, backup di luar lokasi. Pertimbangkan pola hibrida: fisik untuk beban dasar, cloud untuk lonjakan dan cadangan.

### Template RUNBOOK.md

```markdown
# RUNBOOK
## Kontak & eskalasi
{{Saya (utama), cadangan: ..., penyedia hosting: ...}}
## Arsitektur singkat & lokasi dashboard
{{link}}
## Prosedur rutin
- Deploy: {{...}} | Rollback: {{...}} | Restore DB: {{langkah + estimasi waktu}}
## Insiden: Error rate tinggi
Gejala: ... | Cek: ... | Perbaikan: ... | Eskalasi: ...
## Insiden: DB lambat / koneksi habis
## Insiden: Disk penuh
## Insiden: Dugaan kebocoran data
Langkah: isolasi, rotasi secret, kumpulkan log, nilai dampak, pemberitahuan, postmortem
## Jadwal berkala
Patch bulanan | Uji restore kuartalan | Review akses kuartalan | Review biaya bulanan
```

### Prompt

```text
Berdasarkan ARCHITECTURE.md dan konfigurasi produksiku, buat RUNBOOK.md lengkap:
1. Daftar metrik, dashboard, SLO, dan alert dengan ambang dan tindakan.
2. Prosedur insiden untuk: error rate tinggi, DB lambat, disk penuh, antrean macet, serangan DDoS/bot, dugaan kebocoran data. Format: gejala, diagnosis, perbaikan, eskalasi, pencegahan.
3. Prosedur backup dan restore dengan skrip, jadwal uji restore, dan cara mengukur RTO/RPO.
4. Jadwal pemeliharaan berkala.
5. Rencana skala bertahap jika beban naik 10x.
Konfigurasi: [paste ringkasan hosting, DB, monitoring]
```

**Checklist gerbang:** ☐ restore diuji dan waktunya ≤ RTO ☐ alert menjangkau saya (HP) ☐ runbook insiden utama ada ☐ jadwal patch dan uji restore tercatat.

---

## FASE 11 — REVIEW

**Tujuan:** memutuskan lanjut, ubah arah, atau berhenti berdasarkan angka.
**Output:** keputusan lanjut/berhenti
**Gerbang keluar:** metrik dan kill criteria dicek.

### Metrik yang dicek
| Kategori | Metrik |
|----------|--------|
| Produk | Tenant aktif mingguan, retensi, penggunaan fitur Must |
| Bisnis | Pendapatan, biaya per tenant, margin |
| Teknis | Ketersediaan vs SLO, p95, error rate, jumlah insiden |
| Keamanan | Temuan terbuka, waktu patch, insiden data |
| Tim | Waktu habis untuk operasi vs fitur baru |

### Template keputusan

```markdown
# REVIEW {{2027-03-15}}
Kill criteria awal: {{< 20 toko aktif mingguan setelah 3 bulan}}
Hasil aktual: {{...}}
Keputusan: ☐ Lanjut ☐ Ubah arah (pivot) ☐ Berhenti
Alasan: {{...}}
Pelajaran (postmortem): {{apa yang berhasil / gagal / ubah di proses}}
Tindakan: {{3 tindakan, penanggung jawab, tenggat}}
```

### Prompt

```text
Bertindak sebagai penasihat yang jujur. Berikut BRIEF.md (kill criteria), dan metrik aktual:
[paste BRIEF.md] [paste metrik]
Nilai: apakah kill criteria terpenuhi? Apa 3 hipotesis terkuat atas hasil ini? Apa opsi (lanjut/pivot/berhenti) beserta risikonya? Tunjukkan data yang masih kurang. Jangan hanya menghibur; beri rekomendasi tegas dengan alasan.
```

---

## LAMPIRAN A — CHECKLIST KEAMANAN SaaS (ringkas)

**Identitas & akses**
☐ Password di-hash Argon2id/bcrypt ☐ MFA untuk admin ☐ Sesi/token berumur pendek + refresh aman ☐ Batas percobaan login ☐ Otorisasi dicek di server di setiap endpoint

**Data**
☐ HTTPS di mana-mana (TLS 1.2+) ☐ Enkripsi saat disimpan (DB, backup, storage) ☐ Isolasi tenant (kode + RLS) ☐ Minimisasi data pribadi, kebijakan retensi, fitur hapus data ☐ Tidak ada PII/secret di log

**Aplikasi**
☐ Validasi input ☐ Query berparameter ☐ Proteksi XSS/CSRF/CORS ketat ☐ Header keamanan (CSP, HSTS, X-Content-Type-Options) ☐ Batas ukuran upload + validasi tipe file ☐ Rate limit per IP dan per tenant

**Infrastruktur**
☐ Firewall: hanya port yang perlu ☐ DB tidak terbuka ke internet ☐ Proxy/CDN + perlindungan DDoS ☐ Akses SSH dengan kunci + MFA ☐ Secret di secret manager ☐ Image non-root, dependency discan

**Proses**
☐ Branch protection ☐ Review PR ☐ Log audit ☐ Rencana insiden ☐ Patch terjadwal

## LAMPIRAN B — CHECKLIST SKALA (untuk ribuan user)

☐ Aplikasi stateless ☐ Connection pooling ☐ Indeks sesuai query, tanpa N+1 ☐ Pagination di semua daftar ☐ Cache data panas ☐ Antrean untuk kerja berat ☐ Rate limit + kuota per tenant ☐ Timeout/retry/circuit breaker ☐ Load shedding (429/503 rapi) ☐ CDN untuk statis ☐ Load test 3x target lolos ☐ Titik patah diketahui ☐ Auto-scaling atau prosedur tambah instance < 30 menit ☐ Alert kapasitas (CPU, DB, disk, koneksi)

## LAMPIRAN C — CHECKLIST PEMELIHARAAN

| Frekuensi | Tugas |
|-----------|-------|
| Harian | Cek dashboard, alert, status backup |
| Mingguan | Tinjau error terbanyak, query lambat, update dependency |
| Bulanan | Patch OS/runtime, review biaya, bersihkan data usang |
| Kuartalan | **Uji restore**, review akses, uji rollback, review keamanan, load test ulang |
| Tahunan | Review arsitektur, pentest, perpanjang domain/sertifikat, review kebijakan privasi |

## LAMPIRAN D — PROMPT CEPAT (siap paste)

**Debug:**
```text
Ikuti CONTEXT.md. Ada bug: {{gejala}}. Langkah mereproduksi: {{...}}. Log/error: {{paste, tanpa data sensitif}}. Berikan 3 hipotesis berurut kemungkinan, cara memverifikasi tiap hipotesis, baru usul perbaikan minimal. Jangan ubah kode sebelum aku pilih hipotesis.
```

**Refactor aman:**
```text
Ikuti CONTEXT.md. Refactor {{modul}} untuk {{tujuan}} tanpa mengubah perilaku. Tunjukkan rencana langkah kecil, test karakterisasi yang harus ada dulu, dan risikonya. Tunggu konfirmasiku sebelum mengubah file.
```

**Optimasi performa:**
```text
Endpoint {{GET /v1/sales}} p95 {{900 ms}}, target {{300 ms}}. Berikut query dan EXPLAIN ANALYZE: [paste]. Cari penyebab, usul indeks/rewrite/cache, dan jelaskan trade-off serta cara mengukur hasilnya.
```

**Audit keamanan modul:**
```text
Audit modul berikut terhadap Lampiran A (checklist keamanan) dan OWASP Top 10, fokus isolasi tenant dan IDOR. Beri temuan berurut keparahan beserta contoh eksploitasi singkat dan perbaikannya.
[paste kode]
```

**Postmortem insiden:**
```text
Susun postmortem tanpa menyalahkan individu dari kronologi ini: [paste]. Format: ringkasan, dampak, kronologi, akar masalah (5 Whys), apa yang berjalan baik, tindakan pencegahan dengan penanggung jawab dan tenggat.
```

## LAMPIRAN E — CARA MENJAGA KONSISTENSI DENGAN AI

1. Selalu mulai sesi dengan CONTEXT.md.
2. Tempel hanya dokumen yang relevan (hemat konteks, kurangi halusinasi).
3. Minta rencana dulu untuk perubahan besar; setujui; baru eksekusi.
4. Jangan pernah paste secret atau data pelanggan nyata. Samarkan data contoh.
5. Verifikasi keluaran AI: jalankan test, baca diff, cek versi library di dokumentasi resmi.
6. Setiap keputusan penting → ADR. Setiap perubahan dokumen → ikut diperbarui di repo.
7. Kalau AI mulai melenceng, mulai sesi baru dengan CONTEXT.md + ringkasan keadaan saat ini.

---
*Akhir dokumen. Salin, isi `{{...}}`, dan kerjakan fase demi fase.*![alt](url)