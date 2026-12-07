---
layout: post
title: "Flutter #86: Social Media App Part 4 - Polish, Testing & Deployment"
date: 2026-12-08 07:00:00 +0700
categories: [flutter]
tags: [flutter, dart, tutorial, indonesia]
---

Selamat datang di bagian terakhir dari seri **Social Media App**! 🎉

Kita sudah sampai di _finish line_. Di [Part 1](/2026/12/05/flutter-83-social-media-app-part-1-setup/) kita setup project, auth, dan Firestore. Di [Part 2](/2026/12/06/flutter-84-social-media-app-part-2-feed-timeline/) kita bangun feed timeline, infinite scroll, dan pull-to-refresh. Di [Part 3](/2026/12/07/flutter-85-social-media-app-part-3-profile-follow-notifications.md) kita selesaikan profile, follow system, dan notifikasi real-time.

Hari ini kita **polish** aplikasi biar production-ready: error handling global, loading states yang smooth, unit/widget testing, CI/CD GitHub Actions, dan build release APK/AAB. Yuk langsung aja! 🚀

---

## 1. Global Error Handling & User-Friendly SnackBar

Jangan biarkan error mentah muncul ke user. Bungkus panggilan async dengan `try-catch` dan tampilkan pesan ramah.

```dart
// lib/core/utils/app_snackbar.dart
import 'package:flutter/material.dart';

class AppSnackBar {
  static void show(BuildContext context, String message, {bool isError = false}) {
    ScaffoldMessenger.of(context).showSnackBar(
      SnackBar(
        content: Text(message),
        backgroundColor: isError ? Colors.red.shade700 : Colors.green.shade700,
        behavior: SnackBarBehavior.floating,
        shape: RoundedRectangleBorder(borderRadius: BorderRadius.circular(12)),
        margin: const EdgeInsets.all(16),
        duration: Duration(seconds: isError ? 4 : 3),
        action: isError
            ? SnackBarAction(
                label: 'Coba Lagi',
                textColor: Colors.white,
                onPressed: () {
                  // TODO: implement retry logic jika perlu
                },
              )
            : null,
      ),
    );
  }
}
```

Pemakaian di `FeedBloc` / `ProfileBloc`:

```dart
// lib/features/feed/bloc/feed_bloc.dart
Future<void> _onLikePost(LikePostEvent event, Emitter<FeedState> emit) async {
  try {
    await _postRepository.likePost(event.postId);
    // update local state optimistically
  } catch (e) {
    AppSnackBar.show(event.context, 'Gagal like post: $e', isError: true);
    // rollback optimistic update jika perlu
  }
}
```

---

## 2. Skeleton Loading & Shimmer Effect

Ganti `CircularProgressIndicator` biasa dengan **shimmer skeleton** biar UX terasa lebih cepat (perceived performance).

```dart
// lib/core/widgets/skeleton_loader.dart
import 'package:flutter/material.dart';
import 'package:shimmer/shimmer.dart';

class PostSkeleton extends StatelessWidget {
  const PostSkeleton({super.key});

  @override
  Widget build(BuildContext context) {
    return Shimmer.fromColors(
      baseColor: Colors.grey.shade300,
      highlightColor: Colors.grey.shade100,
      child: Card(
        margin: const EdgeInsets.symmetric(horizontal: 16, vertical: 8),
        child: Padding(
          padding: const EdgeInsets.all(16),
          child: Column(
            crossAxisAlignment: CrossAxisAlignment.start,
            children: [
              // Header: avatar + name + time
              Row(
                children: [
                  Container(width: 40, height: 40, decoration: BoxDecoration(color: Colors.white, shape: BoxShape.circle)),
                  const SizedBox(width: 12),
                  Expanded(
                    child: Column(
                      crossAxisAlignment: CrossAxisAlignment.start,
                      children: [
                        Container(width: 120, height: 16, color: Colors.white),
                        const SizedBox(height: 4),
                        Container(width: 80, height: 12, color: Colors.white),
                      ],
                    ),
                  ),
                ],
              ),
              const SizedBox(height: 16),
              // Content text lines
              Container(width: double.infinity, height: 16, color: Colors.white),
              const SizedBox(height: 8),
              Container(width: 200, height: 16, color: Colors.white),
              const SizedBox(height: 16),
              // Image placeholder
              Container(width: double.infinity, height: 200, color: Colors.white),
              const SizedBox(height: 16),
              // Action bar
              Row(
                mainAxisAlignment: MainAxisAlignment.spaceAround,
                children: List.generate(3, (i) => Container(width: 40, height: 40, color: Colors.white)),
              ),
            ],
          ),
        ),
      ),
    );
  }
}
```

