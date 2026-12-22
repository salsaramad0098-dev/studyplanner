# StudyPlanner (Navy Academic Workspace)

Aplikasi Flutter Android untuk **Proyek Akhir Pemrograman Mobile — BAB XIV Soal A: StudyPlanner** dengan tema warna **Midnight & Royal Navy** beraksen **Amber Gold** yang dirancang berbeda dari tampilan StudyPlanner standar melalui antarmuka *academic command-center*, *dashboard* progres melingkar, navigasi *BottomNavigationBar* + *Drawer*, serta mode terang & gelap bernuansa navy.

## Anggota Kelompok & Pembagian Tugas

| Nama Mahasiswa | NIM | Pembagian Tugas |
| --- | --- | --- |
| Anggota 1 | *(isi NIM)* | Arsitektur, Navigasi, Tema Navy, Dashboard & AuthGate |
| Anggota 2 | *(isi NIM)* | State Provider, SQLite Offline-First, & REST API JSONPlaceholder |
| Anggota 3 | *(isi NIM)* | Integrasi Firebase (Auth, Firestore, Rules, FCM), Testing, & Build Release |

## Daftar Fitur Utama

1. **Autentikasi & Sesi (`AuthGate`)**: Login/Register email & kata sandi dengan Firebase Authentication (sesi tetap aktif), disertai Mode Offline Demo untuk pengujian lokal.
2. **Beranda Akademik (Dashboard)**: Ringkasan persentase penyelesaian tugas, kartu *Tugas Mendekati Tenggat* (H-3 & terlambat), pratinjau catatan penting, dan tombol sinkronisasi cepat.
3. **Jadwal Kuliah (Offline-First)**: Pemilih hari horizontal (Senin–Sabtu), kartu jadwal dengan ruang & dosen, CRUD tersimpan di SQLite lokal.
4. **Daftar Tugas & Detail Tugas**: Filter status (*Semua, Belum Selesai, Mendekati Tenggat, Selesai*), centang selesai, dan *passing object model* `TaskItem` ke halaman `TaskDetailPage`.
5. **Catatan Kuliah & Detail Catatan**: Pencarian kata kunci, filter per mata kuliah (tersimpan otomatis di `shared_preferences`), penanda bintang *Penting*, dan *passing object model* `NoteItem` ke `NoteDetailPage`.
6. **Tugas dari Dosen (REST API)**: Konsumsi `GET /todos` dan `POST /todos` dari JSONPlaceholder dengan `FutureBuilder` (menangani *loading, error, kosong, timeout*) serta tombol impor ke SQLite lokal.
7. **Cloud Realtime (Firestore) & FCM**: Pembacaan realtime `StreamBuilder` per `uid`, *Security Rules* (`firestore.rules`), dan penanganan notifikasi FCM (*foreground, background, terminated*).
8. **Pengaturan & Preferensi**: Pemilihan tema (Terang/Gelap/Sistem), penyimpanan mata kuliah terakhir & status pengingat via `shared_preferences`, serta status sinkronisasi.

## Struktur Folder

```text
study_planner_navy/
├── lib/
│   ├── main.dart
│   ├── auth_gate.dart
│   ├── theme/          (NavyTheme light & dark)
│   ├── models/         (NoteItem, ScheduleItem, TaskItem, LecturerTask)
│   ├── state/          (AuthState, PreferencesState, StudyState)
│   ├── services/       (LecturerTaskApiService, FirestoreService, FcmService, StudyRepository)
│   ├── storage/        (SharedPrefsStorage, LocalDatabase SQLite)
│   ├── widgets/        (komponen UI reusable)
│   └── pages/          (11 halaman aplikasi)
├── test/
│   ├── helpers/        (fake storage, fake remote, fake HTTP client)
│   ├── unit/           (11 unit test)
│   └── widget/         (5 widget test)
├── integration_test/   (1 integration test)
├── tool/               (skrip generator ikon & splash)
├── firestore.rules
└── README.md
```

## Endpoint REST API

- **Base URL**: `https://jsonplaceholder.typicode.com`
- `GET /todos?_limit=15` — Mengambil simulasi daftar tugas dari dosen.
- `POST /todos` — Mengirim tugas baru dengan payload JSON `{ "userId": 1, "title": "...", "completed": false }`.

## Struktur Data

### SQLite Lokal (`study_planner_navy.db`)
- Tabel `notes`: `id`, `title`, `content`, `course`, `is_important`, `updated_at`, `is_synced`
- Tabel `schedules`: `id`, `course`, `day`, `time_slot`, `room`, `lecturer`, `is_synced`
- Tabel `tasks`: `id`, `title`, `course`, `description`, `deadline`, `is_completed`, `is_synced`

### Cloud Firestore
- `users/{uid}/notes/{noteId}`
- `users/{uid}/schedules/{scheduleId}`
- `users/{uid}/tasks/{taskId}`
- `users/{uid}/fcm_tokens/{token}`

## Cara Menjalankan Aplikasi

```bash
flutter pub get
flutter run
```

Untuk menghubungkan ke proyek Firebase Anda sendiri:
```bash
dart pub global activate flutterfire_cli
flutterfire configure
```
Lalu publikasikan `firestore.rules` pada Firebase Console dan uji di **Rules Playground**.

## Cara Menjalankan Pengujian & Analisis

```bash
flutter analyze
flutter test
flutter test integration_test/app_test.dart
```

## Build Release Android (APK & AAB)

1. Buat keystore latihan (`upload-keystore.jks`) di luar repository dan buat berkas `android/key.properties` (**jangan di-commit** — sudah tercantum di `.gitignore`):
   ```properties
   storePassword=***
   keyPassword=***
   keyAlias=upload
   storeFile=../upload-keystore.jks
   ```
2. Bangun APK & AAB release:
   ```bash
   flutter build apk --release
   flutter build appbundle --release
   ```
