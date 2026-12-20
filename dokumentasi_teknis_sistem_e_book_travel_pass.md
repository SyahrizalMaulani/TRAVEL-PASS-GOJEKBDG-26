# Dokumentasi Teknis & Arsitektur Sistem: E-Book Travel Pass (YUKLIBUR Bandung 2026)

Dokumen ini menjelaskan secara menyeluruh arsitektur, alur kerja, skema database, spesifikasi API, dan struktur kode untuk aplikasi web **E-Book Travel Pass (YUKLIBUR Bandung 2026)** milik Gojek Bandung.

---

## 1. Gambaran Umum & Tech Stack

Sistem ini dirancang sebagai **Serverless Web App** yang ringan, cepat diakses dari ponsel wisatawan, dan bebas biaya server (_zero-cost hosting_).

Link Githun: https://github.com/SyahrizalMaulani/TRAVEL-PASS-GOJEKBDG-26

| Komponen                   | Teknologi                             | Fungsi Utama                                                                                         |
| :------------------------- | :------------------------------------ | :--------------------------------------------------------------------------------------------------- |
| **Frontend (Client)**      | HTML5, Vanilla JS, Tailwind CSS (CDN) | Antarmuka E-Book interaktif untuk Traveler (`index.html`) dan Scanner untuk SPG (`spg.html`).        |
| **QR Generator & Scanner** | `qrcodejs` / `html5-qrcode`           | Membuat QR Code unik di sisi Traveler dan memindai lewat kamera di sisi SPG.                         |
| **Hosting Frontend**       | GitHub Pages                          | Menyajikan file statis secara cepat via HTTPS (wajib untuk akses kamera browser di `spg.html`).      |
| **Backend / API**          | Google Apps Script (`Code.gs`)        | Menangani logika bisnis, validasi PIN SPG, pencatatan stamp, dan API endpoints (`doGet` & `doPost`). |
| **Database**               | Google Sheets                         | Menyimpan data Traveler, Master Merchant, dan Log Transaksi Stamp secara real-time.                  |

---

## 2. Struktur Direktori & File Proyek

```text
yuklibur-travel-pass/
├── index.html          # Aplikasi utama untuk Customer / Traveler (E-Book, QR, Auto-polling)
├── spg.html            # Portal SPG untuk validasi & scan QR Code merchant
├── config.js           # Konfigurasi global (URL Web App GAS, daftar merchant, konstanta)
├── code.gs             # Kode Google Apps Script (disalin ke editor Apps Script Google Sheets)
│
└── Font                # Font untuk di dalam website nyaa
    └── GoToSans-ExtendedBold.ttf   # Digunakan untuk  judul biasa, sub judul, yang harus bold, teks biasa
    └── GoToSans-ExtendedExtraBold.ttf    # Digunakan untuk judul utama, judul besar, higlight, fokus utama
    └── GoToSans-ExtendedLight.ttf      # Digunakan untuk deskripsi, keterangan
└── assets/             # Aset gambar (Cover, ilustrasi Bandung, logo merchant)
    ├── LOGO - GOJEK 2.png
    ├── Travel-Pass---Cover@4.png
    └── Travel-Pass---Page-1---2@4.png
    └── Travel-Pass---Page-2---3@4.png
    └── Travel-Pass---Page-3---4@4.png

```

---

## 3. Skema Database (Google Sheets)

Buat satu file Google Sheets baru dengan 3 tab (_worksheet_) berikut:

### Tab 1: `Users` (Data Traveler & Progres Stamp)

| Kolom | Nama Header      | Tipe Data | Keterangan                                               |
| :---: | :--------------- | :-------- | :------------------------------------------------------- |
|   A   | `traveler_id`    | String    | ID Unik dari parameter URL (contoh: `TP001`, `TP002`)    |
|   B   | `nama_lengkap`   | String    | Nama lengkap saat aktivasi (digunakan untuk login ulang) |
|   C   | `no_wa`          | String    | Nomor WhatsApp aktif traveler                            |
|   D   | `email`          | String    | Email traveler (opsional)                                |
|   E   | `waktu_aktivasi` | Timestamp | Tanggal & jam pertama kali aktivasi E-Book               |
|   F   | `total_stamp`    | Number    | Total stamp terkumpul (`0` - `8`)                        |
|   G   | `status_reward`  | String    | `BELUM` / `ELIGIBLE` / `CLAIMED`                         |