Di `FeedListView`:

```dart
// lib/features/feed/widgets/feed_list_view.dart
if (state is FeedLoading && state.isFirstPage) {
  return ListView.builder(
    itemCount: 5, // tampilkan 5 skeleton
    itemBuilder: (_, __) => const PostSkeleton(),
  );
}
```

Tambah dependency di `pubspec.yaml`:

```yaml
dependencies:
  shimmer: ^3.0.0
```

---

## 3. Unit Test Repository & Bloc

Kita test `PostRepository` (mock Firestore) dan `FeedBloc` (mock repository). Pakai `mocktail` + `bloc_test`.

```yaml
# pubspec.yaml (dev_dependencies)
dev_dependencies:
  flutter_test:
    sdk: flutter
  bloc_test: ^9.1.7
  mocktail: ^1.0.3
  fake_cloud_firestore: ^3.0.0
```

```dart
// test/features/feed/bloc/feed_bloc_test.dart
import 'package:bloc_test/bloc_test.dart';
import 'package:flutter_test/flutter_test.dart';
import 'package:mocktail/mocktail.dart';
import 'package:fake_cloud_firestore/fake_cloud_firestore.dart';
import 'package:social_app/features/feed/bloc/feed_bloc.dart';
import 'package:social_app/features/feed/data/post_repository.dart';
import 'package:social_app/features/feed/domain/post_model.dart';

class MockPostRepository extends Mock implements PostRepository {}

void main() {
  late MockPostRepository mockRepo;
  late FeedBloc feedBloc;

  setUp(() {
    mockRepo = MockPostRepository();
    feedBloc = FeedBloc(postRepository: mockRepo);
  });

  tearDown(() => feedBloc.close());

  group('FeedBloc', () {
    final fakePosts = [
      PostModel(id: '1', userId: 'u1', content: 'Hello!', createdAt: DateTime.now()),
      PostModel(id: '2', userId: 'u2', content: 'World', createdAt: DateTime.now()),
    ];

    blocTest<FeedBloc, FeedState>(
      'emits [FeedLoading, FeedLoaded] when FetchPosts succeeds',
      build: () {
        when(() => mockRepo.getPosts(page: 1, limit: 10))
            .thenAnswer((_) async => fakePosts);
        return feedBloc;
      },
      act: (bloc) => bloc.add(const FetchPostsEvent()),
      expect: () => [
        isA<FeedLoading>(),
        isA<FeedLoaded>().having((s) => s.posts.length, 'posts length', 2),
      ],
    );

    blocTest<FeedBloc, FeedState>(
      'emits [FeedLoading, FeedError] when FetchPosts throws',
      build: () {
        when(() => mockRepo.getPosts(page: 1, limit: 10))
            .thenThrow(Exception('Network error'));
        return feedBloc;
      },
      act: (bloc) => bloc.add(const FetchPostsEvent()),
      expect: () => [
        isA<FeedLoading>(),
        isA<FeedError>().having((s) => s.message, 'error message', contains('Network error')),
      ],
    );
  });
}
```

Jalankan test:

```bash
flutter test test/features/feed/bloc/feed_bloc_test.dart
```

---

## 4. Widget Test: Feed List & Pull-to-Refresh

```dart
// test/features/feed/widgets/feed_list_widget_test.dart
import 'package:flutter_test/flutter_test.dart';
import 'package:flutter/material.dart';
import 'package:bloc_test/bloc_test.dart';
import 'package:mocktail/mocktail.dart';
import 'package:social_app/features/feed/bloc/feed_bloc.dart';
import 'package:social_app/features/feed/widgets/feed_list_view.dart';
import 'package:social_app/features/feed/domain/post_model.dart';

class MockFeedBloc extends MockBloc<FeedEvent, FeedState> implements FeedBloc {}

void main() {
  late MockFeedBloc mockBloc;

  setUp(() {
    mockBloc = MockFeedBloc();
  });

  testWidgets('FeedListView menampilkan daftar post', (tester) async {
    final posts = [
      PostModel(id: '1', userId: 'u1', content: 'Test post 1', createdAt: DateTime.now()),
      PostModel(id: '2', userId: 'u2', content: 'Test post 2', createdAt: DateTime.now()),
    ];

    whenListen(
      mockBloc,
      Stream.fromIterable([
        FeedLoaded(posts: posts, hasReachedMax: false),
      ]),
      initialState: FeedLoaded(posts: posts, hasReachedMax: false),
    );

    await tester.pumpWidget(
      MaterialApp(
        home: BlocProvider.value(value: mockBloc, child: const FeedListView()),
      ),
    );

    expect(find.text('Test post 1'), findsOneWidget);
    expect(find.text('Test post 2'), findsOneWidget);
  });

  testWidgets('Pull-to-refresh memicu FetchPostsEvent', (tester) async {
    whenListen(
      mockBloc,
      Stream.fromIterable([
        FeedLoaded(posts: [], hasReachedMax: false),
        FeedLoading(isFirstPage: true),
        FeedLoaded(posts: [PostModel(id: '3', userId: 'u3', content: 'New!', createdAt: DateTime.now())], hasReachedMax: false),
      ]),
      initialState: FeedLoaded(posts: [], hasReachedMax: false),
    );

    await tester.pumpWidget(
      MaterialApp(
        home: BlocProvider.value(value: mockBloc, child: const FeedListView()),
      ),
    );

    await tester.fling(find.byType(RefreshIndicator), const Offset(0, 300), 1000);
    await tester.pumpAndSettle();

    verify(() => mockBloc.add(const FetchPostsEvent(refresh: true))).called(1);
  });
}
```

