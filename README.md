# Pengaduan Sarana Sekolah

Aplikasi web untuk pengaduan sarana dan prasarana sekolah, dibangun menggunakan **Flutter Web** dengan backend **Firebase**.

## 🌐 Demo

Aplikasi dapat diakses secara langsung di:
**[pengaduan.free.nf](https://pengaduan.free.nf)**

## 📋 Tentang Aplikasi

Aplikasi ini memungkinkan pengguna (siswa/guru/staf) untuk melaporkan kerusakan atau masalah pada sarana dan prasarana sekolah secara online, sehingga pihak sekolah dapat menindaklanjuti pengaduan dengan lebih cepat dan terorganisir.

## 🛠️ Teknologi yang Digunakan

- **Flutter** — framework untuk membangun aplikasi web
- **Firebase** — autentikasi dan penyimpanan data (Firestore)
- **InfinityFree** — hosting untuk deployment web

## 📁 Struktur Project

Repository ini berisi hasil build web (folder `build/web` dari Flutter) yang siap di-deploy ke hosting statis:

```
├── assets/          # Aset gambar dan font aplikasi
├── canvaskit/        # Engine rendering Flutter untuk web
├── icons/             # Ikon aplikasi (PWA)
├── index.html         # Halaman utama aplikasi
├── main.dart.js        # Kode aplikasi hasil kompilasi
├── flutter.js
├── flutter_bootstrap.js
├── flutter_service_worker.js
├── manifest.json       # Konfigurasi PWA
└── version.json
```

## 🚀 Cara Menjalankan Secara Lokal

1. Clone repository ini
2. Jalankan server statis sederhana di dalam folder ini, misalnya:
   ```bash
   python -m http.server 8000
   ```
3. Buka `http://localhost:8000` di browser

## 📦 Build dari Source Code

Jika ingin membangun ulang aplikasi dari source code Flutter:

```bash
flutter pub get
flutter build web --release
```

Hasil build akan tersedia di folder `build/web`.

## 👤 Author

Dibuat oleh **Ipan**

---
*Project ini dibuat untuk keperluan tugas sekolah.*
