# 💻 Panduan Instalasi (Mode Development)

Halaman ini menjelaskan cara menjalankan aplikasi Perpustakaan dari kode sumber (source code) untuk keperluan pengembangan atau kontribusi. 

Jika kamu hanya ingin menggunakan aplikasi tanpa mau repot mengatur kode, silakan gunakan **Versi Portable (ZIP)** yang ada di halaman [Releases](https://github.com/syurell-dev/web-perpus/releases).

---

## Persyaratan Sistem
1. **Node.js versi 22 atau lebih baru** (Wajib, karena menggunakan `better-sqlite3` v13).
2. **Git** (untuk mengunduh repositori).
3. Terminal (CMD / PowerShell / Terminal VSCode).

---

## Langkah-langkah Instalasi

### 1. Clone Repositori
Buka terminal dan jalankan:

    git clone https://github.com/syurell-dev/web-perpus.git
    cd web-perpus

### 2. Install Dependensi
Jalankan perintah berikut untuk mengunduh semua library yang dibutuhkan:

    npm install

### 3. Jalankan Aplikasi (Mode Development)
Setelah instalasi selesai, jalankan:

    npm run dev

Aplikasi akan berjalan di `http://localhost:3000`.

> **Catatan Penting:** Saat pertama kali dijalankan, sistem akan membuat database SQLite baru di folder `database/` dan menampilkan **Password Admin** di terminal. Catat password tersebut untuk login pertama kali.

### 4. Menjalankan Automated Test
Aplikasi ini dilengkapi dengan unit test untuk memastikan keamanan berjalan baik. Pastikan server sedang mati, lalu jalankan:

    npm test

---

## Konfigurasi Host & Port (Opsional)
Secara default, aplikasi berjalan di `127.0.0.1:3000`. Jika ingin mengubahnya (misal agar bisa diakses dari komputer lain di jaringan sekolah), buat file `.env` di root folder dan isi dengan:

    HOST=0.0.0.0
    PORT=8080

*(Peringatan: Mengubah HOST ke `0.0.0.0` membuat aplikasi bisa diakses oleh siapa saja di jaringan yang sama).*

---
*Kembali ke [Home](Home)*