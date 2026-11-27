# Cek Plat Nomor (APK)

Aplikasi Android (WebView, offline) yang membungkus `app/src/main/assets/index.html`.

## Cara membuat APK lewat GitHub
1. Buat repository baru di GitHub (boleh Private).
2. Unggah SELURUH isi folder ini (termasuk folder `.github`) ke repository, branch `main`.
   Jika folder `.github` tidak ikut terunggah, buat manual: Add file > Create new file,
   nama `.github/workflows/build-apk.yml`, lalu salin isi file tersebut.
3. Buka tab **Actions** > workflow **Build APK** (jalan otomatis, atau klik *Run workflow*).
4. Setelah hijau (± 3-5 menit), buka run tersebut > **Artifacts** > unduh `Cek-Plat-Nomor-APK`
   (zip berisi `Cek-Plat-Nomor.apk`).
5. Kirim APK ke HP, aktifkan "Install dari sumber tidak dikenal", lalu install.

## Memperbarui data
Ganti `app/src/main/assets/index.html` dengan file hasil terbaru, commit, tunggu Actions selesai.
Opsional: beri tag `v1.1` agar APK otomatis dilampirkan di halaman Releases.
