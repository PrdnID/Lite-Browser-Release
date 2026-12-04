# Lite Browser

**Clean, Light, Free.**

Lite Browser adalah browser Android yang ringan dengan tampilan bersih bergaya *liquid glass*, pemblokir iklan berbasis DNS, dan tunnel WARP khusus browser.

## Unduh

Unduh APK terbaru di halaman [**Releases**](../../releases/latest).

## Dibuat dan diuji di

- **Android 17**
- **Google Pixel 7a**

Aplikasi ini dikembangkan dan diuji langsung di perangkat tersebut. Di perangkat lain tampilan dan kinerjanya bisa berbeda.

## Persyaratan minimum

| | |
|---|---|
| Versi Android | **Android 10** (API 29) atau lebih baru |
| Arsitektur CPU | **64-bit**: arm64-v8a (hampir semua HP modern) atau x86_64 |
| Android System WebView | Disarankan versi stabil terbaru (perbarui lewat Play Store) |
| Koneksi | Internet (untuk menjelajah, DNS adblock, dan WARP) |
| Pemasangan | Izin "Pasang dari sumber tidak dikenal" untuk browser atau pengelola file Anda |

**Tidak didukung:** HP 32-bit (armeabi-v7a) dan Android 9 ke bawah.

## Fitur

### Tampilan
- Halaman awal bergaya *liquid glass*: logo, kotak cari, dan shortcut situs (32 bawaan, bisa dipilih, diurutkan, ditambah, dan dihapus di **Pengaturan → Umum**)
- Beberapa tema yang berlaku ke seluruh aplikasi, termasuk tema terang, dipilih di **Pengaturan → Tema** dengan pratinjau langsung
- Pengaturan bergaya Setelan Android: kategori berwarna dan kolom **Telusuri Setelan**

### Smart bar
- Bilah mengambang berbentuk pil kaca di atas halaman web, berisi menu Home, Back, Tab, WARP, dan Pengaturan
- Pil pencarian dengan nama situs dan logo, atau lokasi dan suhu saat belum ada tautan
- Chip info pintar: cuaca, jam, baterai, status adblock, dan status WARP
- Saat halaman digulir ke bawah, smart bar menggulung menjadi lingkaran **smart bottom**. Lingkaran ini bisa dipindah-pindah posisinya, dan melebar lagi saat Anda menggulir ke atas atau mengetuknya

### Menjelajah
- Address bar: ketik alamat atau kata kunci (otomatis dicari)
- Hingga **20 tab**
- Tarik ke bawah untuk memuat ulang
- Unduh dan unggah file
- Bisa dijadikan browser default
- Hapus data penjelajahan
- Tidak membuka aplikasi lain secara paksa (YouTube, TikTok, Facebook, dan lainnya): tautan aplikasi diblokir dan spanduk "Buka di aplikasi" disembunyikan

### Video dan audio
- Tombol **PiP** (gambar dalam gambar) muncul saat halaman punya video sungguhan
- Putar di latar belakang
- Indikator suara pada titik halaman

### Pemblokir iklan (DNS)
- Memeriksa setiap domain lewat DNS-over-HTTPS; domain iklan dan pelacak dibatalkan
- Pilihan server: AdGuard, AdGuard Family, Mullvad Adblock, Control D, Quad9, atau **alamat kustom**
- Daftar blokir dan daftar izin kustom (mendukung format file hosts)
- Tombol **Tes server DNS** untuk memastikan server kustom benar-benar memblokir iklan
- Ikon 🛡 menampilkan jumlah iklan dan pelacak yang diblokir di halaman
- Urutan prioritas: daftar izin → daftar blokir → server DNS

### WARP tunnel
- WireGuard ke Cloudflare WARP, **tanpa akun**, khusus untuk browser ini (bukan seluruh HP)
- Nyalakan dari ikon dock atau menu ⋮; bendera negara keluar tampil di chip info
- Nama situs ikut diselesaikan di dalam tunnel
- Jika tunnel belum siap atau putus, halaman sengaja gagal dimuat (tidak keluar lewat jaringan asli), lalu tersambung ulang otomatis
- Pindah jaringan (Wi-Fi ↔ data seluler) terdeteksi otomatis
- Status dan tombol **Daftar ulang identitas** ada di **Pengaturan → WARP tunnel**

### Informasi perangkat
**Pengaturan → Perangkat** menampilkan merek HP, versi Android, versi WebView (dengan peringatan bila belum versi stabil terbaru), jenis jaringan, perkiraan kecepatan, ping langsung dan lewat WARP, serta pemakaian RAM, CPU, dan GPU oleh browser.

## Cara memasang

1. Unduh file `.apk` dari halaman [Releases](../../releases/latest).
2. Buka file yang sudah diunduh.
3. Jika diminta, izinkan pemasangan dari sumber ini.
4. Ketuk **Pasang**.

## Pembaruan

Buka **Pengaturan** di aplikasi lalu pilih **Cek pembaruan**. Aplikasi akan memeriksa rilis terbaru di repositori ini. Riwayat perubahan setiap versi ada di Pengaturan → Tentang.

## Privasi

- Adblock mengirim nama domain yang diminta halaman ke server DNS yang Anda pilih.
- Identitas WARP dibuat otomatis, disimpan terenkripsi di Android Keystore, dan dikecualikan dari backup Android.
- Kunci dan token tidak pernah dikirim ke halaman web atau dicatat di log.

## Lisensi

Lite Browser berlisensi **GNU GPL v3**. Aplikasi ini memuat kode dari proyek **Lintas** (GPL-3.0) dan **boringtun** milik Cloudflare (BSD-3-Clause).

## Pengembang

Dibuat oleh Nandayoga ([@PrdnID](https://github.com/PrdnID)).
