# 🔌 Dokumentasi API

Semua API dilindungi oleh sistem autentikasi (kecuali login). Endpoint yang mengubah data (POST, PUT, DELETE) memerlukan verifikasi CSRF Origin dan session cookie yang valid.

### Autentikasi
- `POST /api/auth/login` : Login pengguna, mengembalikan cookie session.
- `POST /api/auth/logout` : Menghapus session.
- `POST /api/auth/change-password` : Mengubah password admin.

### Buku
- `GET /api/buku` : Mendapatkan daftar buku (mendukung pagination, search, filter kategori).
- `POST /api/buku` : Menambah buku baru.
- `PUT /api/buku/:id` : Mengubah data buku.
- `DELETE /api/buku/:id` : Menghapus buku.

### Anggota
- `GET /api/anggota` : Mendapatkan daftar anggota.
- `POST /api/anggota` : Menambah anggota baru.
- `POST /api/anggota/import` : Import data anggota secara massal (format JSON array dari CSV).
- `GET /api/anggota/export` : Download data anggota dalam format CSV.

### Peminjaman & Pengembalian
- `GET /api/peminjaman` : Mendapatkan riwayat transaksi.
- `POST /api/peminjaman` : Membuat transaksi peminjaman baru.
- `POST /api/peminjaman/:id/kembalikan` : Memproses pengembalian buku dan menghitung denda.

### Mode Scan (Zero-UI)
- `GET /api/scan/lookup/:kode` : Mencari data berdasarkan kode buku, ISBN, NIS, atau barcode EAN-13.
- `POST /api/scan/proses` : Memproses peminjaman/pengembalian sekaligus (auto-detect).
- `POST /api/scan/tamu` : Mencatat buku tamu (masuk perpustakaan).

### Laporan
- `GET /api/laporan/dashboard` : Data statistik untuk halaman utama.
- `GET /api/laporan/peminjaman` : Laporan transaksi peminjaman.
- `GET /api/laporan/kunjungan` : Laporan buku tamu.
- `GET /api/laporan/export-peminjaman` : Download laporan peminjaman (CSV).
- `GET /api/laporan/export-kunjungan` : Download laporan buku tamu (CSV).

---
*Kembali ke [Home](Home)*