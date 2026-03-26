# 📋 ApotekApp – Panduan Lengkap untuk Pemula

## 🗂️ Struktur Folder Proyek

```
apotek-app/
│
├── server.js            ← Backend (otak aplikasi, Node.js)
├── package.json         ← Daftar library yang dipakai
│
└── public/              ← Semua file yang tampil di browser
    ├── index.html       ← Halaman 1: Dashboard
    ├── data.html        ← Halaman 2: Tabel Data Obat
    ├── form.html        ← Halaman 3: Form Tambah Obat
    └── style.css        ← Tampilan / desain semua halaman
```

---

## 🛠️ LANGKAH 1 – Install Node.js

1. Buka browser, pergi ke: https://nodejs.org
2. Klik tombol **"LTS"** (versi stabil) → unduh & install
3. Setelah install, buka **Command Prompt** (tekan `Windows + R`, ketik `cmd`, Enter)
4. Ketik perintah ini untuk memastikan Node.js terpasang:
   ```
   node --version
   ```
   Jika muncul angka seperti `v20.x.x` → ✅ berhasil!

---

## 📁 LANGKAH 2 – Siapkan Folder Proyek

1. Buat folder baru di komputer Anda, misalnya di `C:\apotek-app\`
2. Salin semua file berikut ke dalam folder tersebut:
   - `server.js`
   - `package.json`
3. Buat subfolder bernama `public` di dalam `apotek-app`
4. Salin file berikut ke dalam folder `public`:
   - `index.html`
   - `data.html`
   - `form.html`
   - `style.css`

Struktur akhir:
```
C:\apotek-app\
├── server.js
├── package.json
└── public\
    ├── index.html
    ├── data.html
    ├── form.html
    └── style.css
```

---

## ⚙️ LANGKAH 3 – Install Library (Express)

1. Buka **Command Prompt**
2. Masuk ke folder proyek dengan perintah:
   ```
   cd C:\apotek-app
   ```
3. Jalankan perintah berikut (hanya perlu sekali):
   ```
   npm install
   ```
4. Tunggu hingga selesai. Akan muncul folder `node_modules` — itu normal!

---

## 🚀 LANGKAH 4 – Jalankan Aplikasi

Masih di Command Prompt yang sama, ketik:
```
node server.js
```

Jika berhasil, akan muncul:
```
✅  Server berjalan di http://localhost:3000
```

---

## 🌐 LANGKAH 5 – Buka di Browser

1. Buka browser (Chrome, Firefox, dll.)
2. Ketik di address bar:
   ```
   http://localhost:3000
   ```
3. Aplikasi akan tampil! 🎉

---

## 📄 Halaman-Halaman Aplikasi

| Halaman       | URL                              | Fungsi                      |
|---------------|----------------------------------|-----------------------------|
| Dashboard     | http://localhost:3000            | Statistik & ringkasan data  |
| Data Obat     | http://localhost:3000/data.html  | Tabel + Edit + Hapus        |
| Tambah Obat   | http://localhost:3000/form.html  | Form input obat baru        |

---

## ✅ Fitur CRUD yang Tersedia

| Operasi | Keterangan                          |
|---------|-------------------------------------|
| Create  | Tambah obat baru via form           |
| Read    | Lihat semua obat di tabel DataTable |
| Update  | Edit data obat via modal popup      |
| Delete  | Hapus obat dengan konfirmasi        |

---

## ❓ Troubleshooting (Jika Ada Masalah)

**Server tidak bisa dijalankan:**
- Pastikan Anda sudah menjalankan `npm install` terlebih dahulu
- Pastikan Anda berada di folder yang benar (`cd C:\apotek-app`)

**Halaman tidak tampil / error:**
- Pastikan `node server.js` sudah berjalan di Command Prompt
- Jangan tutup jendela Command Prompt selama menggunakan aplikasi

**Port sudah dipakai:**
- Jika muncul error "port already in use", ganti PORT di `server.js` baris terakhir dari `3000` ke `3001`
- Lalu akses di `http://localhost:3001`

**Untuk menghentikan server:**
- Tekan `Ctrl + C` di Command Prompt

---

## 📚 Teknologi yang Digunakan

| Teknologi       | Kegunaan                            |
|-----------------|-------------------------------------|
| Node.js         | Backend server                      |
| Express.js      | Framework web untuk Node.js         |
| Bootstrap 5     | Komponen UI & layout responsif      |
| jQuery          | Manipulasi DOM & AJAX               |
| DataTables      | jQuery plugin untuk tabel interaktif|
| jQuery Mask     | jQuery plugin untuk format input    |
| SweetAlert2     | Notifikasi popup yang cantik        |
| Plus Jakarta Sans | Font Google yang modern           |

---

*Dibuat untuk keperluan tugas Web Programming*
