JADWAL GBI MILLENIUM FAMILY - ANDROID WEBVIEW

Isi project:
- Aplikasi Android sederhana yang membuka Web App Google Apps Script yang diberikan.
- JavaScript dan DOM Storage diaktifkan agar fitur jadwal/login dapat berjalan.

Cara membuat APK di Mac:
1. Install Android Studio dari https://developer.android.com/studio
2. Ekstrak file ZIP ini.
3. Buka Android Studio > Open, pilih folder JadwalGBIAndroid.
4. Tunggu Gradle Sync selesai. Jika diminta, install Android SDK 35.
5. Untuk membuat APK uji coba: Build > Build Bundle(s) / APK(s) > Build APK(s).
6. Klik "locate" pada notifikasi Build APK(s) untuk menemukan file app-debug.apk.
7. Pindahkan APK ke HP Android dan izinkan instalasi dari sumber tersebut jika diminta.

Untuk APK rilis:
- Android Studio > Build > Generate Signed Bundle / APK > APK.
- Buat keystore pribadi dan simpan aman. Jangan membagikan file keystore atau password.

Catatan:
- Aplikasi ini membutuhkan koneksi internet.
- Jadwal dan data tetap berasal dari Google Apps Script/Spreadsheet yang sudah digunakan.
- Pastikan Web App Apps Script sudah di-deploy dengan akses yang sesuai.
- Google dapat menampilkan halaman login/izin akun di dalam WebView. Jika login Google diblokir pada perangkat tertentu, gunakan Chrome untuk membuka web app atau ubah pendekatan menjadi Trusted Web Activity/PWA.

CARA BUILD ONLINE TANPA ANDROID STUDIO (GITHUB ACTIONS)
1. Buat akun atau masuk ke https://github.com
2. Buat repository baru, misalnya "jadwal-gbi-android".
3. Upload semua isi folder project ini ke repository (termasuk folder .github).
4. Buka tab Actions pada repository.
5. Pilih workflow "Build Jadwal GBI Android APK".
6. Tekan "Run workflow" lalu tunggu sampai selesai.
7. Buka hasil run yang berhasil, lalu unduh artifact bernama
   "Jadwal-GBI-Millenium-Family-APK".
8. Ekstrak ZIP artifact; di dalamnya ada app-debug.apk.

Catatan: APK debug cocok untuk uji coba dan pemasangan pribadi. Untuk distribusi
resmi jangka panjang/Play Store, perlu APK release yang ditandatangani.
