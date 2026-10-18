# 🗄️ Struktur Database

Aplikasi ini menggunakan database **SQLite** (file `perpus.db`) yang dikelola menggunakan library `better-sqlite3`. Database dibuat secara otomatis saat aplikasi pertama kali dijalankan.

Berikut adalah tabel-tabel utama yang digunakan:

### 1. Tabel `users` (Autentikasi)
Menyimpan data admin/pustakawan.
- **id**: Primary Key
- **username**: Username untuk login (unik)
- **password_hash**: Hash password (menggunakan `crypto.scrypt`)
- **password_salt**: Salt untuk enkripsi
- **must_change_pw**: Status wajib ganti password (1 = ya, 0 = tidak)

### 2. Tabel `buku`
Menyimpan data koleksi buku.
- **id**: Primary Key
- **kode_buku**: Kode unik (contoh: BK-0001)
- **judul**, **penulis**, **penerbit**, **tahun_terbit**, **isbn**, **kategori**
- **stok_total**: Total buku fisik
- **stok_tersedia**: Stok yang ada di rak
- **lokasi_rak**: Keterangan tempat penyimpanan

### 3. Tabel `anggota`
Menyimpan data siswa, guru, dan staf.
- **id**: Primary Key
- **nis**: Nomor Induk Siswa (unik)
- **nama**, **kelas**, **jenis_kelamin**, **no_hp**, **alamat**
- **jenis**: 'siswa', 'guru', atau 'staf'
- **status**: 'aktif' atau 'nonaktif'

### 4. Tabel `peminjaman` & `peminjaman_detail`
Tabel transaksi (relasi 1 ke banyak).
- **peminjaman**: Menyimpan data utama (kode_pinjam, anggota_id, tanggal_pinjam, tanggal_jatuh, status, denda).
- **peminjaman_detail**: Menyimpan daftar buku yang dipinjam dalam 1 transaksi (peminjaman_id, buku_id, jumlah, status).

### 5. Tabel `kunjungan` (Buku Tamu)
Menyimpan catatan siswa yang masuk ke perpustakaan.
- **id**: Primary Key
- **anggota_id**: Relasi ke tabel anggota
- **tanggal**: Tanggal kunjungan
- **jam_masuk**: Waktu scan
- **tujuan**: 'baca' (baca di tempat) atau 'pinjam' (meminjam buku)

### 6. Tabel `pengaturan`
Menyimpan konfigurasi aplikasi (Key-Value).
- **key**: Nama pengaturan (contoh: `denda_per_hari`)
- **value**: Nilai pengaturan (contoh: `500`)

---
*Kembali ke [Home](Home)*