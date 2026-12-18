---
layout: post
title: "Flutter #97: Flutter Flavors — Multi-Environment Setup (Development, Staging, Production)"
date: 2026-12-19 07:00:00 +0700
categories: [flutter]
tags: [flutter, dart, tutorial, indonesia]
---

Saat mengembangkan aplikasi Flutter secara profesional, kita hampir pasti butuh **multiple environments**: *development* untuk coding sehari-hari, *staging* untuk QA/testing sebelum release, dan *production* untuk pengguna akhir. Flutter Flavors adalah mekanisme bawaan Flutter untuk memisahkan konfigurasi, asset, bundle ID, nama aplikasi, hingga API endpoint per environment — tanpa duplikasi kode.

Artikel ini membahas cara setup **Flutter Flavors** lengkap: Android (Gradle), iOS (Xcode), `flutter run --flavor`, hingga tips *best practice* agar pipeline CI/CD lancar.

---

## Apa Itu Flutter Flavors?

**Flavor** (dahulu disebut *build variant* di Android / *scheme* di iOS) memungkinkan kita membangun **versi berbeda dari aplikasi yang sama** dari satu codebase. Setiap flavor punya:

| Aspek | Bisa Berbeda per Flavor |
|-------|-------------------------|
| **Application ID / Bundle ID** | `com.ahsai.app.dev`, `com.ahsai.app.staging`, `com.ahsai.app` |
| **Nama Aplikasi (Label)** | "MyApp Dev", "MyApp Staging", "MyApp" |
| **Ikon / Splash Screen** | Ikon beda warna biar gampang dibedakan di device |
| **API Base URL** | `dev.api.ahsai.com`, `staging.api.ahsai.com`, `api.ahsai.com` |
| **Firebase Config** | `google-services.json` / `GoogleService-Info.plist` berbeda |
| **Signing Config** | Debug keystore vs Release keystore |
| **Feature Flags** | Aktifkan fitur eksperimen hanya di dev/staging |

> 💡 **Analogi sederhana**: Flavor = "rasa" aplikasi. Codebase sama (kue), tapi topping & isian beda (dev/staging/prod).

---

## 1. Setup Android (Gradle)

Buka `android/app/build.gradle.kts` (atau `.gradle` jika belum migrasi ke KTS).

```kotlin
// android/app/build.gradle.kts
android {
    // ... existing config ...

    flavorDimensions += "environment"
    productFlavors {
        create("dev") {
            dimension = "environment"
            applicationId = "com.ahsai.app.dev"
            resValue("string", "app_name", "MyApp Dev")
            // custom build config field untuk dipakai di Dart via MethodChannel / dart-define
            buildConfigField("String", "API_BASE_URL", "\"https://dev.api.ahsai.com\"")
            buildConfigField("Boolean", "IS_DEBUG", "true")
        }
        create("staging") {
            dimension = "environment"
            applicationId = "com.ahsai.app.staging"
            resValue("string", "app_name", "MyApp Staging")
            buildConfigField("String", "API_BASE_URL", "\"https://staging.api.ahsai.com\"")
            buildConfigField("Boolean", "IS_DEBUG", "true")
        }
        create("prod") {
            dimension = "environment"
            applicationId = "com.ahsai.app"
            resValue("string", "app_name", "MyApp")
            buildConfigField("String", "API_BASE_URL", "\"https://api.ahsai.com\"")
            buildConfigField("Boolean", "IS_DEBUG", "false")
        }
    }

    // Signing configs (contoh: debug vs release)
    signingConfigs {
        create("release") {
            // load dari keystore.properties / env var
            storeFile = file(System.getenv("KEYSTORE_PATH") ?: "")
            storePassword = System.getenv("KEYSTORE_PASSWORD")
            keyAlias = System.getenv("KEY_ALIAS")
            keyPassword = System.getenv("KEY_PASSWORD")
        }
    }

    buildTypes {
        release {
            signingConfig = signingConfigs.getByName("release")
            isMinifyEnabled = true
            isShrinkResources = true
            proguardFiles(getDefaultProguardFile("proguard-android-optimize.txt"), "proguard-rules.pro")
        }
        debug {
            isDebuggable = true
        }
    }
}
```

**Poin penting:**
- `flavorDimensions` wajib ada (bisa satu dimensi "environment", atau multi-dimensi seperti "environment", "distribution").
- `applicationId` **harus unik** per flavor agar bisa co-exist di satu device.
- `resValue("string", "app_name", ...)` mengubah label launcher tanpa perlu multiple `strings.xml`.
- `buildConfigField` menghasilkan `BuildConfig.API_BASE_URL` di Java/Kotlin — bisa diakses via platform channel, tapi lebih praktis gunakan `--dart-define` (lihat bagian 4).

