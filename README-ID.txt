KINGDOM BASTION TD - PWA

ISI PAKET
- index.html: game Kingdom Bastion TD v2.0
- manifest.webmanifest: identitas dan ikon aplikasi
- sw.js: cache offline
- icons/: ikon aplikasi

CARA MENJADIKAN PWA DI HP ANDROID
1. Unggah seluruh isi folder ini ke hosting statis yang menyediakan HTTPS.
2. Buka alamat HTTPS game di Google Chrome Android.
3. Tekan menu titik tiga (⋮) > Install app / Instal aplikasi.
4. Jalankan sekali saat online agar file game tersimpan untuk penggunaan offline.

CATATAN
- Jangan hanya mengunggah index.html. Semua file dan folder harus ikut diunggah dengan struktur yang sama.
- PWA membutuhkan alamat HTTPS agar service worker aktif.
- Untuk membuat APK dari PWA, gunakan alamat HTTPS yang sudah aktif pada layanan pembuat paket PWA. Pilih keluaran Android untuk pengujian dan simpan signing key dengan aman jika membuat paket bertanda tangan.
