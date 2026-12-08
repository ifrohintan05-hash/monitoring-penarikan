# Cara Update Dashboard Penarikan Sendiri

Panduan untuk Tuan Putri — bahasa gampang, langkah demi langkah.
Dashboard: https://ifrohintan05-hash.github.io/monitoring-penarikan/
Repo: https://github.com/ifrohintan05-hash/monitoring-penarikan

## Aturan nomor 1 (paling penting) — sudah berubah!

**Webnya sekarang membaca Sheet aslinya langsung.**

Jadi kalau mau ubah status unit, **cukup ubah di Google Sheet**,
lalu refresh link webnya — selesai, tidak perlu buka GitHub lagi.

Sheet-nya: **Monitoring Penarikan** di Google Drive.
Web-nya menampilkan isi Sheet itu apa adanya, setiap halaman dibuka.

Webnya **tidak punya tombol edit sama sekali** — siapa pun yang membuka
linknya hanya bisa melihat dan refresh. Jadi tidak ada orang yang bisa
mengubah data dari webnya. Kalau ada yang mau mengubah data, dia harus
minta persetujuan dulu ke Tuan Putri, karena yang bisa mengubah data
hanya orang yang punya akses edit ke Sheet ini.

## Ubah status unit — caranya sekarang

1. Buka Sheet Monitoring Penarikan, ubah status unitnya di kolom Status.
   Contoh: unit Alpali serial `66SE20EWNR5000529` dari `REPO` jadi `REPAIR`.
2. Buka link webnya dan refresh halamannya (tarik ke bawah / tekan F5).
3. Selesai. Status unit itu sudah berubah, dan angka di kartu atas juga
   ikut berubah sendiri — misal REPO berkurang 1, REPAIR bertambah 1.

Status yang boleh dipakai, tulis persis begini, huruf besar semua:

- `INVESTIGATE` — Identified / masih dicari
- `REPO` — proses penarikan
- `REPAIR` — sudah ditarik, lagi repair
- `RTO` — sudah ditarik, RTO
- `PAID` — sudah ditarik, sudah dibayar

Jangan pakai kata lain, misal "Sudah Ditarik" atau "Proses" — webnya hanya
kenal 5 kata di atas. Kalau salah ketik, unit itu tidak tampil di web.

## Kalau mau tambah unit baru

Tambah saja barisnya di Google Sheet, lalu refresh link webnya — unit baru
itu langsung muncul. Tidak perlu buka GitHub.

## Kalau mau ubah tulisan di atas (judul)

Tulisan dan warna masih diubah lewat GitHub, seperti dulu. Datanya saja
yang sekarang dari Sheet.

Tulisan paling atas ada 3 tempat. Semuanya ada di `index.html` yang sama,
caranya sama: cari pakai Ctrl + F, ganti tulisannya saja, yang lain jangan
diutak-atik.

### 1. Judul besar di atas (yang terlihat di web)
Cari: `Monitoring Penarikan Unit MAXIMUS`

Tulisan ini muncul **2 kali** — sekali untuk judul tab browser, sekali untuk
judul besar di halaman. Ganti keduanya dengan tulisan baru yang sama.
Contoh, ganti jadi: `Monitoring Unit Penarikan MATADOR`

Yang diganti hanya tulisannya saja. Tanda `<` `>` di kiri-kanannya jangan
dihapus. Jadi dari:
`<h1 class="text-xl font-bold tracking-tight">Monitoring Penarikan Unit MAXIMUS</h1>`
menjadi:
`<h1 class="text-xl font-bold tracking-tight">Monitoring Unit Penarikan MATADOR</h1>`

### 2. Tulisan kecil di bawah judul
Cari: `Pelacakan Status Investigate, Repo, Repair, RTO & Paid`

Ganti dengan tulisan baru, contoh: `Status unit penarikan — update terbaru
dari Google Sheet`.

### 3. Tulisan di kotak-kotak KPI
Judul kotak ada di bagian `const cards = [`:
`title: "Total Unit"`, `title: "Investigate"`, `title: "Repo / Tarik"`,
`title: "Repair"`, `title: "RTO"`, `title: "Paid"`.
Ganti tulisan di dalam tanda kutip saja, contoh `title: "Paid"` jadi
`title: "Terbayar"`.

