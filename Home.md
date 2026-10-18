# Selamat Datang di Wiki Perpustakaan SMPN 1 Taman Sidoarjo! 👋

Wiki ini berisi dokumentasi lengkap, panduan penggunaan, dan panduan teknis untuk aplikasi Perpustakaan Sekolah. 

Jika kamu mencari cara mengunduh aplikasi atau fitur utamanya, silakan kembali ke [Halaman Utama Repositori (README)](https://github.com/syurell-dev/web-perpus).

---

## 📚 Daftar Isi Dokumentasi

Silakan klik tautan di bawah ini untuk membaca panduan lebih detail (kamu bisa membuat halaman baru dengan judul yang sama persis seperti tautan di bawah).

### Untuk Pengguna (Petugas Perpustakaan)
*   **[Panduan Pengguna](Panduan-Pengguna)**: Cara menggunakan Mode Scan (Buku Tamu), meminjam buku, mencetak kartu, dan melihat laporan.
*   **[Pertanyaan Umum (FAQ)](Pertanyaan-Umum)**: Solusi untuk masalah umum (misal: port 3000 bentrok, database terkunci).

### Untuk Developer / Kontributor
*   **[Panduan Instalasi](Panduan-Instalasi)**: Cara menjalankan aplikasi dalam mode *Development* (Node.js).
*   **[Dokumentasi API](Dokumentasi-API)**: Daftar *endpoint* backend yang tersedia.
*   **[Struktur Database](Struktur-Database)**: Penjelasan tabel-tabel SQLite yang digunakan.
*   **[Panduan Kontribusi](Panduan-Kontribusi)**: Aturan *coding style*, cara melakukan *pull request*, dan standar *commit*.

---

## ✨ Fitur Utama Aplikasi
1. **Mode Zero-UI**: Siswa cukup scan buku/kartu tanpa perlu petugas klik apapun.
2. **Buku Tamu Otomatis**: Membedakan siswa yang datang untuk "Baca di Tempat" vs "Pinjam Buku".
3. **Offline-Ready**: Tidak butuh koneksi internet, berjalan penuh di `localhost`.
4. **Keamanan Terjamin**: Login admin, enkripsi password (`scrypt`), dan proteksi XSS/CSRF.

---
*Dokumentasi ini dikelola oleh Surya Hartono (@syurell-dev).*