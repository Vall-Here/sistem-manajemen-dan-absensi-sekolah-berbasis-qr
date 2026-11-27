---
layout: default
---

# Smart Gate Kiosk (TV Gerbang & Sapaan Suara TTS)

**Smart Gate Kiosk** adalah layar informasi gerbang sekolah (`/kiosk`) yang dirancang khusus untuk Smart TV atau monitor di area masuk sekolah. Layar ini menampilkan sapaan siswa secara real-time setiap kali pemindaian QR berhasil dilakukan.

## Fitur Utama Smart Gate Kiosk

1. **Spotlight Siswa Terbaru**
   Menampilkan foto, nama lengkap, kelas, NIS, jam scan, dan badge status (`Hadir Tepat Waktu`, `Hadir Terlambat`, atau `Presensi Pulang`) secara besar dan kontras agar mudah terbaca dari jarak jauh.
2. **Sapaan Suara Otomatis (Chime & TTS Bahasa Indonesia)**
   Menggunakan Web Audio API untuk efek nada chime serta `Web Speech API` (`id-ID`) untuk membacakan nama dan status kehadiran siswa secara otomatis, dilengkapi tombol **Aktifkan / Mute Suara** di sudut layar.
3. **Statistik Kehadiran & Live Feed Real-Time**
   Menampilkan ringkasan jumlah Hadir, Terlambat, Izin/Sakit, persentase kehadiran hari ini, jam digital, dan daftar 10 kedatangan terbaru.
4. **Akses Aman Berbasis PIN Kiosk**
   Untuk dibuka di TV gerbang tanpa perlu login akun admin/guru, `/kiosk` dilindungi **PIN Kiosk** yang dapat diatur di menu **Pengaturan > Profil Sekolah** (rate-limited untuk keamanan). Staf/admin yang sudah login dapat langsung beralih dari halaman `/scanner` lewat tombol **Mode Kiosk TV**.
5. **Koneksi Hybrid (Reverb + Polling Fallback)**
   Menerima event siaran langsung melalui Laravel Reverb (`attendance.today`) dan otomatis melakukan polling ringan (`/kiosk/poll`) setiap 5 detik sebagai cadangan agar tetap berjalan di server tanpa WebSocket daemon.

---

[Kembali ke Halaman Utama](../index.html)
