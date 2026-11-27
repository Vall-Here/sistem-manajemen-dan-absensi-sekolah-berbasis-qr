---
layout: default
---

# Smart Gate Kiosk

Smart Gate Kiosk adalah layar `/kiosk` untuk TV atau monitor di area masuk sekolah. Setiap kali kartu dipindai, layar menampilkan siswa yang baru datang.

## Isi layar

- **Sorotan siswa terakhir.** Foto, nama, kelas, NIS, jam scan, dan status (hadir tepat waktu, terlambat, atau presensi pulang) ditampilkan besar agar terbaca dari jauh.
- **Suara.** Nada chime dan pembacaan nama memakai Web Speech API dengan bahasa `id-ID`. Ada tombol untuk mematikan suara.
- **Statistik hari ini.** Jumlah hadir, terlambat, izin/sakit, persentase kehadiran, jam digital, dan sepuluh kedatangan terakhir.
- **Akses PIN.** `/kiosk` dibuka dengan PIN yang diatur di Pengaturan > Profil Sekolah, jadi TV gerbang tidak perlu akun admin. Percobaan memasukkan PIN dibatasi.
- **Koneksi cadangan.** Layar menerima event `attendance.today` dari Reverb. Jika WebSocket tidak tersedia, layar memanggil `/kiosk/poll` setiap lima detik.

Staf yang sudah login bisa pindah dari `/scanner` ke mode kiosk lewat tombol di header.

---

[Kembali ke halaman utama](/)
