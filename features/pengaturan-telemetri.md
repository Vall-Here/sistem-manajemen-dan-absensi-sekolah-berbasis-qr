---
layout: default
---

# Pengaturan, pengguna, dan telemetri

Halaman pengaturan sistem dibagi menjadi empat tab. Tata letaknya memakai tabel kartu pada layar kecil dan modal `<dialog>` bawaan browser.

## Empat tab pengaturan

1. **Profil sekolah.** Nama sekolah, alamat, telepon, nama dan NIP kepala sekolah untuk kop laporan, unggah logo dan favicon, serta PIN akses Kiosk TV.
2. **Aturan absensi.** Jam masuk, batas tepat waktu, toleransi keterlambatan, jam pulang, dan jam eksekusi auto-alpha.
3. **Pengguna dan keamanan.**
   - Profil akun sendiri: nama, email, telepon, dan ganti kata sandi dengan verifikasi kata sandi saat ini.
   - Manajemen akun: `super_admin`, `admin`, `staff` (operator scanner), dan `teacher` (wali kelas), dengan catatan `last_login_at` dan `last_login_ip`.
4. **Telemetri dan audit log.**
   - Status database, versi PHP dan Laravel, driver queue/cache/broadcast, jumlah `pending_jobs` dan `failed_jobs`, mode debug, serta kapasitas folder `storage/`.
   - Catatan perubahan data (`created`, `updated`, `deleted`) pada model inti lewat `spatie/laravel-activitylog`, dengan filter event, detail perubahan JSON, dan pembersihan log di atas 30 hari.

## Modul yang digabung

- **Kalender akademik.** Tahun ajaran dan hari libur dalam satu halaman bertab.
- **Pemeliharaan sistem.** Arsip kelas dan backup/restore database.
- **Laporan dan ekspor.** Laporan harian, rekap bulanan dan Dapodik, serta riwayat siswa.
- **Manajemen siswa.** Daftar siswa, impor Excel, tambah/edit lewat modal, dan mutasi kelas.

---

[Kembali ke halaman utama](/)