### Resource & Asset per Flavor

Buat folder resource per flavor di `android/app/src/<flavor>/`:

```
android/app/src/
├── main/                    # shared resources
│   ├── res/
│   │   ├── mipmap-*ic_launcher.png
│   │   └── values/strings.xml
├── dev/
│   ├── res/
│   │   ├── mipmap-*ic_launcher_dev.png   # ikon berwarna merah
│   │   └── values/strings.xml            # override app_name kalau perlu
├── staging/
│   └── res/mipmap-*ic_launcher_staging.png # ikon berwarna kuning
└── prod/
    └── res/mipmap-*ic_launcher.png         # ikon final
```

Gradle otomatis *merge* resource: flavor-specific **override** main.

---

## 2. Setup iOS (Xcode)

Di iOS, konsep mirip tapi pakai **Xcode Schemes** + **Build Configurations** + **User-Defined Settings**.

### Langkah-langkah:

1. **Buka `ios/Runner.xcworkspace` di Xcode**.
2. **Project Runner → Configurations**: Duplikasi `Debug` → `Debug-dev`, `Debug-staging`, `Debug-prod`; duplikasi `Release` → `Release-dev`, `Release-staging`, `Release-prod`.
3. **Target Runner → Build Settings → User-Defined**: Tambah setting `API_BASE_URL` per configuration:
   - `Debug-dev` / `Release-dev` → `https://dev.api.ahsai.com`
   - `Debug-staging` / `Release-staging` → `https://staging.api.ahsai.com`
   - `Debug-prod` / `Release-prod` → `https://api.ahsai.com`
4. **Product Bundle Identifier** per config: `$(PRODUCT_BUNDLE_IDENTIFIER).dev`, `.staging`, atau kosong untuk prod.
5. **Display Name** per config: `MyApp Dev`, `MyApp Staging`, `MyApp`.
6. **Asset Catalog**: Buat `AppIcon-dev.appiconset`, `AppIcon-staging.appiconset`, `AppIcon.appiconset` di `Assets.xcassets` → assign per config di **Build Settings → Asset Catalog App Icon Set Name**.
7. **Schemes**: Buat scheme baru `Runner-dev`, `Runner-staging`, `Runner-prod` → **Manage Schemes** → set `Build Configuration` tiap action (Run, Test, Archive) ke config yang sesuai.

> 💡 **Tip**: Gunakan script `ios/flavors.sh` atau `xcodegen` / `melos` untuk generate project secara otomatis agar tidak manual tiap clone repo.

---

## 3. Entry Point Dart per Flavor (Best Practice)

Buat file entry point terpisah agar `main()` bisa baca env tanpa platform channel.

```
lib/
├── main.dart                 # shared bootstrap
├── main_dev.dart
├── main_staging.dart
└── main_prod.dart
```

**lib/main_dev.dart**
```dart
import 'package:myapp/main.dart' as app;
import 'package:myapp/core/config/env_config.dart';

void main() {
  // Set environment config SEBELUM runApp
  EnvConfig.setFlavor(Flavor.dev);
  app.main();
}
```

**lib/main_staging.dart** & **lib/main_prod.dart** mirip, ganti `Flavor.staging` / `Flavor.prod`.

**lib/core/config/env_config.dart**
```dart
enum Flavor { dev, staging, prod }

class EnvConfig {
  static Flavor? _flavor;
  static const Map<Flavor, String> _baseUrls = {
    Flavor.dev: 'https://dev.api.ahsai.com',
    Flavor.staging: 'https://staging.api.ahsai.com',
    Flavor.prod: 'https://api.ahsai.com',
  };

  static void setFlavor(Flavor flavor) => _flavor = flavor;

  static Flavor get flavor => _flavor ?? Flavor.dev;

  static String get apiBaseUrl => _baseUrls[flavor]!;

  static bool get isDebug => flavor != Flavor.prod;

  static String get appName => switch (flavor) {
    Flavor.dev => 'MyApp Dev',
    Flavor.staging => 'MyApp Staging',
    Flavor.prod => 'MyApp',
  };
}
```

Sekarang seluruh kode Dart akses `EnvConfig.apiBaseUrl`, `EnvConfig.isDebug`, dll — **tanpa platform channel**.

---

## 4. Jalankan & Build dengan Flavor

### Development (hot reload)
```bash
# Android
flutter run --flavor dev --target lib/main_dev.dart

# iOS (perlu scheme yang match)
flutter run --flavor dev --target lib/main_dev.dart
```

