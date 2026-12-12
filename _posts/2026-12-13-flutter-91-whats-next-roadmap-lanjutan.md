---
layout: post
title: "Flutter #91: What's Next — Roadmap Lanjutan Setelah 90 Hari"
date: 2026-12-13 07:00:00 +0700
categories: [flutter]
tags: [flutter, dart, tutorial, indonesia, roadmap, career]
---

Selamat! Kamu baru saja menyelesaikan 90 hari tutorial Flutter — dari fundamental hingga full-stack production app. Itu perjalanan yang tidak sebentar. Tapi jujur saja: **90 hari itu baru titik awal**, bukan garis finish.

Flutter dan ekosistem Dart berkembang sangat cepat. Setiap tahun hadir fitur baru: WebAssembly (WasmGC), Flutter GPU, Impeller, Dart 3+ dengan records/patterns/sealed classes, dan tooling yang semakin matang. Jika berhenti belajar di hari ke-91, skill kamu akan *stale* dalam 6–12 bulan.

Artikel ini bukan tutorial kode (sudah 90 artikel sebelum ini). Ini **peta jalan (roadmap)** untuk kamu yang ingin terus naik level — سواء jadi *senior engineer*, *tech lead*, *founder startup*, atau *freelancer* berbayar tinggi.

---

## 1. Mendalami Dart Modern (Post-3.0)

Banyak dev Flutter "hanya" pakai Dart seadanya. Padahal Dart 3+ membawa fitur yang mengubah cara menulis kode:

| Fitur | Kegunaan Nyata |
|-------|----------------|
| **Records** | Return multiple values tanpa bikin class/DTO |
| **Patterns & Switch Expressions** | Destructuring JSON, parsing API response, exhaustiveness checking |
| **Sealed Classes** | State management yang type-safe (BLoC/Cubit jadi rapi) |
| **Extension Types** | Zero-cost abstraction untuk wrapper (misal `UserId`, `Email`) |
| **Native Interop (FFI Gen)** | Panggil C/Rust/Go langsung tanpa platform channel |

**Tugas minggu ini:** Ubah satu project lama (misal Finance Tracker) pakai *sealed classes* untuk state, *records* untuk return service, *patterns* untuk parsing JSON. Rasakan bedanya.

---

## 2. Arsitektur Skala Tim: Modular + Clean + Feature-First

Di artikel #58–59 sudah sentuh modular. Di dunia nyata (tim 5–20 dev), struktur folder jadi *survival kit*:

```text
lib/
├── core/              # Shared: theme, di, network, utils, extensions
├── features/
│   ├── auth/
│   │   ├── data/      # Repository impl, datasource, model
│   │   ├── domain/    # Entity, repository interface, usecase
│   │   └── presentation/ # Bloc, page, widget
│   ├── cart/
│   └── checkout/
├── app/               # App widget, routing, providers
└── main.dart
```