### Tab 2: `Merchants` (Master Data & PIN SPG)

| Kolom | Nama Header     | Tipe Data | Keterangan                                                            |
| :---: | :-------------- | :-------- | :-------------------------------------------------------------------- |
|   A   | `merchant_id`   | String    | ID unik merchant (contoh: `M01` - `M08`)                              |
|   B   | `nama_merchant` | String    | Nama tampil di E-Book (contoh: `Kupat Tahu Gempol`)                   |
|   C   | `kategori`      | String    | `Kuliner` / `Kafe` / `Destinasi` / `Oleh-oleh`                        |
|   D   | `promo_label`   | String    | Benefit eksklusif (contoh: `Special Price`, `Free salt bread sesame`) |
|   E   | `pin_spg`       | String    | PIN 4 digit untuk login SPG di lokasi (contoh: `1101`)                |
|   F   | `aktif`         | Boolean   | `TRUE` / `FALSE`                                                      |

### Tab 3: `StampLogs` (Riwayat Validasi Stamp)

| Kolom | Nama Header   | Tipe Data | Keterangan                                               |
| :---: | :------------ | :-------- | :------------------------------------------------------- |
|   A   | `timestamp`   | Timestamp | Waktu SPG berhasil melakukan scan                        |
|   B   | `traveler_id` | String    | ID Traveler yang di-scan                                 |
|   C   | `merchant_id` | String    | ID Merchant tempat klaim stamp                           |
|   D   | `pin_spg`     | String    | PIN SPG yang memvalidasi                                 |
|   E   | `status`      | String    | `VALID` (mencegah duplikasi stamp di merchant yang sama) |

---

## 4. Alur Data & Diagram Interaksi (User Flow)

```text
[TRAVELER (index.html)]                  [GOOGLE APPS SCRIPT (Code.gs)]              [SPG (spg.html)]
         |                                             |                                     |
         |-- 1. Buka ?id=TP001 ----------------------->|                                     |
         |      GET ?action=getUser&id=TP001           |                                     |
         |<-- 2. Return profil & daftar stamp ---------|                                     |
         |                                             |                                     |
         |-- 3. Tap "STAMP HERE" (muncul QR Code)      |                                     |
         |      Mulai Auto-Polling (tiap 3-5 detik)    |                                     |
         |                                             |<-- 4. Login SPG (PIN: 1101) --------|
         |                                             |    GET ?action=verifyPin&pin=1101   |
         |                                             |                                     |
         |                                             |<-- 5. Scan QR Traveler -------------|
         |                                             |    POST {action:"addStamp",         |
         |                                             |          traveler_id:"TP001",       |
         |                                             |          merchant_id:"M01",         |
         |                                             |          pin:"1101"}                |
         |                                             |                                     |
         |<-- 6. Polling mendeteksi stamp baru --------|                                     |
         |      UI otomatis berubah jadi "STAMPED!"    |                                     |
         |      Progres naik (mis: 0/8 -> 1/8)         |                                     |
```

---

## 5. Spesifikasi API (`Code.gs`)

### A. Endpoint `GET` (`doGet(e)`)

- **`?action=getUser&id={traveler_id}`**
  - Mengambil data profil traveler dan array `merchant_id` yang sudah berhasil di-stamp.
- **`?action=verifyPin&pin={pin_spg}`**
  - Memvalidasi PIN SPG saat login di `spg.html` dan mengembalikan data merchant terkait.

### B. Endpoint `POST` (`doPost(e)`)

- **`action: "activateUser"`**
  - Payload: `{ action, traveler_id, nama_lengkap, no_wa, email }`
  - Menyimpan atau memperbarui data aktivasi traveler di tab `Users`.
- **`action: "addStamp"`**
  - Payload: `{ action, traveler_id, merchant_id, pin_spg }`
  - Validasi berlapis: Cek PIN merchant -> Cek apakah traveler sudah pernah klaim di merchant tersebut -> Tambah baris ke `StampLogs` -> Update `total_stamp` di tab `Users`.

