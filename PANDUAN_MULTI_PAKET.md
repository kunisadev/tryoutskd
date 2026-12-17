# Panduan Multi-Paket Tryout SKD (`tryoutskd`) + `tokokuni`

Arsitektur ini memisahkan database soal (`tryoutskd`) dari database toko (`tokokuni`), namun seluruh pemesanan, pembayaran Mayar, dan penerbitan token unik tetap **terpusat di `tokokuni`**.

## 1. Pemasangan Awal (Sekali Saja)
1. **Repo GitHub `kunisadev/tryoutskd`:**
   - Upload `1_repo_tryoutskd/index.html` ke repositori `tryoutskd` lalu aktifkan GitHub Pages (`https://kunisadev.github.io/tryoutskd`).
2. **Apps Script Spreadsheet `tryoutskd`:**
   - Buka Extensions → Apps Script di spreadsheet soal Anda (`paket1`, `Hasil_Tryout`, `Tokens`).
   - Tempel seluruh isi `2_apps_script_tryoutskd/Code.gs`, simpan, lalu **Deploy → Manage deployments → Edit → New version → Deploy** (*Execute as: Me*, *Who has access: Anyone*).
3. **Update `tokokuni`:**
   - Timpa `assets/app.js` di repo `tokokuni` dengan `3_update_tokokuni/assets/app.js`.
   - Perbarui `Code.gs` di Apps Script spreadsheet `tokokuni` dengan `3_update_tokokuni/google-apps-script/Code.gs`, lalu **Deploy → Manage deployments → Edit → New version → Deploy**.

## 2. Cara Menambah Paket 2, Paket 3, dst. (0% Coding!)
Setiap kali ingin merilis paket soal baru:
1. Di Spreadsheet **`tryoutskd`**, klik `+` untuk membuat tab baru bernama `paket2` (lalu `paket3`, `paket4`, dst.).
2. Tempel soal dengan 12 header yang sama persis seperti `paket1`:
   `no | Kategori | subtes | pertanyaan | opsi_a | opsi_b | opsi_c | opsi_d | opsi_e | kunci_atau_bobot | pembahasan | svg_gambar`
3. Di Spreadsheet **`tokokuni`** (tab `Produk`), tambahkan 1 baris produk baru:
   - `id_produk`: `SKD-PKT2` (untuk paket 3: `SKD-PKT3`, dst.)
   - `jenis_akses`: `GITHUB`
   - `link_tujuan`: `https://kunisadev.github.io/tryoutskd/?paket=paket2`
   - `tipe_harga` & `harga`: `GRATIS` (`0`) atau `BERBAYAR` (plus `link_mayar`).
   - `status`: `AKTIF`

Selesai! Otomatis:
- Judul ujian, autosave lokal, dan klasemen Top 10 terpisah per paket.
- Token dari `tokokuni` untuk `paket2` **tidak bisa** dipakai membuka `paket1` atau `paket3` (terkunci khusus sesuai paketnya).
- Setelah peserta mengirim jawaban, token otomatis berubah status menjadi `TERPAKAI` di `tokokuni`.
