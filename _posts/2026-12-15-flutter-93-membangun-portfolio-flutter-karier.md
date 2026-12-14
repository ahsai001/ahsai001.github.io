---
layout: post
title: "Flutter #93: Membangun Portfolio Flutter yang Menarik untuk Karier"
date: 2026-12-15 07:00:00 +0700
categories: [flutter]
tags: [flutter, dart, tutorial, indonesia, portfolio, career]
---

Setelah 92 artikel belajar Flutter dari fundamental hingga full-stack, sekarang saatnya membahas hal yang tidak kalah penting: **membangun portfolio yang menarik perhatian recruiter dan client**. Portfolio adalah "wajah" kamu sebagai developer — buktikan skill kamu dengan nyata, bukan hanya sertifikat atau CV.

## Kenapa Portfolio Penting?

Di industri tech, *show, don't tell* adalah hukum utama. Recruiter ingin melihat:
- **Kode nyata** — bukan hanya daftar teknologi yang "dikuasai"
- **Proyek utuh** — dari konsep, UI, hingga deployment
- **Problem solving** — bagaimana kamu handle edge case, performance, error handling
- **Konsistensi** — commit history, dokumentasi, testing

Portfolio yang baik = pintu masuk interview. Portfolio yang buruk = CV dibuang sebelum dibaca.

---

## Prinsip Portfolio Flutter yang Menang

### 1. Quality over Quantity
Lebih baik **3 proyek polished** daripada 10 proyek setengah jadi. Setiap proyek di portfolio harus:
- ✅ Bisa di-build dan di-run tanpa error
- ✅ Punya README yang jelas (cara install, run, fitur)
- ✅ UI/UX yang rapi (bukan default MaterialApp)
- ✅ Punya minimal unit/widget test
- ✅ Sudah di-deploy (Web/Play Store/TestFlight)

### 2. Variasikan Tipe Proyek
Tunjukkan *range* skill kamu:
| Tipe Proyek | Skill yang Ditunjukkan |
|-------------|------------------------|
| E-Commerce | State management, payment, API, auth |
| Chat App | Real-time, WebSocket, Firebase, notification |
| Finance Tracker | Local DB, charts, export, offline-first |
| Social Media | Complex UI, infinite scroll, image upload |
| Utility App | Platform channel, background task, native integration |

### 3. Dokumentasikan Proses, Bukan Hasil Akhir Saja
Tambahkan di README atau blog post terpisah:
- Arsitektur yang dipakai (Clean Architecture, MVVM, BLoC, GetX)
- Keputusan teknis & *trade-off* (misal:为什么用 Drift 而不是 SQLite?)
- Tantangan & solusi (performance, memory leak, race condition)
- Screenshot/video demo (GIF di README sangat membantu)

---

## Struktur Repository yang Profesional

```
my-flutter-portfolio/
├── lib/
│   ├── core/           # Theme, constants, utils, error handling
│   ├── data/           # Repository, datasource, model
│   ├── domain/         # Entity, usecase, repository interface
│   ├── presentation/   # Screen, widget, bloc/cubit/provider
│   └── main.dart
├── test/
│   ├── unit/
│   ├── widget/
│   └── integration/
├── integration_test/
├── .github/workflows/  # CI/CD (build, test, deploy)
├── README.md
├── pubspec.yaml
└── analysis_options.yaml
```

**Tips:** Gunakan `very_good_analysis` atau `flutter_lints` untuk konsistensi kode.

---

## Contoh Proyek Portfolio Siap Pakai

### 1. Flutter Weather App (Clean Architecture + BLoC)
Fitur: Cuaca real-time, geolocation, caching offline, unit test 80%+.