Keterangan di bawah angka kotak ada di baris yang sama, bagian
`desc: "..."`, contoh `desc: "unit yang sudah dibayar"`.
Ganti tulisan di dalam tanda kutip saja.

### 4. Simpan dan cek
Buka https://github.com/ifrohintan05-hash/monitoring-penarikan
(pastikan login sebagai ifrohintan05-hash), klik file **`index.html`**,
klik ikon pensil di kanan atas, cari dan ganti seperti di atas, lalu
scroll ke bawah, klik tombol hijau **Commit changes** (klik sekali lagi
untuk konfirmasi). Tunggu **1–3 menit**, lalu refresh link webnya.

## Kalau mau ubah warna

Warna status diatur di satu tempat, bagian `const STATUS_COLORS = {`.
Tiap status punya kode warna (6 huruf/angka setelah tanda `#`):

- INVESTIGATE merah: `#dc2626`
- REPO kuning: `#facc15`
- REPAIR biru muda: `#60a5fa`
- RTO hijau tua: `#166534`
- PAID hijau stabilo: `#a3e635`

Cara ganti: Ctrl + F kode warnanya, contoh `#facc15`, lalu ganti hanya
kode itu dengan kode warna baru, contoh `#f97316` (oranye). Tanda kutip
`"` di kiri-kanan jangan dihapus.

Kode warna itu yang mengatur warna di chart donat, chart batang per tipe
alat, dan titik warna. Satu kode diganti, semua tempat itu ikut berubah.

Cari kode warna baru di Google, ketik saja "color picker" — pilih warna,
salin kodenya yang diawali `#`.

Warna kotak KPI (garis kiri dan tulisan judulnya) diatur di bagian
`const cards = [` juga, contoh `border-yellow-400 text-yellow-600`.
Ganti kata warnanya saja, contoh `yellow` jadi `orange`, dan angkanya
tetap (`400`, `600`).

Simpan seperti langkah 4 di atas.

## Kalau ada yang salah

- **Tanda kutip `"` atau koma `,` hilang** — itu penyebab web error paling
  sering. Periksa baris yang baru diubah, pastikan tiap kata masih
  diapit tanda kutip dan diakhiri koma seperti baris lainnya.
- **Web jadi blank / tidak tampil** — jangan panik, jangan simpan lagi.
  Tutup halaman edit tanpa menyimpan (klik Back / batalkan), lalu bilang
  ke Island. GitHub menyimpan riwayat, jadi versi yang benar bisa
  dikembalikan.
- **Status tidak berubah di web setelah refresh** — lihat tulisan kecil di
  atas kartu: kalau tulisannya "Data langsung dari Google Sheet", berarti
  webnya sudah baca Sheet — cek lagi apakah status yang diketik di Sheet
  sudah persis salah satu dari 5 kata di atas. Kalau tulisannya
  "Tidak bisa membaca Google Sheet", berarti sinyalnya bermasalah: coba
  refresh sekali lagi. Kalau tulisannya "Data dari salinan", berarti
  webnya sedang pakai salinan lama — tunggu beberapa menit, lalu refresh
  lagi.
- **Jangan ubah kata status di dalam `index.html`** — itu sudah tidak
  berpengaruh lagi. Webnya selalu baca dari Sheet setiap dibuka, jadi
  ubahan di file itu akan tertimpa isi Sheet. Ubah status hanya di Sheet.
## Kalau malas update sendiri

Untuk ubah judul atau warna, bilang saja ke Island, contoh pesannya:
> "Island, tolong ganti judul dashboard penarikan jadi Monitoring Unit
> Penarikan MATADOR"

Untuk status unit, tidak perlu minta tolong lagi — ubah di Sheet, refresh
webnya, langsung berubah sendiri. Island juga memantau Sheet tiap pagi
jam 8 dan akan kabari kalau ada perubahan.

---
*Diperbarui 3 Des 2026 — web sekarang membaca Sheet aslinya langsung
(setelah perubahan 3 Des 2026 jam 14:05), dan sejak 3 Des 2026 sore webnya
hanya bisa dilihat, tidak bisa diedit — ubah data hanya lewat Sheet.
Data contoh di panduan ini sesuai Sheet per 3 Des 2026 sore: 39 unit —
INVESTIGATE 8, REPO 8, REPAIR 5, RTO 15, PAID 3.*