---

## 5. GitHub Actions CI/CD Pipeline

Buat workflow yang **run test**, **analyze**, **build APK**, dan **upload artifact** setiap push ke `main`.

```yaml
# .github/workflows/ci.yml
name: CI/CD Social Media App

on:
  push:
    branches: [main]
  pull_request:
    branches: [main]

jobs:
  test-and-analyze:
    name: Test & Analyze
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - name: Setup Flutter
        uses: subosito/flutter-action@v2
        with:
          flutter-version: '3.24.3'
          channel: 'stable'

      - name: Get dependencies
        run: flutter pub get

      - name: Analyze code
        run: flutter analyze

      - name: Run tests
        run: flutter test --coverage

      - name: Upload coverage
        uses: codecov/codecov-action@v4
        with:
          files: ./coverage/lcov.info

  build-android:
    name: Build Android APK & AAB
    needs: test-and-analyze
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - name: Setup Flutter
        uses: subosito/flutter-action@v2
        with:
          flutter-version: '3.24.3'
          channel: 'stable'

      - name: Get dependencies
        run: flutter pub get

      - name: Build APK (release)
        run: flutter build apk --release --split-per-abi

      - name: Build App Bundle (release)
        run: flutter build appbundle --release

      - name: Upload APK artifacts
        uses: actions/upload-artifact@v4
        with:
          name: release-apk
          path: build/app/outputs/flutter-apk/*.apk

      - name: Upload AAB artifact
        uses: actions/upload-artifact@v4
        with:
          name: release-aab
          path: build/app/outputs/bundle/release/*.aab

  # Optional: Deploy ke Firebase App Distribution
  # deploy-firebase:
  #   needs: build-android
  #   runs-on: ubuntu-latest
  #   steps:
  #     - uses: actions/checkout@v4
  #     - name: Download AAB
  #       uses: actions/download-artifact@v4
  #       with:
  #         name: release-aab
  #         path: build/app/outputs/bundle/release/
  #     - name: Deploy to Firebase App Distribution
  #       uses: wzieba/Firebase-Distribution-Github-Action@v1
  #       with:
  #         appId: ${{ secrets.FIREBASE_APP_ID }}
  #         token: ${{ secrets.FIREBASE_TOKEN }}
  #         groups: testers
  #         file: build/app/outputs/bundle/release/app-release.aab
```

---

## 6. Build Release & Signing Config

### 6.1 Generate Keystore (hanya sekali)

```bash
keytool -genkey -v \
  -keystore ~/upload-keystore.jks \
  -keyalg RSA \
  -keysize 2048 \
  -validity 10000 \
  -alias upload
```

Simpan `upload-keystore.jks` di tempat aman (bukan di repo!). Catat `storePassword`, `keyPassword`, dan `alias`.

### 6.2 Konfigurasi `android/key.properties`

```properties
storePassword=YOUR_STORE_PASSWORD
keyPassword=YOUR_KEY_PASSWORD
keyAlias=upload
storeFile=../upload-keystore.jks
```

### 6.3 Edit `android/app/build.gradle.kts`

