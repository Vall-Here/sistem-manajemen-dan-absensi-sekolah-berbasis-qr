---
layout: default
---

# EduCONNECT System

## 📷 Absensi Berbasis QR Code & Scanner Otomatis

Selamat tinggal absensi manual pemanggil nama satu per satu! Dengan teknologi QR Code EduConnect, proses presensi menjadi jauh lebih kilat dan terukur keakuratannya.

![QR Scanner Action](../assets/images/qr-scanner.png)
_(Gambar: Tampilan antarmuka Scanner QR di gerbang sekolah ketika siswa memindai kartu)_

## Bagaimana Cara Kerjanya?

Sistem EduConnect bekerja dalam 3 langkah sederhana yang revolusioner:

1. **Setiap Siswa Memiliki Kode Unik**  
   Ketika Admin mendaftarkan siswa ke dalam sistem, secara otomatis EduConnect akan membuatkan sebuah tiket/kartu yang memuat **QR Code** unik untuk masing-masing siswa. QR Code ini bisa dicetak di balik ID Card (kartu OSIS) siswa.
2. **Datang, Tunjukkan, Selesai**  
   Di pagi hari, siswa hanya perlu memposisikan ID Card mereka ke hadapan perangkat (Kamera Webcam / Scanner yang terhubung ke sistem). Dalam pecahan detik, sistem akan membaca dan memverifikasi wajah siswa atau kodenya.
3. **Konfirmasi Real-Time & Audio**  
   Sistem akan merespon pemindaian dengan antarmuka yang sangat jelas di layar monitor—menampilkan foto siswa dan tanda ceklis hijau. Tidak hanya itu, notifikasi suara akan memvalidasi bahwa "Siswa A berhasil Check-In", memastikan proses absensi dilakukan secara sah tanpa rekayasa.

## Mengapa Ini Luar Biasa Bagi Sekolah Anda?

- **Anti Antre Panjang & Antrean Offline:** Kapasitas pindai yang instan dilengkapi dukungan antrean offline (*offline sync* dengan timestamp `scanned_at`) ketika koneksi internet gerbang sempat terputus.
- **Terhubung ke Smart Gate Kiosk & Dashboard:** Menggunakan *WebSockets* Laravel Reverb, setiap scan langsung memperbarui Dashboard Admin dan layar [Smart Gate Kiosk](smart-gate-kiosk.html) secara real-time, lengkap dengan tombol **Mode Kiosk TV** di header scanner.

---

[⬅️ Kembali ke Halaman Utama](../index.html)