---

## 6. Struktur Kode Inti (Boilerplate)

### A. `config.js`

Menyimpan URL deployment Google Apps Script dan daftar merchant cadangan/konfigurasi UI agar mudah diubah tanpa menyentuh logika HTML.

```javascript
const CONFIG = {
  // Ganti dengan URL /exec hasil Deploy Web App dari Google Apps Script
  API_URL: "https://script.google.com/macros/s/AKfycbx.../exec",

  // Interval auto-polling saat modal QR Code terbuka (dalam milidetik)
  POLLING_INTERVAL_MS: 3000,

  // Target maksimal stamp
  TOTAL_STAMPS: 8,

  // Daftar rute merchant yang tampil di E-Book
  MERCHANTS: [
    { id: "M01", name: "Kupat Tahu Gempol", promo: "Special Price", desc: "Kuliner legendaris Bandung dengan racikan bumbu kacang." },
    { id: "M02", name: "Roti Macan", promo: "Free salt bread sesame", desc: "Ikon kuliner Bandung dengan roti lembut dan varian rasa unik." },
    { id: "M03", name: "Any Assembly", promo: "Harga bundling diskon 15%", desc: "Tempat nongkrong estetik dengan pilihan kopi dan hidangan kekinian." },
    { id: "M04", name: "Festival Citylink", promo: "Voucher belanja", desc: "Destinasi belanja, kuliner, dan hiburan keluarga." },
    { id: "M05", name: "Wale Warung Lela", promo: "Free makanan", desc: "Sejak 1995, menyajikan mie yamin legendaris khas Bandung." },
    { id: "M06", name: "Warisan Kue Oleh-Oleh", promo: "Voucher potongan harga", desc: "Menghidupkan kembali rasa dan cerita Bandung dalam setiap gigitan." },
    { id: "M07", name: "Bumi Hejo", promo: "Voucher belanja", desc: "Urban Park Bumi Hejo: spot hijau santai dan kulineran." },
    { id: "M08", name: "Merchant Partner 8", promo: "Special Offer", desc: "Sesuaikan dengan merchant pengganti final." },
  ],
};
```

### B. `Code.gs` (Google Apps Script)

Struktur fungsi utama untuk API Backend:

```javascript
const SS = SpreadsheetApp.getActiveSpreadsheet();

function doGet(e) {
  const action = e.parameter.action;
  if (action === "getUser") {
    return jsonResponse(getUserData(e.parameter.id));
  }
  if (action === "verifyPin") {
    return jsonResponse(verifyMerchantPin(e.parameter.pin));
  }
  return jsonResponse({ status: "error", message: "Invalid GET action" });
}

function doPost(e) {
  try {
    const data = JSON.parse(e.postData.contents);
    if (data.action === "activateUser") {
      return jsonResponse(activateUser(data));
    }
    if (data.action === "addStamp") {
      return jsonResponse(addStampLog(data));
    }
    return jsonResponse({ status: "error", message: "Invalid POST action" });
  } catch (err) {
    return jsonResponse({ status: "error", message: err.toString() });
  }
}

function getUserData(travelerId) {
  const userSheet = SS.getSheetByName("Users");
  const logSheet = SS.getSheetByName("StampLogs");
  // 1. Cari baris travelerId di tab Users
  // 2. Kumpulkan semua merchant_id milik travelerId dari tab StampLogs
  return {
    status: "success",
    traveler_id: travelerId,
    registered: true, // ubah dinamis berdasarkan hasil pencarian
    stamps: [], // array berisi ["M01", "M02", ...]
  };
}

function verifyMerchantPin(pin) {
  const sheet = SS.getSheetByName("Merchants");
  const rows = sheet.getDataRange().getValues();
  for (let i = 1; i < rows.length; i++) {
    if (String(rows[i][4]) === String(pin) && rows[i][5] === true) {
      return { status: "success", merchant_id: rows[i][0], nama_merchant: rows[i][1] };
    }
  }
  return { status: "error", message: "PIN SPG tidak valid" };
}

function activateUser(payload) {
  const sheet = SS.getSheetByName("Users");
  sheet.appendRow([payload.traveler_id, payload.nama_lengkap, payload.no_wa, payload.email || "", new Date(), 0, "BELUM"]);
  return { status: "success", message: "Aktivasi berhasil" };
}

function addStampLog(payload) {
  const merchant = verifyMerchantPin(payload.pin_spg);
  if (merchant.status !== "success") return merchant;

  const logSheet = SS.getSheetByName("StampLogs");
  // Cek duplikasi stamp (traveler_id + merchant_id) sebelum appendRow
  logSheet.appendRow([new Date(), payload.traveler_id, merchant.merchant_id, payload.pin_spg, "VALID"]);
  // Rehitung total_stamp di tab Users
  return { status: "success", message: "Stamp berhasil ditambahkan!", merchant_id: merchant.merchant_id };
}

function jsonResponse(obj) {
  return ContentService.createTextOutput(JSON.stringify(obj)).setMimeType(ContentService.MimeType.JSON);
}
```