```kotlin
// android/app/build.gradle.kts
android {
    // ...
    signingConfigs {
        create("release") {
            val keyProperties = Properties()
            val keyPropertiesFile = rootProject.file("key.properties")
            if (keyPropertiesFile.exists()) {
                keyProperties.load(FileInputStream(keyPropertiesFile))
            }
            keyAlias = keyProperties["keyAlias"] as String?
            keyPassword = keyProperties["keyPassword"] as String?
            storeFile = file(keyProperties["storeFile"] as String?)
            storePassword = keyProperties["storePassword"] as String?
        }
    }
    buildTypes {
        release {
            signingConfig = signingConfigs.getByName("release")
            isMinifyEnabled = true // ProGuard/R8
            isShrinkResources = true
            proguardFiles(getDefaultProguardFile("proguard-android-optimize.txt"), "proguard-rules.pro")
        }
    }
}
```

### 6.4 Build manual (local)

```bash
flutter build apk --release --split-per-abi
flutter build appbundle --release
```

Hasil:
- `build/app/outputs/flutter-apk/app-arm64-v8a-release.apk` (untuk Play Store)
- `build/app/outputs/bundle/release/app-release.aab` (wajib untuk Play Console)

---

## 7. ProGuard Rules (Opsional tapi Disarankan)

```proguard
# android/app/proguard-rules.pro
-keep class com.google.firebase.** { *; }
-keep class com.google.android.gms.** { *; }
-keep class io.flutter.** { *; }
-dontwarn io.flutter.**
-keepattributes Signature,EnclosingMethod
```

---

## 8. Checklist Sebelum Rilis ke Play Store

| Item | Status |
|------|--------|
| ✅ App signing key di-upload ke Play Console (App signing by Google Play) | [ ] |
| ✅ `versionCode` & `versionName` naik di `pubspec.yaml` | [ ] |
| ✅ Icon app (adaptive icon) di `android/app/src/main/res/mipmap-*` | [ ] |
| ✅ Splash screen (flutter_native_splash) sudah generate | [ ] |
| ✅ Privacy Policy URL di Play Console | [ ] |
| ✅ Target SDK 34 (Android 14) di `build.gradle.kts` | [ ] |
| ✅ Data safety form diisi | [ ] |
| ✅ Test di device fisik (bukan cuma emulator) | [ ] |
| ✅ Crashlytics / Sentry integrated untuk monitoring error production | [ ] |

---

## 9. Bonus: Feature Flags & Remote Config

Untuk rollout fitur bertahap (misal: "New Feed Algorithm" hanya ke 10% user), pakai **Firebase Remote Config**.

```dart
// lib/core/config/remote_config.dart
import 'package:firebase_remote_config/firebase_remote_config.dart';

class AppRemoteConfig {
  static final _instance = FirebaseRemoteConfig.instance;

  static Future<void> initialize() async {
    await _instance.setConfigSettings(RemoteConfigSettings(
      minimumFetchInterval: const Duration(hours: 1),
    ));
    await _instance.setDefaults({
      'enable_new_feed_algorithm': false,
      'max_post_length': 2000,
    });
    await _instance.fetchAndActivate();
  }

  static bool get enableNewFeedAlgorithm => _instance.getBool('enable_new_feed_algorithm');
  static int get maxPostLength => _instance.getInt('max_post_length');
}
```

Pemakaian di `FeedBloc`:

```dart
if (AppRemoteConfig.enableNewFeedAlgorithm) {
  // panggil algorithm baru
} else {
  // algorithm lama
}
```

---

## Penutup 🎓

Selamat! Kamu sudah menyelesaikan **90 hari kurikulum Flutter** — dari *Hello World* sampai **Social Media App full-stack** siap production. 🎉

Yang sudah kita bahas di seri 4 bagian ini:
1. **Setup & Auth** — Firebase Auth, Firestore, BLoC structure
2. **Feed & Timeline** — Infinite scroll, pull-to-refresh, optimistic UI
3. **Profile & Social** — Follow system, real-time notifikasi, image picker
4. **Polish & Deploy** — Error handling, shimmer, testing, CI/CD, signing, Play Store checklist

**Next steps kamu:**
- 📱 Publish ke Play Store / App Store
- 📊 Tambah analytics (Firebase Analytics / Mixpanel)
- 🔔 Push notification via FCM (sudah di Part 3, tapi bisa diperdalam)
- 💰 Monetisasi: IAP / AdMob / Subscription
- 🌍 i18n multi-bahasa
- ♿ Accessibility audit

---

**Coba sendiri!** Clone repo, jalankan `flutter pub get`, `flutter run`, lalu **share ke sosial media dan tag @ahsai001**. 

Kalau ada pertanyaan atau mau request topik lanjutan (misal: *GraphQL backend*, *WebSocket scaling*, *Flutter Web SEO*), tulis di mention — saya balas! 🙌

*Happy coding & selamat merilis aplikasi pertamamu! 🚀*