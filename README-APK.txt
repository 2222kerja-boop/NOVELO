NOVELO v0.1 — Paket Siap Jadi APK
==================================

Di lingkungan ini, file .apk siap pasang tidak bisa dikompilasi langsung (karena butuh Android SDK & signing key), jadi paket ini sudah disiapkan agar kamu bisa membungkusnya menjadi APK dengan cepat.

Isi paket:
- www/index.html         : Aplikasi NOVELO v0.1 (sudah ditambah manifest & service worker)
- www/manifest.webmanifest : Metadata aplikasi PWA
- www/sw.js                : Cache offline dasar
- www/icon.svg             : Logo NOVELO
- capacitor.config.json    : Konfigurasi pembungkus Android (Capacitor)

Cara 1 — Paling Cepat (Tanpa PC / Android Studio):
1. Host folder `www/` (misalnya lewat GitHub Pages, Netlify, atau Vercel).
2. Buka PWABuilder, masukkan URL situsnya, lalu pilih paket Android / APK.

Cara 2 — Pakai Capacitor & Android Studio (Offline / Lokal):
1. Ekstrak ZIP ini.
2. Di terminal:
   npm init -y
   npm install @capacitor/core @capacitor/cli @capacitor/android
   npx cap add android
   npx cap copy android
3. Buka folder `android` di Android Studio -> Build -> Build Bundle(s) / APK(s) -> Build APK(s).
