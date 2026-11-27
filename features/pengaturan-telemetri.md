---
layout: default
---

# Pengaturan Terpadu, Manajemen Pengguna & Telemetri Sistem

EduConnect menggunakan tata letak admin yang **compact dan responsif** (mendukung *stacked card table* pada layar mobile dan modal `<dialog>` native), termasuk halaman **Pengaturan Sistem** terpadu dengan 4 tab utama.

## 4 Tab Pengaturan Sistem

1. **Profil Sekolah**
   Mengelola `school_name`, alamat sekolah, nomor telepon, nama dan NIP kepala sekolah (untuk kop laporan PDF dan surat resmi), upload logo, favicon, serta **PIN Akses Kiosk TV** (`/kiosk`).
2. **Aturan Absensi**
   Mengatur jam mulai masuk, batas waktu tepat waktu, toleransi keterlambatan (menit), jam mulai pulang, serta jam eksekusi otomatis status Alpha.
3. **Pengguna & Keamanan**
   - **Profil & Keamanan Akun Saya**: Setiap admin dapat memperbarui nama, email, telepon, dan mengganti kata sandi pribadi dengan verifikasi kata sandi saat ini.
   - **Manajemen Akun Sistem**: Mengelola akun `super_admin`, `admin`, `staff` (operator scanner), dan `teacher` (wali kelas), lengkap dengan pemantauan `last_login_at` dan `last_login_ip`.
4. **Telemetri & Audit Log**
   - **Telemetri Kesehatan Sistem**: Memantau status koneksi database, versi PHP & Laravel, driver Queue/Cache/Broadcast, jumlah antrean (`pending_jobs`) dan `failed_jobs`, mode debug, serta kapasitas penyimpanan `storage/` (arsip dan backup).
   - **Audit Log Aktivitas**: Mencatat perubahan data (`created`, `updated`, `deleted`) pada model inti melalui `spatie/laravel-activitylog`, lengkap dengan filter event, inspeksi detail perubahan JSON, dan pembersihan log lama (> 30 hari).

## Konsolidasi Modul Admin
- **Kalender Akademik**: Menyatukan *Tahun Ajaran* dan *Hari Libur* dalam satu halaman bertab.
- **Pemeliharaan Sistem**: Menyatukan *Arsip Kelas* dan *Backup & Restore Database* dalam satu halaman bertab.
- **Laporan & Ekspor**: Menyatukan *Laporan Harian*, *Rekap Bulanan & Dapodik*, dan *Riwayat Individu* dalam satu workspace bertab.
- **Manajemen Siswa**: Menyatukan *Daftar Siswa*, *Import Excel*, *Tambah/Edit Modal*, dan *Mutasi & Penempatan Kelas*.

---

[Kembali ke Halaman Utama](../index.html)
