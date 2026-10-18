# 🤝 Panduan Kontribusi

Terima kasih atas minat kamu untuk berkontribusi pada proyek Perpustakaan SMPN 1 Taman Sidoarjo! Panduan ini akan membantumu memahami alur kerja, standar penulisan kode, dan cara mengirimkan perubahan.

---

## 1. Persiapan Awal
1. Lakukan **Fork** pada repositori ini (tombol Fork di kanan atas GitHub).
2. Clone hasil fork ke komputermu:
   
       git clone https://github.com/USERNAME/web-perpus.git
       cd web-perpus
   
3. Tambahkan repositori asli sebagai *upstream*:
   
       git remote add upstream https://github.com/syurell-dev/web-perpus.git
   
4. Install dependensi:
   
       npm install

---

## 2. Alur Kerja Git (Branching)

Jangan pernah melakukan *push* langsung ke branch `main`. Selalu buat branch baru untuk setiap fitur atau perbaikan.

- Untuk fitur baru: `git checkout -b feat/nama-fitur`
- Untuk perbaikan bug: `git checkout -b fix/nama-bug`
- Untuk dokumentasi: `git checkout -b docs/nama-halaman`

---

## 3. Standar Penulisan Kode (Coding Style)

Aplikasi ini dibuat dengan prinsip **ringan dan minimalis**. Tolong patuhi aturan berikut:

1. **Frontend (HTML/CSS/JS)**: 
   - Gunakan Vanilla JavaScript. **Hindari penggunaan framework berat** (seperti React/Vue) atau library tambahan jika masih bisa diselesaikan dengan JS bawaan.
   - Gunakan Tailwind CSS untuk styling. Hindari membuat file CSS baru kecuali sangat terpaksa.
   - Pastikan semua fungsi interaktif (tombol) menggunakan `data-action` dan event delegation (jangan gunakan atribut `onclick` inline demi alasan keamanan XSS).
2. **Backend (Node.js)**:
   - Gunakan format `async/await` untuk operasi database.
   - Semua rute `/api/*` harus mengembalikan format JSON yang konsisten (`{ status: 'ok', data: ... }` atau `{ status: 'error', message: ... }`).
   - Jangan pernah mengekspos pesan error asli database (`err.message`) ke klien. Gunakan pesan generik.
3. **Keamanan (Security)**:
   - Selalu sanitasi input (gunakan `escapeHtml` di frontend).
   - Pastikan fitur baru tidak merusak sistem *Authentication* (session) atau *CSRF protection*.

---

## 4. Standar Pesan Commit

Gunakan [Conventional Commits](https://www.conventionalcommits.org/). Awali pesan commit dengan kata kunci berikut:

- `feat:` untuk fitur baru (contoh: `feat: tambah filter tahun terbit`)
- `fix:` untuk perbaikan bug (contoh: `fix: perbaiki error saat print kosong`)
- `docs:` untuk dokumentasi (contoh: `docs: update panduan instalasi`)
- `style:` untuk formatting (spasi, titik koma, dll).
- `refactor:` untuk merapikan kode tanpa mengubah fungsinya.

---

## 5. Mengirim Pull Request (PR)

1. Pastikan kodemu sudah berjalan lancar di lokal (`npm run dev`).
2. Jalankan pengujian keamanan (`npm test`). Pastikan tidak ada yang gagal (fail).
3. Push branch-mu ke repositori fork-mu:
   
       git push origin feat/nama-fitur
   
4. Buka GitHub, dan klik tombol **"Compare & pull request"**.
5. Berikan judul PR yang jelas dan jelaskan apa saja yang diubah di kolom deskripsi.
6. Tunggu hingga *maintainer* (Surya) me-review kodemu.

---
*Kembali ke [Home](Home)*