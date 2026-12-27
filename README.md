# BASS STEREO PRO

Proyek Android Studio awal untuk Android 11+.

## Cara membuat APK
1. Ekstrak ZIP.
2. Buka folder `BassStereoPro` di Android Studio.
3. Tunggu Gradle Sync selesai.
4. Pilih Build > Build Bundle(s) / APK(s) > Build APK(s).
5. APK debug akan muncul di `app/build/outputs/apk/debug/app-debug.apk`.

## Catatan penting
Aplikasi menggunakan Android Audio Effects dengan audio session 0 untuk meminta efek pada output mix global. Banyak perangkat/ROM membatasi atau mengabaikan efek global dari aplikasi pihak ketiga. Jadi kontrol semua suara HP (YouTube, TikTok, Spotify, dll.) tidak bisa dijamin. Perilaku juga tergantung vendor, versi Android, dan kebijakan audio handset.

Ini adalah source project awal, bukan APK yang sudah dikompilasi atau diuji di handset fisik.