### C. Struktur Modul `index.html` (Traveler Side)

1. **Header & Status Bar:** Menampilkan logo Gojek YUKLIBUR, sapaan nama Traveler, dan progres badge (`0 / 8 Stamp`).
2. **View Aktivasi / Login:** Modal atau halaman awal jika `?id=TP001` belum terdaftar di database.
3. **E-Book Rute Merchant:** Daftar kartu merchant yang di-render dinamis dari `CONFIG.MERCHANTS`. Setiap kartu punya tombol lingkaran **STAMP HERE** (atau stempel hijau jika `merchant_id` sudah ada di array `stamps`).
4. **Modal QR Code & Auto-Polling:**
   - Saat **STAMP HERE** diklik, QR Code di-generate dengan isi JSON sederhana: `{"id":"TP001","m":"M01"}` atau string `TP001|M01`.
   - Menjalankan `setInterval` memanggil `GET ?action=getUser&id=TP001`. Begitu `M01` masuk ke array `stamps`, modal otomatis tertutup dan memunculkan animasi sukses.
5. **Footer Info T-Hub:** Informasi 4 lokasi penukaran reward (Stasiun Bandung, KCIC Padalarang, Bandara Husein Sastranegara, dan Stasiun Kiaracondong) serta kode promo `YUKLIBUR`, `GOSTASIUN`, `GOBANDARA`.

### D. Struktur Modul `spg.html` (SPG Side)

1. **Layar Login SPG:** Form input PIN 4 digit (`pin_spg`). Validasi via `GET ?action=verifyPin&pin=...` dan simpan sesi sementara di `sessionStorage`.
2. **Scanner Kamera (`html5-qrcode`):** Membuka kamera belakang ponsel SPG untuk memindai QR Code dari layar Traveler.
3. **Input Manual (Fallback):** Kolom teks untuk memasukkan `traveler_id` (misalnya `TP001`) secara manual jika layar ponsel Traveler terlalu redup atau kamera SPG terkendala.
4. **Notifikasi Hasil Validasi:** Pop-up hijau (**Stamp Berhasil!**) atau merah (**Sudah Pernah Klaim / ID Tidak Ditemukan**).

---

## 7. Checklist Deployment

1. **Setup Google Sheets:** Buat 3 tab (`Users`, `Merchants`, `StampLogs`) sesuai skema di atas dan isi data 8 merchant beserta PIN SPG uniknya.
2. **Deploy Google Apps Script:**
   - Buka `Extensions > Apps Script` di Google Sheets.
   - Tempel kode `Code.gs`.
   - Klik **Deploy > New Deployment > Web App**.
   - Atur _Execute as_: **Me**, _Who has access_: **Anyone**.
   - Salin URL `/exec` ke dalam file `config.js`.
3. **Publish ke GitHub Pages:**
   - Push seluruh file (`index.html`, `spg.html`, `config.js`, `assets/`) ke repository GitHub.
   - Aktifkan GitHub Pages dari _branch_ `main`.
4. **Uji Coba End-to-End:**
   - Akses `https://<username>.github.io/<repo>/?id=TEST01`.
   - Lakukan aktivasi, buka QR Code, lalu scan menggunakan `spg.html` dengan PIN `1101`.
   - Pastikan baris baru masuk di tab `StampLogs` dan progres di `index.html` otomatis berubah.
