<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/warungpay-logo-horizontal-on-dark.svg">
  <img src="assets/warungpay-logo-horizontal.svg" alt="WarungPay" width="320">
</picture>

WarungPay membacakan pembayaran yang masuk ke HP toko. Begitu notifikasi dari aplikasi pembayaran muncul, HP menyebut nominalnya, misalnya "GoPay, dua puluh lima ribu rupiah". Kasir tidak perlu membuka HP setiap kali ada yang bayar.

**[Unduh versi terbaru](https://github.com/anggaaaaaaaaaaar/warungpay-release/releases/latest)** untuk Android 8.0 ke atas, sekitar 2 MB.

> [!IMPORTANT]
> WarungPay masih tahap awal. Sebagian besar pengujiannya memakai notifikasi buatan di emulator. Di HP sungguhan pernah ada transfer GoPay yang tidak dikenali, dan perbaikannya belum terbukti. Selama masa coba, tetap cek setiap pembayaran di aplikasi pembayarannya.

## Tentang WarungPay

- Nominal terakhir tampil besar di layar. Riwayatnya disimpan 400 hari.
- Tetap membacakan saat layar mati. Tanpa internet juga bisa, asal suara Bahasa Indonesia offline sudah terpasang di HP.
- **HP toko** ditaruh di meja kasir dan selalu membacakan. **HP pribadi** hanya membacakan di jam yang dipilih, dan diam saat menelepon.
- Aplikasinya tidak punya izin internet. Riwayat tersimpan di HP itu saja, dan nama pembeli tidak pernah disimpan.
- Notifikasi yang tidak dikenali tidak dibacakan. Catatannya ada di tab Notifikasi.

Notifikasi bukan bukti uang masuk. Untuk memastikan, cek mutasi.

### Aplikasi pembayaran yang didukung

| Jenis | Aplikasi | Dari awal |
| --- | --- | --- |
| Toko | GoPay Merchant, GoBiz, Shopee Partner, Merchant BCA, BRI Merchant, Livin' Merchant, BSI Merchant, InterActive QRIS, GrabMerchant | Menyala |
| Dompet digital | DANA (termasuk DANA Bisnis), GoPay, OVO, ShopeePay, LinkAja | Mati |
| Bank | BCA, blu, Livin' by Mandiri, BRImo, BNI, BYOND by BSI, OCTO by CIMB Niaga, Bank Jago, SeaBank, neobank, Superbank | Mati |

Dompet digital dan bank harus dinyalakan sendiri, karena notifikasinya juga berisi pengeluaran pribadi. Yang dibacakan hanya uang masuk.

Semua aplikasi di tabel ini belum terbukti terbaca di HP sungguhan. Karena itu WarungPay bertanya dulu setiap kali menemukan susunan notifikasi baru.

## Cara pasang

Pasang di HP yang menerima notifikasi pembayarannya.

### 1. Unduh dan pasang

1. Di HP itu, buka [halaman versi terbaru](https://github.com/anggaaaaaaaaaaar/warungpay-release/releases/latest).
2. Di bagian **Assets**, ketuk file yang namanya berakhiran `.apk`.
3. Buka file yang sudah diunduh. Kalau Android meminta izin memasang aplikasi dari browser, izinkan, lalu kembali dan ketuk **Instal**.

### 2. Siapkan

Buka WarungPay dan ikuti urutan di layar:

1. Pilih **HP toko** atau **HP pribadi**.
2. Nyalakan aplikasi yang dipakai untuk menerima pembayaran.
3. Ketuk **Buka akses notifikasi**, lalu izinkan WarungPay. Kalau Android menolak, lihat [Akses notifikasi ditolak](#akses-notifikasi-ditolak).
4. Ketuk **Izinkan terus berjalan** supaya tetap bersuara saat layar mati. Kalau ada tombol **Izinkan WarungPay memberi tahu**, ketuk juga.
5. Ketuk **Coba suara**. Kalau suara Bahasa Indonesia belum ada, ketuk **Pasang suara**.
6. Ketuk **Mulai**.

### 3. Coba satu pembayaran

Minta seseorang mengirim nominal kecil. Pembayaran pertama belum dibacakan. WarungPay menampilkan nominalnya dan bertanya "Ini pembayaran masuk?". Cocokkan dengan aplikasi pembayarannya, lalu ketuk **Ya, benar**. Setelah itu, notifikasi dengan susunan yang sama langsung dibacakan.

### Memperbarui

WarungPay belum bisa memperbarui diri sendiri. Unduh APK terbaru dari halaman yang sama dan pasang di atas versi lama. Jangan hapus versi lamanya dulu, karena riwayat dan setelannya ikut terhapus.

## Kalau ada masalah

### Akses notifikasi ditolak

Android membatasi izin ini untuk aplikasi yang dipasang dari luar toko aplikasi.

1. Di WarungPay, ketuk **Buka Info aplikasi**.
2. Ketuk titik tiga di kanan atas, lalu pilih **Izinkan setelan terbatas**. Tulisannya bisa sedikit berbeda di tiap merek HP.
3. Kembali ke WarungPay dan coba izinkan lagi.

### Pembayaran masuk tapi tidak dibacakan

1. Di Beranda, pastikan **Bacakan pembayaran** menyala. Kalau ada peringatan di bawahnya, ikuti tombolnya.
2. Kalau ada pertanyaan "Ini pembayaran masuk?", jawab dulu.
3. Di Setelan, pastikan aplikasi pembayarannya menyala. Untuk HP pribadi, cek juga **Jam membacakan**.
4. Buka tab Notifikasi dan baca alasan yang tertulis di sana.

Kalau tertulis "Susunannya belum dikenali", [laporkan di sini](https://github.com/anggaaaaaaaaaaar/warungpay-release/issues/new). Pakai tombol **Bagikan untuk diperiksa**, yang sudah mengganti nama, nomor, dan nominal dengan tanda. Laporan di GitHub bisa dibaca siapa saja, jadi jangan kirim tangkapan layar yang memperlihatkan nama atau nomor rekening.

## Memeriksa keaslian APK

Langkah ini opsional. SHA-256 setiap APK ada di [`signatures/apk/`](signatures/apk). Sertifikat penanda tangannya selalu sama:

```
92:6B:4A:91:EC:20:C3:C9:D4:26:25:AA:C0:F1:B7:39:EA:90:DF:66:7E:E8:04:A2:CD:A6:F2:51:42:3C:B2:1D
```

Dengan Android SDK di komputer, cocokkan lewat `apksigner verify --print-certs nama-file.apk`. Di sana sidik jarinya tampil dengan huruf kecil tanpa titik dua.

## Repository files

The newest app is [0.2.1](https://github.com/anggaaaaaaaaaaar/warungpay-release/releases/tag/app-v0.2.1), described in [release-notes/app-0.2.1.md](release-notes/app-0.2.1.md).

APKs are attached to GitHub Releases. This repository keeps their metadata (`apk/`), checksums (`signatures/`) and release notes (`release-notes/`). Signing keys and credentials never go in here.
