---
layout: default
---

# Absensi QR dan scanner gerbang

Siswa tidak perlu dipanggil satu per satu. Kartu QR ditempelkan ke kamera di gerbang, dan kehadiran tercatat pada detik itu juga.

## Cara kerjanya

1. **Kartu QR dibuat saat siswa didaftarkan.** Setiap siswa mendapat kode unik yang bisa dicetak di balik kartu pelajar atau kartu OSIS.
2. **Pindai di gerbang.** Siswa menempelkan kartu ke kamera yang terhubung ke sistem. Layar menampilkan foto, nama, kelas, dan jam masuk.
3. **Konfirmasi langsung.** Sistem memberi tanda berhasil dan suara singkat berisi nama siswa. Data langsung masuk ke dashboard.

## Yang perlu diketahui

- Pemindaian tetap berjalan saat koneksi gerbang terputus. Scan disimpan di antrean lokal bersama waktu `scanned_at`, lalu dikirim ke server ketika koneksi kembali.
- Setiap scan memperbarui dashboard admin dan layar Smart Gate Kiosk lewat WebSocket Laravel Reverb. Kalau server tidak memakai daemon WebSocket, kiosk tetap bisa memakai polling.
- Tombol Mode Kiosk TV di header scanner memindahkan tampilan ke layar gerbang tanpa perlu login ulang.

---

[Kembali ke halaman utama](/)