### Build Release
```bash
# Android APK / AAB per flavor
flutter build apk --flavor dev --target lib/main_dev.dart --release
flutter build appbundle --flavor prod --target lib/main_prod.dart --release

# iOS (via Xcode atau CLI)
flutter build ios --flavor prod --target lib/main_prod.dart --release
# lalu Archive di Xcode pakai scheme Runner-prod
```

### Dart Define (Alternatif Ringan)
Kalau tidak mau maintain entry point terpisah, gunakan `--dart-define`:

```bash
flutter run --dart-define=FLAVOR=dev --dart-define=API_BASE_URL=https://dev.api.ahsai.com
```

Ambil di Dart:
```dart
const flavor = String.fromEnvironment('FLAVOR', defaultValue: 'dev');
const apiBaseUrl = String.fromEnvironment('API_BASE_URL', defaultValue: 'https://api.ahsai.com');
```

> ⚠️ `--dart-define` **tidak** mengubah Application ID / Bundle ID / Ikon / Signing. Hanya untuk config runtime. Gunakan flavor native untuk hal-hal build-time.

---

## 5. CI/CD (GitHub Actions Contoh)

```yaml
# .github/workflows/build.yml
name: Build Flavors

on:
  push:
    branches: [main, develop]
  workflow_dispatch:

jobs:
  build-android:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: subosito/flutter-action@v2
        with: { flutter-version: '3.24' }
      - name: Get dependencies
        run: flutter pub get
      - name: Build Dev APK
        run: flutter build apk --flavor dev --target lib/main_dev.dart --release
      - name: Build Staging AAB
        run: flutter build appbundle --flavor staging --target lib/main_staging.dart --release
      - name: Build Prod AAB
        run: flutter build appbundle --flavor prod --target lib/main_prod.dart --release
      - uses: actions/upload-artifact@v4
        with:
          name: android-builds
          path: build/app/outputs/**/*.{apk,aab}

  build-ios:
    runs-on: macos-latest
    steps:
      - uses: actions/checkout@v4
      - uses: subosito/flutter-action@v2
        with: { flutter-version: '3.24' }
      - name: Get dependencies
        run: flutter pub get
      - name: Build Prod IPA
        run: |
          flutter build ios --flavor prod --target lib/main_prod.dart --release --no-codesign
          # codesign & export IPA via xcodebuild / fastlane
```

---

## 6. Firebase per Flavor (Opsional tapi Wajib Kalau Pakai Firebase)

Setiap flavor butuh project Firebase terpisah (atau minimal app terpisah di project yang sama) agar analytics, crashlytics, remote config, FCM tidak bercampur.

1. **Console Firebase** → Create project `myapp-dev`, `myapp-staging`, `myapp-prod`.
2. **Add Android App** per flavor dengan `applicationId` yang match (`com.ahsai.app.dev`, dst).
3. **Download `google-services.json`** → taruh di `android/app/src/dev/google-services.json`, `android/app/src/staging/google-services.json`, `android/app/src/prod/google-services.json`.
4. **iOS**: Download `GoogleService-Info.plist` → taruh di `ios/Runner/GoogleService-Info-dev.plist`, dst. Di Xcode **Build Phases → Copy Bundle Resources** pilih file yang match config.

> 💡 Plugin `flutterfire_cli` (`flutterfire configure`) support multi-project via `--project` tapi manual copy file per flavor lebih kontrol.

---

## 7. Checklist Best Practice

| ✅ | Item |
|----|------|
| 1 | `applicationId` / `PRODUCT_BUNDLE_IDENTIFIER` unik per flavor |
| 2 | Ikon & nama launcher beda (warna/badar) agar QA gampang identify |
| 3 | API base URL, feature flags, keys di `EnvConfig` (Dart) — **jangan hardcode** |
| 4 | Signing config release terpisah (keystore / provisioning profile) |
| 5 | Firebase config (`google-services.json`, `GoogleService-Info.plist`) per flavor |
| 6 | CI/CD build & upload artifact per flavor |
| 7 | Dokumentasikan cara `flutter run --flavor <x> --target lib/main_<x>.dart` di `README.md` |
| 8 | Test install semua flavor bersamaan di satu device (harus berhasil co-exist) |

---

## Kesimpulan

**Flutter Flavors** = fondasi *professional app delivery*. Dengan setup yang rapi:

- **Dev** bisa install versi development & staging bersamaan di HP tanpa conflict.
- **QA** test staging yang mirip production tapi pakai backend staging.
- **Release** build production dengan signing key & config yang benar.
- **CI/CD** otomatis produce artifact per environment.

Mulai dari project kecil pun, **setup flavor sejak awal** — nanti pas skalaisasi tim & pipeline, kamu *terima kasih* ke diri sendiri masa lalu.

---

**Coba sendiri!** Share ke sosial media dan tag @ahsai001