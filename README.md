# Lite Browser

Browser Android ringan dengan **adblock DNS** dan **WARP tunnel khusus browser**. *Clean, Fast, Freedom.*

**[Unduh APK terbaru di halaman Releases](../../releases/latest)**

## Fitur unggulan
- **Adblock via DNS-over-HTTPS**: pilih AdGuard, AdGuard Family, Mullvad Adblock, Control D, Quad9, atau alamat kustom. Ada daftar blokir dan daftar izin sendiri, serta tombol "Tes server DNS".
- **WARP tunnel khusus browser**: WireGuard ke Cloudflare WARP tanpa akun, bukan VPN sistem. Bendera negara keluar tampil saat tersambung, dan tunnel menyambung ulang saat pindah Wi-Fi ke data seluler. Bila tunnel putus, halaman gagal dimuat (tidak bocor lewat jaringan asli).
- **Smart bar** mengambang dengan chip info pintar (cuaca, jam, baterai, adblock, WARP).
- **PiP dan putar di latar belakang**: musik dan video tetap jalan saat keluar aplikasi.
- **Tab** sampai 20, tarik ke bawah untuk muat ulang, dan hitungan iklan/pelacak yang diblokir per halaman.
- **Halaman awal liquid glass** dengan 5 tema dan 32 shortcut situs yang bisa diatur, plus pengaturan bergaya Setelan Android.
- Halaman **Perangkat**: versi WebView, jaringan, ping langsung dan lewat WARP, serta pemakaian RAM dan CPU.

## Spesifikasi minimal
- Android 10 (API 29) atau lebih baru
- HP 64-bit (arm64-v8a atau x86_64); HP 32-bit tidak didukung
- Android System WebView / Chrome versi terbaru
- RAM 3 GB atau lebih (disarankan)
- Koneksi internet

## Cara pasang
1. Unduh `app-release.apk` dari halaman [Releases](../../releases/latest).
2. Buka berkasnya dan izinkan "pasang dari sumber tak dikenal" bila diminta.

## Cara kerja singkat
**Adblock:** setiap domain yang diminta halaman dicek ke server DNS-over-HTTPS pilihan Anda. Jika server menjawab `0.0.0.0` atau NXDOMAIN, permintaan dibatalkan. Hasilnya disimpan di cache. Urutan prioritas: daftar izin, daftar blokir, server DNS.

**WARP:** aplikasi menjalankan WireGuard ke Cloudflare WARP (identitas dibuat otomatis, disimpan terenkripsi di Android Keystore, dan dikecualikan dari backup), lalu membuka server SOCKS5 lokal di `127.0.0.1` yang dipakai WebView. Kunci dan token tidak pernah dikirim ke halaman web atau dicatat di log.

## Lisensi
Copyright (C) 2026 PrdnID (Nandayoga). Semua hak dilindungi; lihat [`LICENSE`](LICENSE).

Pustaka pihak ketiga tetap tunduk pada lisensinya masing-masing; daftar lengkap ada di [`NOTICE`](NOTICE). Aplikasi ini tidak berafiliasi dengan Cloudflare. WireGuard adalah merek dagang terdaftar Jason A. Donenfeld.

## Kontak
Instagram/Sosmed: @Nandayogaprdn
