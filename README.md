# Kyzn Exam (WebView)

Membungkus haha-fixed.html (ada di app/src/main/assets/index.html) dalam aplikasi Android.

Yang diatur dari sisi aplikasi (tidak bisa dari HTML):
- Link http/https tetap di dalam aplikasi. Skema lain (intent:, snssdk..., tiktok:, market:) diblokir, jadi tidak ada yang bisa membuka aplikasi TikTok asli.
- Tombol ↗ di panel TikTok membuka tiktok.com di jendela dalam aplikasi dengan tampilan desktop (tombol "Tutup TikTok" / tombol Back untuk menutup).

Build: buka folder ini di Android Studio atau AndroidIDE (butuh JDK 17), lalu Build > Build APK. AGP 8.5.2, compileSdk 34.
Ganti isi halaman: timpa app/src/main/assets/index.html, lalu build ulang.
Catatan: proyek ini belum dikompilasi/diuji oleh pembuatnya. Situs desktop TikTok bisa meminta login/captcha, dan login lewat WebView kadang dibatasi TikTok.
