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
   - Klik **Deploy → New deployment → Web app**:
     - _Execute as:_ **Me**
     - _Who has access:_ **Anyone**
   - Salin URL `/exec` yang muncul.
3. **Update `config.js` & Upload ke GitHub**
   - Tempel URL `/exec` ke variabel `API_URL` di dalam `config.js`.
   - Upload `index.html`, `spg.html`, dan `config.js` ke repository GitHub, lalu aktifkan **Settings → Pages → Branch `main`**.
4. **Uji Coba**
   - Customer: `https://<username>.github.io/<repo>/?id=TP001`
   - SPG: `https://<username>.github.io/<repo>/spg.html` (contoh PIN: `1101` untuk Kupat Tahu Gempol)
