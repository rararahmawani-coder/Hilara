# HILARA (PWA)

Isi folder ini:
- index.html : seluruh aplikasi
- manifest.webmanifest : data aplikasi (nama, ikon, warna)
- sw.js : service worker (agar bisa dibuka tanpa internet)
- icons/ : ikon 192, 512, dan maskable

## Cara upload ke GitHub dan dapatkan link
1. Buka github.com, login, tekan tombol + (kanan atas) > New repository.
2. Nama repository: hilara (Public). Tekan Create repository.
3. Tekan "uploading an existing file", seret SEMUA isi folder ini (index.html, manifest.webmanifest, sw.js, README.md, dan folder icons). Pastikan folder icons ikut terunggah. Tekan Commit changes.
4. Buka Settings > Pages. Pada Source pilih "Deploy from a branch", branch main, folder / (root). Tekan Save.
5. Tunggu 1-2 menit. Link aplikasi: https://USERNAME-GITHUB-ANDA.github.io/hilara/
6. Buka link itu di Chrome HP untuk mengecek. Lalu salin link tersebut.

## PWABuilder
1. Buka pwabuilder.com, tempel link dari langkah 5, tekan Start.
2. Jika semua cek hijau, pilih Package for stores > Android.
3. Isi Package ID (contoh: io.github.usernameanda.hilara), nama, dan versi, lalu Download. Berkas yang diunduh berisi APK/AAB beserta petunjuk penandatanganan.

Catatan: pemasangan APK dari luar Play Store perlu mengizinkan "instal dari sumber tidak dikenal" di HP.
