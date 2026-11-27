---
layout: default
---

# Auto-alpha dan kalender libur

Mencatat siswa yang tidak masuk secara manual memakan waktu, terutama di sekolah besar. Sistem bisa menandainya sendiri di akhir hari.

## Cara kerja auto-alpha

Pada jam yang diatur di menu Aturan Absensi, sistem memeriksa absensi hari itu. Siswa yang tidak punya catatan scan, izin, atau sakit diberi status **Alpha** tanpa perlu diklik admin.

## Hari libur

Auto-alpha tidak berjalan pada hari yang tidak masuk sekolah:

- Sabtu dan Minggu dilewati secara bawaan.
- Admin bisa menambahkan tanggal libur nasional, cuti bersama, atau libur semester di menu Hari Libur.
- Selama rentang tanggal itu, cron auto-alpha berhenti, jadi tidak ada alpha massal saat sekolah libur.

## Mengatur waktunya

Jam eksekusi auto-alpha ada di Pengaturan > Aturan Absensi, bersama jam masuk, batas tepat waktu, toleransi keterlambatan, dan jam pulang.

---

[Kembali ke halaman utama](/)
