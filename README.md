# Smart Vending Machine

Proyek ini adalah sistem lengkap untuk **Smart Vending Machine** yang terdiri dari antarmuka Web (React), Backend API (Node.js), dan Aplikasi Mobile (React Native / Expo).

## 🌟 Fitur Utama

### 1. Fitur Pelanggan (Customer)
- **Katalog Produk:** Pelanggan dapat melihat daftar produk yang tersedia di dalam mesin vending secara interaktif.
- **Keranjang Belanja (Cart):** Memilih dan memasukkan beberapa produk sekaligus ke dalam keranjang sebelum melakukan proses pembayaran.
- **Transaksi:** Melakukan proses checkout/pembayaran produk secara digital.

### 2. Fitur Admin (Admin Panel)
- **Manajemen Inventori:** Admin dapat menambah, mengubah, atau menghapus produk dari mesin vending.
- **Laporan Transaksi:** Melihat seluruh riwayat transaksi (penjualan) yang pernah terjadi melalui mesin.
- **Dashboard Admin:** Antarmuka khusus untuk memonitor status produk dan aktivitas secara keseluruhan.

### 3. Autentikasi dan Keamanan
- **Login & Register:** Sistem autentikasi pengguna baik untuk pelanggan biasa maupun Admin.
- **Verifikasi (Verify):** Keamanan ekstra untuk proses login / verifikasi akun.

### 4. Fitur Real-time
- **Socket.io Integration:** Pembaruan status produk, stok, dan transaksi berjalan secara real-time tanpa harus me-refresh halaman (menggunakan WebSocket).

---

## 📂 Struktur Proyek

- `/src` : Source code untuk Frontend Web (React.js). Terdapat halaman utama seperti `CustomerPage`, `AdminPage`, `LoginPage`, dan `TransactionPage`.
- `/backend` : Server dan API yang dibangun menggunakan Node.js dan Express. Mengatur rute, database (`db.js`), dan logika pengontrol (`vendingController.js`).
- `/smartvendingmachine` : Source code untuk Aplikasi Mobile yang dibangun dengan React Native (Expo).

---

## 🚀 Panduan Penggunaan (Getting Started)

### 1. Menjalankan Backend API
Buka terminal baru, lalu masuk ke folder backend dan jalankan server:
```bash
cd backend
npm install
npm start
```

### 2. Menjalankan Frontend Web (React)
Buka terminal baru di direktori utama (root), lalu jalankan perintah berikut:
```bash
npm install
npm start
```
Aplikasi web akan terbuka otomatis di [http://localhost:3000](http://localhost:3000).

### 3. Menjalankan Aplikasi Mobile (Expo)
Buka terminal baru, lalu masuk ke folder aplikasi mobile Expo dan jalankan server Expo:
```bash
cd smartvendingmachine
npm install
npm run start
```
Anda bisa membuka aplikasi mobile tersebut menggunakan aplikasi **Expo Go** di smartphone Anda dengan melakukan scan QR Code yang muncul di terminal.

---

## 🛠️ Teknologi yang Digunakan
- **Frontend Web:** React.js, HTML, CSS
- **Mobile App:** React Native, Expo
- **Backend:** Node.js, Express.js
- **Real-time Engine:** Socket.io