**Prinsip:** Feature *self-contained*. Tim auth bisa kerja parallel tim checkout tanpa conflict. Pakai **Melos** (artikel #65) untuk monorepo multi-package.

---

## 3. Testing Strategy yang Nyata

Banyak tim *skip* testing karena "deadline". Ironisnya, **testing cepat di awal = lambat nanti**. Target coverage realistis:

| Layer | Tool | Target |
|-------|------|--------|
| Unit (business logic) | `test` + `mocktail` | ≥ 80% |
| Widget (UI kritis) | `flutter_test` + `golden_toolkit` | ≥ 60% |
| Integration (flow utama) | `integration_test` + `patrol` | 5–10 skenario |
| Contract (API) | `pact_dart` | Consumer-driven |

**Golden tests** (snapshot visual) mencegah regression UI diam-diam. `golden_toolkit` + CI GitHub Actions = confidence deploy.

---

## 4. Performa & Profiling: Dari "Bisa Jalan" Jadi "Lancar 60/120 FPS"

Artikel #56 sudah bahas optimasi. Level lanjut:

- **Flutter GPU / Impeller**: Enable di `flutter run --enable-impeller` (iOS default, Android experimental). Profile dengan `flutter run --profile` + **DevTools > Performance > Flutter Frames**.
- **Shader compilation jank**: Pakai `warmUpShader()` atau pre-compile di CI.
- **Memory leak**: `dart devtools` > Memory > *Profile* → cari retained size naik terus.
- **Isolate untuk heavy compute**: Parsing JSON besar, enkripsi, image processing — pindah ke isolate (artikel #47).
- **WasmGC untuk Web**: `flutter build web --wasm` — ukuran lebih kecil, startup lebih cepat.

---

## 5. Platform Expansion: Mobile → Web → Desktop → Embedded

Kamu sudah bangun mobile app (artikel #71–90). Langkah selanjutnya:

| Platform | Tantangan Utama | Solusi |
|----------|-----------------|--------|
| **Web (PWA/SEO)** | SSR, hydration, crawlability | `flutter build web --wasm` + `seo` package + pre-rendering |
| **Desktop (Windows/macOS/Linux)** | Window management, native menu, tray, file association | `bitsdojo_window`, `window_manager`, `msix`/`dmg`/`appimage` packaging |
| **Embedded (IoT, kiosk, automotive)** | No GPU, limited RAM, real-time | Flutter Embedder API, `flutter-pi`, Sony ELF |

**Tips:** Jangan *port* semua sekaligus. Pilih satu target bisnis butuhkan, *polish* hingga production-ready.

---

## 6. DevOps & Release Engineering

Artikel #41 & #66 sentuh CI/CD & Fastlane. Level production:

- **Release train**: `main` → `release/v1.x` branch → tag `v1.2.3` → auto-build → staging → prod.
- **Feature flags**: `firebase_remote_config` atau `launchdarkly` untuk rollout bertahap.
- **Crash reporting**: `sentry_flutter` + `crashlytics` (dual untuk redundansi).
- **Analytics event-driven**: `amplitude_flutter` / `mixpanel` — track funnel, bukan pageview.
- **Automated screenshot testing**: `fastlane screengrab` + `golden_toolkit` di CI.

---

## 7. Monetisasi & Bisnis (Kalau Mau Jadi Founder/Indie Hacker)

Artikel #68 (AdMob) cuma ujung gunung es. Topik lain yang perlu dikuasai:

| Topik | Resource |
|-------|----------|
| **In-App Purchase (iOS/Android)** | `in_app_purchase` package, Server-side verification (App Store Connect API, Play Developer API) |
| **Subscription & RevenueCat** | `purchases_flutter` — handle trial, grace period, win-back |
| **Paywall A/B Testing** | `superwall_flutter` / custom remote config |
| **App Store Optimization (ASO)** | Keyword research, screenshot A/B, review management |
| **Legal/Compliance** | GDPR, CCPA, App Tracking Transparency (ATT), Play Data Safety |

---

## 8. Kontribusi Open Source & Personal Brand

Cara tercepat naik gaji & peluang: **jadi yang *visible***.

1. **Contribute ke package populer**: `provider`, `bloc`, `dio`, `drift`, `riverpod`, `flame`. Mulai dari docs, test, bug fix kecil.
2. **Bikin package sendiri**: Publish ke `pub.dev`. Contoh: wrapper API Indonesia (BPJS, Dukcapil, RajaOngkir), custom widget unik, CLI tool.
3. **Tulis teknis**: Blog (seperti ini), Medium, Dev.to, LinkedIn. Share *lessons learned*, bukan copy-paste docs.
4. **Speak di meetup/konferensi**: Flutter Indonesia, GDG, Dart Conf. CfP biasanya buka 3–6 bulan sebelum event.
5. **Mentor junior**: Buka PR review gratis, jawab di StackOverflow/Discord. *Teaching is the best learning*.

---

## 9. Roadmap 12 Bulan Depan (Contoh)

| Bulan | Fokus | Output |
|-------|-------|--------|
| 1–2 | Dart 3+ mastery + WasmGC | Migrate 1 project lama ke sealed/records/patterns |
| 3–4 | Arsitektur modular + Melos | Extract core packages, publish internal package |
| 5–6 | Testing & Golden CI | Coverage ≥ 80%, golden test di CI, zero flaky |
| 7–8 | Desktop/Web production | Release versi desktop (msix/dmg) + PWA SEO-ready |
| 9–10 | Monetisasi & IAP | Implement subscription + RevenueCat di 1 app |
| 11–12 | Open source + Brand | Publish 1 package pub.dev + 2 artikel teknis + 1 talk |

---

## 10. Tooling yang Wajib Dikuasai 2025+

| Kategori | Tools |
|----------|-------|
| **IDE** | VS Code + Flutter extension (atau Android Studio/Fleet) |
| **CLI** | `melos`, `very_good_cli`, `fvm` (Flutter version management) |
| **Debug** | DevTools, `dart analyze --fatal-infos`, `dcmd` (Dart Code Metrics) |
| **Design** | Figma + `figma_to_flutter` / `flutter_figma` plugin |
| **Backend** | Supabase / PocketBase / Appwrite / custom Dart Frog / Serverpod |
| **Database Local** | Drift (SQLite), Hive, ObjectBox, Isar |
| **State** | BLoC / Riverpod / GetIt + Cubit (pilih 1, master) |

---

## Penutup: Konsistensi > Intensitas

90 hari itu buktikan kamu *bisa* konsisten. 90 hari berikutnya, dan 90 hari lagi — itu yang membedakan *junior* vs *senior*, *hobi* vs *karier*, *mimpi* vs *produk nyata*.

Flutter bukan cuma framework. Itu **skill set portable**: Dart, reactive UI, multi-platform, compiler toolchain, AOT/JIT, graphics pipeline. Apa pun tren depan (AI-generated UI, spatial computing, quantum?), fundamental ini tetap relevan.

**Coba sendiri!** Ambil satu topik dari daftar atas, set target 2 minggu, buat project kecil, push ke GitHub, tulis artikel singkat. Share ke sosial media dan tag **@ahsai001** — saya mau lihat progress kamu.

---

*Artikel ini menutup seri 90 hari Flutter. Terima kasih sudah mengikuti dari artikel #1. Arsip lengkap: https://ahsai.my.id/blog/categories/flutter/*