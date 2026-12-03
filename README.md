# Dashboard Monitoring Status Unit Penarikan

Web statis terpisah (seperti One Sheet Report Digital) untuk memantau status unit
penarikan.

## Versi user (3 Des 2026) — yang aktif sekarang
- `index.html` saat ini adalah **kode yang dikirim Tuan Putri di chat, disimpan
  persis apa adanya** (tidak diubah data maupun logikanya). File ini mandiri
  (single-file): data 38 unit tertanam di `INITIAL_DATA`, styling via Tailwind
  CDN, grafik via Chart.js CDN. `preview.html` adalah salinan dari file ini.
- Versi Island v1 tetap tersimpan: `index-v1-island.html` (backup `index.html`
  v1) plus `styles.css` dan `app.js` v1 — ketiganya **tidak dipakai** oleh
  `index.html` versi user.
- **Hasil verifikasi data (3 Des 2026, terhadap `sheet-snapshot.json`):**
  - Total unit di `INITIAL_DATA`: **38**, sama dengan Sheet; serial number
    unik 38/38, tidak ada yang hilang/duplikat.
  - Per status: INVESTIGATE 8, REPO 7, REPAIR 5, RTO 5, SOLD 13 — **persis
    sama dengan Sheet**.
  - Perbandingan per baris per kolom (13 kolom × 38 baris, kunci serial
    number): **0 perbedaan** — tidak ada typo, status berbeda, baris hilang
    atau duplikat.
  - Sintaks JS inline lolos `node --check`.
- **Perbedaan pengelompokan vs SPEC.md (dicatat, kode tidak diubah):**
  SPEC menyepakati kartu grup Harus ditarik = 38, Proses penarikan =
  REPO+INVESTIGATE = 15, Sudah ditarik = REPAIR+RTO+SOLD = 23. Versi user
  **tidak menampilkan kartu grup itu** — KPI-nya 6 kartu: Total Unit,
  Investigate, Repo/Tarik, Repair, RTO, Sold. Datanya memungkinkan pengelompokan
  itu (15 + 23 = 38 terverifikasi dari `INITIAL_DATA`), tapi kartunya belum
  ada di halaman. Penambahan kartu grup menunggu arahan Tuan Putri.
- **Fitur tambahan di versi user vs v1 Island:** grafik Chart.js (doughnut
  distribusi status + bar jumlah unit per tipe alat), Import CSV (parser
  RFC-4180), Export CSV, Tambah Unit, Edit per baris via modal, Reset Data,
  penyimpanan di localStorage (`monitoring_penarikan_v1`).
- **Keterbatasan versi user:**
  - Butuh internet untuk memuat Tailwind CDN
    (`cdn.tailwindcss.com`) dan Chart.js CDN (`cdn.jsdelivr.net`) — tanpa
    internet, styling dan grafik tidak tampil.
  - Edit/Tambah/Import hanya tersimpan di **localStorage browser masing-masing**
    — tidak menulis balik ke Google Sheet dan tidak terlihat oleh orang lain
    di browser/laptop lain. Sumber kebenaran tetap Google Sheet.

## Cara membuka
Buka file `index.html` di browser (klik dua kali, atau serve folder ini dengan
server statis apa pun). Tidak butuh build step. Data sudah tertanam di file,
tapi butuh internet untuk Tailwind + Chart.js CDN (lihat keterbatasan di atas).

## Sumber data
- Google Sheet: **Monitoring Penarikan**
  https://docs.google.com/spreadsheets/d/1lyXUQ027REHr1X87r1bgmGv6jZJ7m04zJR0ZxSsVY7I/edit?gid=0#gid=0
- Tab Sheet1, snapshot per **3 Des 2026** (`sheet-snapshot.json`).
- **Ubah status di Google Sheet**, lalu minta Island me-refresh data di web ini
  (v1 tidak menulis balik ke Sheet).

## Isi dashboard (v1 Island — lihat "Versi user" di atas untuk yang aktif sekarang)
- Kartu ringkasan: Harus Ditarik 38, Proses Penarikan 15, Sudah Ditarik 23.
- Rincian per status mentah: REPO 7, INVESTIGATE (Identified) 8, REPAIR 5, RTO 5,
  SOLD (Terjual) 13.
- Pengelompokan (sesuai keputusan Tuan Putri, 3 Des 2026):
  - **Harus ditarik = semua unit di Sheet = 38**
  - **Proses penarikan = REPO + INVESTIGATE = 15**
  - **Sudah ditarik = REPAIR + RTO + SOLD = 23**
  - 15 + 23 = 38.
- Kolom tabel: Customer, Tanggal (PJB Date; kosong tampil "-"), Tipe, Model,
  Brand, Serial Number, Status (label grup + status mentah, selalu teks, tidak
  hanya warna). Klik baris untuk detail: PJB No., Class, Location, Remarks, Update.
- Filter: grup (Semua / Proses / Sudah), status mentah, customer, dan pencarian
  serial number / model / customer.

## File
- `index.html` — **versi user (3 Des 2026, aktif)** — single-file, kode Tuan Putri
- `preview.html` — salinan `index.html` versi user
- `index-v1-island.html` — backup `index.html` v1 Island
- `styles.css` — gaya v1 Island (tidak dipakai versi user)
- `app.js` — data + logika v1 Island (tidak dipakai versi user)
- `sheet-snapshot.json` — snapshot mentah Sheet per 3 Des 2026
- `SPEC.md` — spec/keputusan yang disetujui

## Verifikasi v1 Island (3 Des 2026, sebelum serah — berlaku untuk v1, bukan versi user)
Dijalankan dengan Node + stub DOM (`/tmp/verify-dashboard.js`) karena tidak ada
Chromium di VM ini; render visual di browser belum dilakukan — perlu dicek
sekali oleh Tuan Putri saat dibuka di HP/laptop.

- Total unit: **38**; serial number unik 38/38 (tidak ada duplikat/hilang)
- Proses penarikan: **15** (REPO 7 + INVESTIGATE 8)
- Sudah ditarik: **23** (REPAIR 5 + RTO 5 + SOLD 13); 15 + 23 = 38 ✔
- Rincian mentah: 7 / 8 / 5 / 5 / 13 ✔
- Filter Semua: 38 baris; Proses: 15; Sudah: 23; REPO: 7; SOLD: 13 ✔
- Cari serial `66SE20EWNR5000529`: 1 baris; cari "alpali": 2 baris;
  customer PT Bara Sukses Nusantara: 32 baris; cari "ME210W": 12 baris ✔
- Cari yang tidak cocok: 0 baris + pesan empty state tampil ✔
- Klik baris: detail tampil (lokasi, Remarks, Update) ✔
- Tanggal kosong (6 baris, No 33–38) tampil "-" ✔
- Sintaks JS lolos `node --check`; `index.html` merujuk `styles.css` dan `app.js` ✔

## Yang belum / tahap berikutnya
- Deploy ke GitHub + Cloudflare Pages (belum dilakukan — sesuai instruksi).
- Refresh data otomatis dari Sheet dan ubah status langsung dari web (bukan v1).
