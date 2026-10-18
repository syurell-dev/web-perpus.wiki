# ❓ Pertanyaan Umum (FAQ)

Kumpulan solusi untuk masalah yang sering terjadi saat menggunakan aplikasi Perpustakaan.

---

### 1. Aplikasi tidak bisa dibuka (localhost menolak koneksi)
**Penyebab:** Server Node.js sedang tidak berjalan.
**Solusi:** 
- Jika menggunakan Versi Portable, pastikan kamu sudah dobel-klik `start.bat` dan jendela hitam (CMD) tidak tertutup.
- Jika menggunakan mode Development, pastikan terminal menjalankan `npm run dev`.

### 2. Muncul error "Port 3000 is already in use"
**Penyebab:** Ada aplikasi lain (atau jendela CMD lain) yang sudah menggunakan port 3000.
**Solusi:** Tutup jendela CMD/server lain yang sedang berjalan, lalu jalankan ulang `start.bat`.

### 3. Lupa Password Admin, bagaimana cara reset?
**Solusi:** 
Karena data disimpan secara lokal, cara mereset password adalah dengan menghapus file database.
1. Tutup aplikasi (matikan server).
2. Buka folder `app/database/` (atau `database/` jika mode dev).
3. Hapus file `perpus.db` (pastikan kamu sudah backup datanya!).
4. Jalankan aplikasi kembali. Password admin baru akan muncul di layar CMD.

### 4. Error "EBADENGINE required node >=22"
**Penyebab:** Kamu mencoba menjalankan kode sumber menggunakan Node.js versi lama (di bawah v22).
**Solusi:** Uninstall Node.js lama, lalu install Node.js versi 22 LTS dari situs resmi nodejs.org.

### 5. Data siswa dan buku hilang setelah update aplikasi
**Penyebab:** File ZIP versi baru diekstrak ke folder yang berbeda, atau folder `database` tertimpa.
**Solusi:** 
- Selalu backup data dari menu **Pengaturan → Download Backup**.
- Saat update ke versi ZIP baru, pindahkan folder `database` dari instalasi lama ke folder instalasi baru.

### 6. Scan Barcode tidak berfungsi
**Solusi:** 
- Pastikan kursor mouse sedang berada di dalam kotak input "Scan Barcode".
- Pastikan alat scanner dalam mode "Keyboard Wedge" (bawaan standar).
- Jika barcode tidak terbaca, coba ganti kertas atau bersihkan lensa scanner.

---
*Kembali ke [Home](Home)*