```dart
// lib/presentation/bloc/weather_bloc.dart
class WeatherBloc extends Bloc<WeatherEvent, WeatherState> {
  final GetWeatherUseCase getWeatherUseCase;
  
  WeatherBloc({required this.getWeatherUseCase}) : super(WeatherInitial()) {
    on<FetchWeather>(_onFetchWeather);
    on<RefreshWeather>(_onRefreshWeather);
  }
  
  Future<void> _onFetchWeather(FetchWeather event, Emitter<WeatherState> emit) async {
    emit(WeatherLoading());
    final result = await getWeatherUseCase(event.city);
    result.fold(
      (failure) => emit(WeatherError(failure.message)),
      (weather) => emit(WeatherLoaded(weather)),
    );
  }
}
```

### 2. Habit Tracker (Drift + Riverpod + Local Notification)
Fitur: CRUD habit, streak counter, reminder harian, export CSV, dark mode.

```dart
// lib/data/local/habit_dao.dart
@UseDao(tables: [Habits, HabitCompletions])
class HabitDao extends DatabaseAccessor<AppDatabase> with _$HabitDaoMixin {
  HabitDao(AppDatabase db) : super(db);
  
  Future<List<HabitWithStreak>> getAllHabitsWithStreak() async {
    // Query kompleks dengan window function untuk hitung streak
    final query = select(habits).join([
      leftOuterJoin(
        habitCompletions,
        habitCompletions.habitId.equalsExp(habits.id),
      ),
    ]);
    // ... implementasi streak logic
  }
}
```

### 3. Flutter Web Portfolio (Sendiri!)
Buat website portfolio **pakai Flutter Web** — ini meta tapi powerful. Recruiter bisa lihat skill Flutter + Web sekaligus.

```yaml
# pubspec.yaml - tambahin ini untuk web
flutter:
  uses-material-design: true
  assets:
    - assets/images/
    - assets/projects/
```

Deploy ke **Firebase Hosting**, **Vercel**, atau **GitHub Pages** gratis.

---

## Checklist Sebelum Publish Portfolio

- [ ] Semua proyek build success: `flutter build apk --release` / `flutter build web`
- [ ] `flutter analyze` → 0 error, 0 warning (atau minimal acceptable)
- [ ] `flutter test` → semua pass
- [ ] README tiap proyek: install, run, fitur, screenshot, arsitektur
- [ ] GitHub repo public, commit history rapi (conventional commits)
- [ ] Live demo link (Web/Play Store/TestFlight) di README
- [ ] Profile GitHub: bio, pinned repos, contribution graph aktif
- [ ] LinkedIn sync ke GitHub repos

---

## Bonus: Tips Interview dari Portfolio

Saat interview, recruiter **bakal tanya dari portfolio kamu**. Siapkan jawaban untuk:
1. *"Jelaskan arsitektur proyek ini kenapa pilih BLoC bukan Provider?"*
2. *"Bagaimana handle state saat offline lalu online lagi?"*
3. *"Apa tantangan paling sulit di proyek ini dan कैसे solve?"*
4. *"Kalau dikasih 2 minggu lagi, fitur apa yang mau kamu tambahin?"*

**Jujur saja** kalau ada bagian yang kurang sempurna — tunjukkan *growth mindset*: *"Waktu itu saya belum tahu pattern X, sekarang saya akan pakai Y karena..."*

---

## Kesimpulan

Portfolio bukan sekadar kumpulan kode — itu **narrative karier kamu**. Setiap proyek ceritakan: *masalah apa yang diselesaikan, teknologi apa yang dipakai, dan apa yang dipelajari*.

Mulai hari ini: **pilih 1 ide proyek, set target 2 minggu, finish sampai deploy**. Lalu ulangi. Setelah 3-4 proyek solid, kamu punya portfolio yang layak ditampilkan.

> **Tantangan hari ini:** Buka GitHub, buat repo baru `flutter-portfolio-starter`, commit pertama: `feat: init project structure with clean architecture`. Mulai dari sana.

---

**Coba sendiri! Share ke sosial media dan tag @ahsai001**