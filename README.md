# Pengaduan Sarana Sekolah

Aplikasi pengaduan sarana & prasarana sekolah berbasis **Flutter** (Android + Web) dengan backend **Firebase**.

**Author:** Ipan  
**Demo Web:** https://pengaduan.free.nf

---

## Tentang Aplikasi

Aplikasi ini memungkinkan siswa menyampaikan pengaduan terkait sarana sekolah secara online.  
Admin dan Owner dapat memproses pengaduan, mengubah status, memberi feedback, serta mencetak laporan.

Aplikasi digabung dalam **satu project / satu APK** dengan sistem **multi-role**.

---

## Role Pengguna

| Role | Hak Akses |
|------|-----------|
| **Siswa** | Daftar, login, kirim pengaduan + foto, lihat histori, terima notifikasi |
| **Admin** | Login, dashboard, filter data, ubah status, feedback, foto bukti, cetak PDF |
| **Owner** | Semua fitur admin + lihat rating aplikasi (akses penuh) |

---

## Fitur Utama

### Landing Page
- Header + logo + video background
- Grafik pengaduan per kategori
- Daftar pengaduan (read-only)
- Rating aplikasi (bintang)
- Drawer, help, footer

### Siswa
- Register (NIS, nama, kelas, password)
- Login
- Form pengaduan (kategori, lokasi, keterangan, foto)
- Histori pengaduan
- Notifikasi status (+ suara)

### Admin / Owner
- Dashboard + ringkasan status
- Pie chart & bar chart (bisa diklik untuk filter)
- Ubah status (Menunggu / Proses / Selesai)
- Feedback + upload foto bukti
- Cetak laporan PDF
- Badge notifikasi pengaduan baru

---

## Teknologi

- **Flutter / Dart** — UI Android & Web
- **Firebase Authentication** — login & register
- **Cloud Firestore** — database real-time
- **flutter_local_notifications** — notifikasi + suara
- **fl_chart** — grafik
- **pdf + printing** — cetak laporan
- **InfinityFree** — hosting web

---

## Struktur Folder (Source)
lib/
├── main.dart
├── screens/
│   ├── landing_screen.dart
│   ├── splash_screen.dart
│   ├── siswa/          # login, register, form, histori
│   ├── admin/          # login, dashboard, detail
│   └── owner/          # login, dashboard
├── services/
│   ├── auth_service.dart
│   ├── firestore_service.dart
│   ├── notification_service.dart
│   ├── realtime_notifier.dart
│   └── pdf_service.dart
├── widgets/
└── utils/
