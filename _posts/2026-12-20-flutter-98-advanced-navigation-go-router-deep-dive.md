---
layout: post
title: "Flutter #98: Advanced Navigation dengan go_router — Deep Dive"
date: 2026-12-20 07:00:00 +0700
categories: [flutter]
tags: [flutter, dart, tutorial, indonesia, navigation, go_router]
---

Navigasi adalah jantung setiap aplikasi Flutter. Setelah belajar `Navigator.push` dan *Named Routes* di artikel #8, saatnya kita naik level ke **go_router** — solusi navigasi modern yang jadi standar de facto untuk aplikasi production. Di artikel ini kita bahas *deep link*, *redirect guards*, *nested navigation*, dan *state restoration* dengan contoh kode yang siap dipakai.

---

## Kenapa go_router?

`Navigator` bawaan Flutter powerful tapi *verbose* dan rawan error saat skala aplikasi membesar. Masalah klasik:
- Typo di nama route string (`/user/profile` vs `/user/profil`)
- Sulit *deep linking* dari notifikasi/email
- *Redirect* logic (misal: belum login → halaman login) tersebar di mana-mana
- *Nested navigation* (BottomNavigationBar + tab masing-masing punya stack sendiri) ribet

**go_router** (dari tim Flutter) pecahkan semuanya dengan:
- **Declarative routing**: route didefinisikan sebagai struktur data, bukan string terpisah
- **URL-based**: sinkron otomatis dengan browser URL (Web) & deep link (Mobile)
- **Redirect guards**: logika otentikasi/guard di satu tempat
- **Nested navigation** via `ShellRoute` & `Navigator` per cabang

---

## Setup & Dependensi

```yaml
# pubspec.yaml
dependencies:
  flutter:
    sdk: flutter
  go_router: ^14.2.0   # versi stabil saat tulisan ini
```

Jalankan `flutter pub get`.

---

## Definisi Route Declarative

Buat file `lib/router/app_router.dart`:

```dart
// lib/router/app_router.dart
import 'package:flutter/material.dart';
import 'package:go_router/go_router.dart';
import '../features/auth/screens/login_screen.dart';
import '../features/home/screens/home_screen.dart';
import '../features/profile/screens/profile_screen.dart';
import '../features/settings/screens/settings_screen.dart';
import '../shared/widgets/main_shell.dart';

final GoRouter appRouter = GoRouter(
  initialLocation: '/',
  debugLogDiagnostics: true, // logging navigasi di console
  redirect: _authRedirect,   // guard terpusat
  routes: [
    // ShellRoute untuk BottomNavigationBar yang persist
    ShellRoute(
      builder: (context, state, child) => MainShell(child: child),
      routes: [
        GoRoute(
          path: '/',
          name: 'home',
          builder: (context, state) => const HomeScreen(),
        ),
        GoRoute(
          path: '/profile',
          name: 'profile',
          builder: (context, state) => const ProfileScreen(),
        ),
        GoRoute(
          path: '/settings',
          name: 'settings',
          builder: (context, state) => const SettingsScreen(),
        ),
      ],
    ),
    // Route di luar shell (full-screen, tanpa bottom nav)
    GoRoute(
      path: '/login',
      name: 'login',
      builder: (context, state) => const LoginScreen(),
    ),
    // Contoh route dengan parameter & query
    GoRoute(
      path: '/product/:id',
      name: 'product-detail',
      builder: (context, state) {
        final productId = state.pathParameters['id']!;
        final tab = state.uri.queryParameters['tab'] ?? 'detail';
        return ProductDetailScreen(productId: productId, initialTab: tab);
      },
    ),
  ],
  // Error handling global
  errorBuilder: (context, state) => Scaffold(
    body: Center(child: Text('Route not found: ${state.uri}')),
  ),
);

// Guard otentikasi terpusat
String? _authRedirect(BuildContext context, GoRouterState state) {
  final isLoggedIn = AuthService.instance.isLoggedIn;
  final isLoginRoute = state.matchedLocation == '/login';

  if (!isLoggedIn && !isLoginRoute) {
    return '/login?redirect=${Uri.encodeComponent(state.matchedLocation)}';
  }
  if (isLoggedIn && isLoginRoute) {
    return '/'; // sudah login, tendang ke home
  }
  return null; // lanjut normal
}
```

---

## MainShell: Bottom Navigation Persisten

`ShellRoute` membungkus child routes agar widget parent (BottomNav) tidak rebuild saat pindah tab.

