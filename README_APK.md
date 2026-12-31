# Panduan Membangun NusaChat `.apk` (Capacitor + GitHub Actions)

Struktur proyek ini membungkus **`index.html` (NusaChat v2.6-CLD)** menjadi aplikasi Android asli (`.apk`) **tanpa mengubah tampilan, Firebase (`nusachat-ec3ed`), maupun Cloudinary (`wryzc7wl`)**.

## Struktur Folder
```
nusachat-apk/
├── package.json
├── capacitor.config.json
├── www/
│   └── index.html          # File nusachat.html v2.6-CLD yang sudah berjalan
└── .github/
    └── workflows/
        └── build-android.yml   # Otomatis merakit .apk di server GitHub
```

## Cara Membangun File `.apk` (Tanpa Perlu Laptop)

1. **Buat repositori baru di GitHub** (misalnya: `nusachat-apk`, boleh *Public* atau *Private*).
2. **Ekstrak** file `nusachat-capacitor-apk.zip`, lalu unggah semua isi foldernya ke repositori tersebut:
   - `package.json`
   - `capacitor.config.json`
   - folder `www/index.html`
   - folder `.github/workflows/build-android.yml`
   *(Tip: di GitHub HP, lebih mudah unggah lewat desktop site atau `Add file -> Create new file` untuk `.github/workflows/build-android.yml` karena folder berawalan titik kadang tersembunyi di file manager HP.)*
3. Buka tab **Actions** di repositori GitHub Anda.
4. Pilih workflow **Build NusaChat APK**, lalu ketuk **Run workflow** (atau otomatis berjalan setiap kali ada *Commit* baru).
5. Tunggu sekitar **3–5 menit** hingga muncul centang hijau ✅.
6. Ketuk hasil build tersebut → gulir ke bagian **Artifacts** → unduh **`NusaChat-APK`** (berisi `app-debug.apk`).
7. Ekstrak lalu pasang **`app-debug.apk`** di HP Android Anda (izinkan *Instal dari sumber tidak dikenal* bila diminta).

## Tahap Berikutnya (Agar Bisa Berdering Saat Aplikasi Tertutup Total)
Setelah `.apk` pertama berhasil terpasang dan berjalan di HP:
1. Unduh file **`google-services.json`** dari Firebase Console (`nusachat-ec3ed` → Project Settings → Add App Android dengan package name **`id.nusachat.app`**).
2. Letakkan `google-services.json` di root repositori GitHub (workflow otomatis menyalinnya ke `android/app/`).
3. Pasang 1 pemicu *push* gratis (misalnya **Cloudflare Workers** / **OneSignal**) yang menembakkan notifikasi **FCM High-Priority** setiap kali ada dokumen panggilan masuk di Firestore `calls/{nomor}`.
