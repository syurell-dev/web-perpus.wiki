# 📖 Panduan Pengguna (Petugas Perpustakaan)

Panduan ini ditujukan untuk petugas perpustakaan agar dapat menggunakan aplikasi dengan mudah.

---

## 1. Login Pertama Kali
1. Buka browser dan ketik `http://localhost:3000`.
2. Aplikasi akan meminta *Password*.
3. **Password admin** akan muncul di jendela hitam (CMD) saat aplikasi pertama kali dijalankan. Catat password tersebut.
4. Masukkan password, lalu aplikasi akan meminta kamu untuk **mengganti password** tersebut dengan yang baru (minimal 8 karakter).
5. Simpan password baru di tempat yang aman.

---

## 2. Mode Buku Tamu & Peminjaman (Mode Scan)

Ini adalah fitur andalan! Petugas **tidak perlu klik apa pun** saat melayani siswa. Buka menu **Scan Mode** di sidebar.

### A. Siswa Hanya Ingin Membaca (Buku Tamu)
1. Siswa datang ke meja tanpa membawa buku.
2. Langsung **Scan Kartu Anggota (NIS)** milik siswa.
3. Layar akan berubah menjadi **Hijau** dan berbunyi *bip*: *"Selamat Datang! BACA DI TEMPAT"*.
4. Data siswa otomatis tercatat di Laporan.

### B. Siswa Ingin Meminjam Buku
1. Siswa menaruh buku di meja.
2. Petugas **Scan Barcode Buku** (satu per satu). Buku akan masuk ke daftar keranjang di layar.
3. Setelah semua buku discan, **Scan Kartu Anggota (NIS)** siswa.
4. Layar akan menampilkan tanda *"Selesai"* dan otomatis mencatat peminjaman.
5. *(Sistem akan mencatat siswa ini sebagai "MEMINJAM BUKU" di laporan).*

### C. Siswa Ingin Mengembalikan Buku
1. Siswa menaruh buku yang akan dikembalikan.
2. Petugas **Scan Barcode Buku**.
3. **Scan Kartu Anggota (NIS)** siswa.
4. Sistem akan otomatis menghitung denda (jika terlambat) dan menandai buku sudah kembali.

---

## 3. Melihat Laporan
Buka menu **Laporan** di sidebar. Ada 3 tab:
1. **Peminjaman**: Melihat riwayat pinjam, denda, dan transaksi.
2. **Statistik Buku**: Melihat buku apa saja yang paling sering dipinjam.
3. **Buku Tamu**: Melihat daftar siswa yang datang (bisa difilter "Baca di Tempat" atau "Pinjam Buku").

*Semua laporan bisa di-Export ke Excel (CSV) atau di-Print PDF.*

---

## 4. Cetak Kartu & Barcode
- Buka menu **Pengaturan**.
- **Cetak Kartu Anggota**: Pilih nama siswa, lalu klik Cetak. (Bisa save as PDF atau print langsung).
- **Cetak Barcode Buku**: Klik "Buka Halaman Barcode Buku" untuk mencetak barcode semua koleksi buku.

---

## 5. Backup Data (PENTING!)
Lakukan ini seminggu sekali agar data tidak hilang.
1. Buka menu **Pengaturan**.
2. Klik tombol **Download Backup Sekarang**.
3. Simpan file `.db` yang ter-download ke Flashdisk atau Google Drive.