```dart
// lib/shared/widgets/main_shell.dart
import 'package:flutter/material.dart';
import 'package:go_router/go_router.dart';

class MainShell extends StatefulWidget {
  final Widget child;
  const MainShell({required this.child, super.key});

  @override
  State<MainShell> createState() => _MainShellState();
}

class _MainShellState extends State<MainShell> {
  int _currentIndex = 0;

  static const _tabs = [
    '/',
    '/profile',
    '/settings',
  ];

  void _onTap(int index) {
    if (index == _currentIndex) return;
    setState(() => _currentIndex = index);
    context.go(_tabs[index]); // navigasi declarative
  }

  @override
  Widget build(BuildContext context) {
    // Sinkronkan index dengan route saat ini (misal deep link masuk ke /profile)
    final location = GoRouterState.of(context).uri.toString();
    _currentIndex = _tabs.indexWhere((t) => location.startsWith(t));
    if (_currentIndex == -1) _currentIndex = 0;

    return Scaffold(
      body: widget.child,
      bottomNavigationBar: NavigationBar(
        selectedIndex: _currentIndex,
        onDestinationSelected: _onTap,
        destinations: const [
          NavigationDestination(icon: Icon(Icons.home), label: 'Home'),
          NavigationDestination(icon: Icon(Icons.person), label: 'Profile'),
          NavigationDestination(icon: Icon(Icons.settings), label: 'Settings'),
        ],
      ),
    );
  }
}
```

---

## Navigasi Programatik & Type-Safe

Hindari hardcoded string. Pakai `context.pushNamed()` / `context.goNamed()`:

```dart
// Di mana saja di widget tree
ElevatedButton(
  onPressed: () => context.pushNamed(
    'product-detail',
    pathParameters: {'id': 'SKU-123'},
    queryParameters: {'tab': 'reviews'},
  ),
  child: const Text('Lihat Produk'),
);

// Go (replace stack) vs Push (tambah ke stack)
context.goNamed('settings');     // replace, tidak bisa back ke home
context.pushNamed('profile');    // push, bisa back
```

---

## Deep Link & Web URL Sync

go_router otomatis sinkronkan URL browser / deep link mobile. Tambahkan di `android/app/src/main/AndroidManifest.xml`:

```xml
<activity ...>
  <intent-filter>
    <action android:name="android.intent.action.VIEW" />
    <category android:name="android.intent.category.DEFAULT" />
    <category android:name="android.intent.category.BROWSABLE" />
    <data android:scheme="myapp" android:host="product" />
  </intent-filter>
</activity>
```

iOS: `Info.plist` tambah `CFBundleURLTypes` dengan scheme `myapp`.

Sekarang link `myapp://product/456?tab=specs` buka `ProductDetailScreen` langsung.

---

## State Restoration (Persist Scroll & Form)

Tambah `restorationScopeId` pada `MaterialApp.router`:

```dart
// lib/main.dart
MaterialApp.router(
  routerConfig: appRouter,
  restorationScopeId: 'app', // wajib untuk restoration
  // ...
);
```

Setiap `Scrollable` (ListView, GridView) dan `TextField` butuh `restorationId`:

```dart
ListView.builder(
  restorationId: 'product-list', // unik per screen
  itemBuilder: (context, index) => ListTile(
    title: Text('Item $index'),
    key: ValueKey('item-$index'), // key stabil untuk restoration
  ),
),
```

Saat user kill app → buka lagi via deep link, scroll position & input form tersimpan otomatis.

---

## Nested Navigation Lanjutan: Tab dengan Stack Sendiri

Butuh tiap tab BottomNav punya `Navigator` sendiri (misal: tab Home bisa push detail, back tetap di Home)? Bungkus child di `ShellRoute` dengan `Navigator`:

```dart
ShellRoute(
  builder: (context, state, child) => MainShell(child: child),
  navigatorContainerBuilder: (context, navigationBuilder) =>
      Navigator( // Navigator per shell
        key: _shellNavigatorKey,
        onGenerateInitialRoutes: (navigator, initialRoute) => [
          MaterialPageRoute(builder: (context) => navigationBuilder(context)),
        ],
      ),
  routes: [ ... ],
)
```

Sekarang `context.push()` di dalam tab Home hanya mempengaruhi stack Home, tidak tab Profile.

---

## Best Practices Checklist

| Praktik | Alasan |
|---------|--------|
| Definisi route di **satu file** (`app_router.dart`) | Single source of truth, mudah audit |
| Pakai `name` di `GoRoute` & `pushNamed`/`goNamed` | Refactor aman, IDE autocomplete |
| Guard otentikasi di **redirect** global | Tidak lupa guard di route baru |
| `ShellRoute` untuk UI persist (BottomNav, Drawer) | Perf & UX mulus, state tab terjaga |
| `restorationScopeId` + `restorationId` | User experience lanjut setelah kill app |
| `debugLogDiagnostics: true` saat dev | Debug navigasi di console |
| Hindari `context.go()` di `initState` / `build` | Bisa trigger rebuild loop / error |

---

## Kesimpulan

go_router bawa navigasi Flutter ke level production-ready: **declarative, type-safe, deep-link ready, nested-navigation friendly, dan support state restoration**. Kombinasi `ShellRoute` + `redirect` + `restorationId` bikin aplikasi terasa native & robust.

**Langkah selanjutnya**: Coba implementasi *role-based redirect* (admin vs user), *route-level loading indicator* pakai `GoRouter.refreshListenable()`, atau integrasi **Firebase Dynamic Links** untuk marketing campaign.

---

Coba sendiri! Share ke sosial media dan tag **@ahsai001**.