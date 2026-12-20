# Gojek Travel Pass E-Book (GitHub Pages + Google Apps Script)

## Isi Paket File

- `index.html` — Halaman E-Book Customer (Tailwind CSS + QR Generator + Auto-polling)
- `spg.html` — Halaman Scanner Kamera untuk SPG (Tailwind CSS + `html5-qrcode`)
- `config.js` — Konfigurasi `API_URL` Web App Apps Script & daftar 8 merchant
- `Code.gs` — Kode Backend API untuk ditempel di Google Apps Script (`doGet` & `doPost`)

## Langkah Setup Cepat

1. **Siapkan Database Google Sheets**
   - Impor file `Travel_Pass_Database.xlsx` ke Google Sheets (File → Import → Upload → Replace spreadsheet).
2. **Deploy Backend Apps Script**
   - Buka **Extensions → Apps Script**, tempel isi file `Code.gs`, lalu klik **Save**.
   - Klik **Deploy → Manage deployments → Edit** pada deployment Web App yang URL-nya dipakai di `config.js`, lalu pilih **New version** dan deploy. Jika belum ada deployment, gunakan **Deploy → New deployment → Web app**:
     - _Execute as:_ **Me**
     - _Who has access:_ **Anyone**
   - Jalankan pemeriksaan read-only dengan membuka `<URL /exec>?action=health`. Pastikan respons `ok: true`, `spreadsheet_id` sama dengan spreadsheet target, dan ketiga tab (`Customers`, `Merchants`, `Logs_Validasi`) ditemukan.
   - Salin URL `/exec` yang muncul.
3. **Update `config.js` & Upload ke GitHub**
   - Tempel URL `/exec` ke variabel `API_URL` di dalam `config.js`.
   - Upload `index.html`, `spg.html`, dan `config.js` ke repository GitHub, lalu aktifkan **Settings → Pages → Branch `main`**.
4. **Uji Coba**
   - Customer: `https://<username>.github.io/<repo>/?id=TP001`
   - SPG: `https://<username>.github.io/<repo>/spg.html` (contoh PIN: `1101` untuk Kupat Tahu Gempol)

## Jika Aktivasi atau Stamp Tidak Tersimpan

- Pastikan deployment Web App berjalan sebagai **Me** dan aksesnya **Anyone**.
- Setelah mengubah `Code.gs`, deploy **New version** pada deployment yang sama. URL `/exec` harus sama dengan `API_URL` di `config.js`; perubahan source saja tidak memperbarui versi deployment.
- Buka `<URL /exec>?action=health`. Pemeriksaan ini tidak mengubah spreadsheet dan mengembalikan ID spreadsheet serta status tiga tab yang diperlukan.
- Struktur Excel patokan sudah cocok: tab `Customers` memiliki header `id`, `nama`, `no_wa`, `asal`, `total_stamp`, `M01`–`M08`; tab `Merchants` dan `Logs_Validasi` juga tersedia. Jika respons API menyebut header/tab tidak ditemukan, periksa tab dan header pada spreadsheet yang ditunjuk oleh `spreadsheet_id`.
- Pesan koneksi pada halaman customer/SPG sekarang menampilkan error fetch yang lebih spesifik. Pesan seperti `Failed to fetch` biasanya berarti URL deployment/akses/CORS; pesan `Terjadi kesalahan server` berarti Apps Script sudah terhubung tetapi gagal mengakses atau menulis spreadsheet.
