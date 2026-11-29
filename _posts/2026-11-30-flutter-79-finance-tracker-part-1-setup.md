---
layout: post
title: "Flutter #79: Finance Tracker Part 1 - Setup & Architecture"
date: 2026-11-30 07:00:00 +0700
categories: [flutter]
tags: [flutter, dart, tutorial, indonesia]
---

Hai Flutter developers! 👋

Selamat datang di **FASE 6: PROJECT** — rangkaian pembuatan aplikasi nyata dari nol sampai siap production. Kita mulai dengan **Finance Tracker** (4 part), aplikasi pencatat keuangan pribadi yang clean, scalable, dan pakai best practices modern Flutter.

Di part 1 ini, kita akan:
1. Setup project structure dengan **Clean Architecture + Modular (Feature-First)**
2. Konfigurasi dependency: **Riverpod** (state management), **Drift** (local DB), **go_router** (navigation), **freezed** (immutable models)
3. Siapkan **theme**, **routing**, dan **core utilities** yang akan dipakai sepanjang project

> 💡 **Kenapa Finance Tracker?** Aplikasi keuangan butuh: offline-first, relasi data kompleks (transaksi ↔ kategori ↔ akun), sync ke cloud nanti, dan performa list yang smooth. Cocok banget buat latihan full-stack Flutter!

---

## 1. Buat Project Baru

```bash
flutter create finance_tracker --org com.ahsai --project-name finance_tracker
cd finance_tracker
```

Struktur folder target (Feature-First / Modular):

```
lib/
├── core/                    # Shared kernel (theme, router, di, utils, constants)
│   ├── constants/
│   ├── di/                  # Dependency injection (get_it / riverpod providers)
│   ├── router/
│   ├── theme/
│   └── utils/
├── features/                # Setiap fitur = module mandiri
│   ├── accounts/
│   ├── categories/
│   ├── transactions/
│   ├── reports/
│   └── settings/
├── shared/                  # Widget & util yang dipakai >1 fitur
│   ├── widgets/
│   └── extensions/
└── main.dart
```

---

## 2. Dependencies (pubspec.yaml)

Tambahkan ke `pubspec.yaml` — kita pakai **Riverpod 2.x** (codegen), **Drift** (SQLite type-safe), **go_router**, **freezed**, **json_serializable**, **intl**, **fl_chart** (buat grafik nanti).

```yaml
dependencies:
  flutter:
    sdk: flutter
  flutter_riverpod: ^2.5.1
  riverpod_annotation: ^2.3.5
  go_router: ^14.2.0
  drift: ^2.18.0
  sqlite3_flutter_libs: ^0.5.0
  path_provider: ^2.1.3
  path: ^1.9.0
  freezed_annotation: ^2.4.4
  json_annotation: ^4.9.0
  intl: ^0.19.0
  fl_chart: ^0.68.0
  # UI helpers
  gap: ^3.0.1
  flutter_slidable: ^3.1.0

dev_dependencies:
  flutter_test:
    sdk: flutter
  build_runner: ^2.4.11
  riverpod_generator: ^2.4.2
  custom_lint: ^0.6.4
  riverpod_lint: ^2.3.10
  drift_dev: ^2.18.0
  freezed: ^2.5.2
  json_serializable: ^6.8.0
```

Jalankan:

```bash
flutter pub get
dart run build_runner build --delete-conflicting-outputs
```

---

## 3. Core: Theme & Constants

**lib/core/constants/app_constants.dart**

```dart
class AppConstants {
  static const String appName = 'Finance Tracker';
  static const String databaseName = 'finance_tracker.db';
  static const int databaseVersion = 1;
  
  // Currency default Indonesia
  static const String defaultCurrencyCode = 'IDR';
  static const String defaultCurrencySymbol = 'Rp';
  static const int defaultDecimalDigits = 0;
}
```

**lib/core/theme/app_theme.dart** — Material 3 + Dark Mode ready

```dart
import 'package:flutter/material.dart';
import 'package:google_fonts/google_fonts.dart';

class AppTheme {
  static const Color _primaryLight = Color(0xFF006D5B);   // Teal 700
  static const Color _primaryDark = Color(0xFF4DB6AC);    // Teal 300
  static const Color _surfaceLight = Color(0xFFF5F5F5);
  static const Color _surfaceDark = Color(0xFF1E1E1E);

  static ThemeData lightTheme = ThemeData(
    useMaterial3: true,
    brightness: Brightness.light,
    colorScheme: ColorScheme.fromSeed(
      seedColor: _primaryLight,
      brightness: Brightness.light,
      surface: _surfaceLight,
    ),
    textTheme: GoogleFonts.interTextTheme(),
    appBarTheme: const AppBarTheme(
      centerTitle: true,
      elevation: 0,
      scrolledUnderElevation: 1,
    ),
    cardTheme: CardThemeData(
      elevation: 0,
      shape: RoundedRectangleBorder(borderRadius: BorderRadius.circular(16)),
      margin: EdgeInsets.zero,
    ),
    floatingActionButtonTheme: const FloatingActionButtonThemeData(
      shape: StadiumBorder(),
    ),
    navigationBarTheme: NavigationBarThemeData(
      height: 72,
      labelBehavior: NavigationDestinationLabelBehavior.alwaysShow,
      indicatorColor: _primaryLight.withOpacity(0.12),
    ),
  );

  static ThemeData darkTheme = ThemeData(
    useMaterial3: true,
    brightness: Brightness.dark,
    colorScheme: ColorScheme.fromSeed(
      seedColor: _primaryDark,
      brightness: Brightness.dark,
      surface: _surfaceDark,
    ),
    textTheme: GoogleFonts.interTextTheme(ThemeData.dark().textTheme),
    appBarTheme: const AppBarTheme(
      centerTitle: true,
      elevation: 0,
      scrolledUnderElevation: 1,
    ),
    cardTheme: CardThemeData(
      elevation: 0,
      shape: RoundedRectangleBorder(borderRadius: BorderRadius.circular(16)),
      margin: EdgeInsets.zero,
    ),
    floatingActionButtonTheme: const FloatingActionButtonThemeData(
      shape: StadiumBorder(),
    ),
    navigationBarTheme: NavigationBarThemeData(
      height: 72,
      labelBehavior: NavigationDestinationLabelBehavior.alwaysShow,
      indicatorColor: _primaryDark.withOpacity(0.16),
    ),
  );
}
```

---

## 4. Core: Routing (go_router + Riverpod)

**lib/core/router/app_router.dart**

```dart
import 'package:flutter_riverpod/flutter_riverpod.dart';
import 'package:go_router/go_router.dart';

// Route paths
class AppRoutes {
  static const String home = '/';
  static const String transactions = '/transactions';
  static const String addTransaction = '/transactions/add';
  static const String editTransaction = '/transactions/edit/:id';
  static const String accounts = '/accounts';
  static const String addAccount = '/accounts/add';
  static const String categories = '/categories';
  static const String addCategory = '/categories/add';
  static const String reports = '/reports';
  static const String settings = '/settings';
}

final routerProvider = Provider<GoRouter>((ref) {
  return GoRouter(
    initialLocation: AppRoutes.home,
    routes: [
      // Bottom Nav Shell
      StatefulShellRoute.indexedStack(
        builder: (context, state, navigationShell) {
          return _MainShell(navigationShell: navigationShell);
        },
        branches: [
          // Branch 0: Transactions (Home)
          StatefulShellBranch(routes: [
            GoRoute(
              path: AppRoutes.home,
              builder: (context, state) => const TransactionsScreen(),
              routes: [
                GoRoute(
                  path: 'add',
                  builder: (context, state) => const AddEditTransactionScreen(),
                ),
                GoRoute(
                  path: 'edit/:id',
                  builder: (context, state) => AddEditTransactionScreen(
                    transactionId: int.parse(state.pathParameters['id']!),
                  ),
                ),
              ],
            ),
          ]),
          // Branch 1: Accounts
          StatefulShellBranch(routes: [
            GoRoute(
              path: AppRoutes.accounts,
              builder: (context, state) => const AccountsScreen(),
              routes: [
                GoRoute(
                  path: 'add',
                  builder: (context, state) => const AddEditAccountScreen(),
                ),
              ],
            ),
          ]),
          // Branch 2: Categories
          StatefulShellBranch(routes: [
            GoRoute(
              path: AppRoutes.categories,
              builder: (context, state) => const CategoriesScreen(),
              routes: [
                GoRoute(
                  path: 'add',
                  builder: (context, state) => const AddEditCategoryScreen(),
                ),
              ],
            ),
          ]),
          // Branch 3: Reports
          StatefulShellBranch(routes: [
            GoRoute(
              path: AppRoutes.reports,
              builder: (context, state) => const ReportsScreen(),
            ),
          ]),
          // Branch 4: Settings
          StatefulShellBranch(routes: [
            GoRoute(
              path: AppRoutes.settings,
              builder: (context, state) => const SettingsScreen(),
            ),
          ]),
        ],
      ),
    ],
  );
});

// Shell dengan BottomNavigationBar
class _MainShell extends ConsumerWidget {
  final StatefulNavigationShell navigationShell;
  const _MainShell({required this.navigationShell});

  @override
  Widget build(BuildContext context, WidgetRef ref) {
    return Scaffold(
      body: navigationShell,
      bottomNavigationBar: NavigationBar(
        selectedIndex: navigationShell.currentIndex,
        onDestinationSelected: (index) =>
            navigationShell.goBranch(index, initialLocation: index == navigationShell.currentIndex),
        destinations: const [
          NavigationDestination(
            icon: Icon(Icons.receipt_long_outlined),
            selectedIcon: Icon(Icons.receipt_long),
            label: 'Transaksi',
          ),
          NavigationDestination(
            icon: Icon(Icons.account_balance_wallet_outlined),
            selectedIcon: Icon(Icons.account_balance_wallet),
            label: 'Akun',
          ),
          NavigationDestination(
            icon: Icon(Icons.category_outlined),
            selectedIcon: Icon(Icons.category),
            label: 'Kategori',
          ),
          NavigationDestination(
            icon: Icon(Icons.analytics_outlined),
            selectedIcon: Icon(Icons.analytics),
            label: 'Laporan',
          ),
          NavigationDestination(
            icon: Icon(Icons.settings_outlined),
            selectedIcon: Icon(Icons.settings),
            label: 'Pengaturan',
          ),
        ],
      ),
    );
  }
}
```

---

## 5. Core: Dependency Injection (Riverpod Providers)

**lib/core/di/providers.dart** — Semua provider global di sini

```dart
import 'package:flutter_riverpod/flutter_riverpod.dart';
import 'package:drift/drift.dart';
import 'package:path_provider/path_provider.dart';
import 'package:path/path.dart' as p;

// Import database (akan dibuat nanti)
import '../../features/transactions/data/transaction_database.dart';
import '../../features/accounts/data/account_database.dart';
import '../../features/categories/data/category_database.dart';

// Database provider (singleton)
final databaseProvider = Provider<AppDatabase>((ref) {
  throw UnimplementedError('Initialize di main.dart');
});

// Repository providers
final transactionRepositoryProvider = Provider<TransactionRepository>((ref) {
  final db = ref.watch(databaseProvider);
  return TransactionRepository(db);
});

final accountRepositoryProvider = Provider<AccountRepository>((ref) {
  final db = ref.watch(databaseProvider);
  return AccountRepository(db);
});

final categoryRepositoryProvider = Provider<CategoryRepository>((ref) {
  final db = ref.watch(databaseProvider);
  return CategoryRepository(db);
});

// State notifiers (akan dibuat per feature)
final transactionListProvider =
    StateNotifierProvider<TransactionListNotifier, AsyncValue<List<Transaction>>>((ref) {
  return TransactionListNotifier(ref.watch(transactionRepositoryProvider));
});
```

---

## 6. Main.dart — Inisialisasi Semua

**lib/main.dart**

```dart
import 'package:flutter/material.dart';
import 'package:flutter_riverpod/flutter_riverpod.dart';
import 'package:drift/drift.dart';
import 'package:path_provider/path_provider.dart';
import 'package:path/path.dart' as p;

import 'core/theme/app_theme.dart';
import 'core/router/app_router.dart';
import 'core/di/providers.dart';
import 'features/transactions/data/transaction_database.dart';

void main() async {
  WidgetsFlutterBinding.ensureInitialized();

  // Init database
  final dir = await getApplicationDocumentsDirectory();
  final dbPath = p.join(dir.path, 'finance_tracker.db');
  final database = AppDatabase(NativeDatabase.createInBackground(dbPath));

  // Override database provider
  runApp(
    ProviderScope(
      overrides: [
        databaseProvider.overrideWithValue(database),
      ],
      child: const FinanceTrackerApp(),
    ),
  );
}

class FinanceTrackerApp extends ConsumerWidget {
  const FinanceTrackerApp({super.key});

  @override
  Widget build(BuildContext context, WidgetRef ref) {
    final router = ref.watch(routerProvider);
    return MaterialApp.router(
      title: 'Finance Tracker',
      debugShowCheckedModeBanner: false,
      theme: AppTheme.lightTheme,
      darkTheme: AppTheme.darkTheme,
      themeMode: ThemeMode.system,
      routerConfig: router,
    );
  }
}
```

> ⚠️ **Catatan:** `AppDatabase` belum dibuat — kita buat di step selanjutnya saat bikin feature **transactions**.

---

## 7. Shared Widgets (Reusable)

**lib/shared/widgets/empty_state.dart**

```dart
import 'package:flutter/material.dart';
import 'package:gap/gap.dart';

class EmptyState extends StatelessWidget {
  final IconData icon;
  final String title;
  final String message;
  final Widget? action;

  const EmptyState({
    super.key,
    required this.icon,
    required this.title,
    required this.message,
    this.action,
  });

  @override
  Widget build(BuildContext context) {
    final theme = Theme.of(context);
    return Center(
      child: Padding(
        padding: const EdgeInsets.all(24),
        child: Column(
          mainAxisSize: MainAxisSize.min,
          children: [
            Icon(icon, size: 64, color: theme.colorScheme.outline),
            const Gap(16),
            Text(title, style: theme.textTheme.headlineSmall),
            const Gap(8),
            Text(
              message,
              style: theme.textTheme.bodyMedium?.copyWith(color: theme.colorScheme.onSurfaceVariant),
              textAlign: TextAlign.center,
            ),
            if (action != null) ...[const Gap(24), action!],
          ],
        ),
      ),
    );
  }
}
```

**lib/shared/widgets/amount_text.dart** — Format uang konsisten

```dart
import 'package:flutter/material.dart';
import 'package:intl/intl.dart';
import '../extensions/num_extensions.dart';

class AmountText extends StatelessWidget {
  final num amount;
  final TextStyle? style;
  final bool showSign;
  final String currencySymbol;

  const AmountText(
    this.amount, {
    super.key,
    this.style,
    this.showSign = true,
    this.currencySymbol = 'Rp',
  });

  @override
  Widget build(BuildContext context) {
    final isPositive = amount > 0;
    final isNegative = amount < 0;
    final color = isPositive ? Colors.green : isNegative ? Colors.red : null;
    final prefix = showSign && isPositive ? '+' : '';

    return Text(
      '$prefix$currencySymbol ${amount.abs().formatCurrency()}',
      style: style?.copyWith(color: color, fontWeight: FontWeight.w600),
    );
  }
}
```

**lib/shared/extensions/num_extensions.dart**

```dart
import 'package:intl/intl.dart';

extension NumExtensions on num {
  String formatCurrency({String locale = 'id_ID'}) {
    final formatter = NumberFormat.currency(
      locale: locale,
      symbol: '',
      decimalDigits: 0,
    );
    return formatter.format(this);
  }
}
```

---

## 8. Placeholder Screens (Supaya Routing Jalan)

Buat file placeholder minimal di setiap feature supaya `go_router` tidak error. Contoh:

**lib/features/transactions/presentation/screens/transactions_screen.dart**

```dart
import 'package:flutter/material.dart';
import 'package:flutter_riverpod/flutter_riverpod.dart';
import '../../../shared/widgets/empty_state.dart';

class TransactionsScreen extends ConsumerWidget {
  const TransactionsScreen({super.key});

  @override
  Widget build(BuildContext context, WidgetRef ref) {
    return Scaffold(
      appBar: AppBar(title: const Text('Transaksi')),
      floatingActionButton: FloatingActionButton.extended(
        onPressed: () => context.go('/transactions/add'),
        icon: const Icon(Icons.add),
        label: const Text('Tambah'),
      ),
      body: const EmptyState(
        icon: Icons.receipt_long_outlined,
        title: 'Belum Ada Transaksi',
        message: 'Tap tombol + untuk menambah transaksi pertama.',
      ),
    );
  }
}
```

Buat serupa untuk: `AccountsScreen`, `CategoriesScreen`, `ReportsScreen`, `SettingsScreen`, `AddEditTransactionScreen`, `AddEditAccountScreen`, `AddEditCategoryScreen` (kosong dulu, isi di part 2-4).

---

## 9. Generate Code & Test

```bash
dart run build_runner build --delete-conflicting-outputs
flutter run
```

Kamu harus lihat:
- Bottom nav 5 tab jalan
- Theme light/dark otomatis ikut system
- Routing nested (tambah transaksi → push ke `/transactions/add`) jalan
- Provider DI siap dipakai

---

## 🎯 Ringkasan Part 1

| Komponen | Status |
|----------|--------|
| Project structure (Feature-First) | ✅ |
| Dependencies (Riverpod, Drift, go_router, freezed) | ✅ |
| Theme (Material 3, Dark Mode, Google Fonts) | ✅ |
| Router (StatefulShell + Bottom Nav) | ✅ |
| DI Providers (database, repository, notifiers) | ✅ |
| Shared widgets & extensions | ✅ |
| Placeholder screens | ✅ |

---

## 📍 Part 2 Preview

Di **Part 2** kita bangun **Database Layer (Drift)** lengkap:
- Tabel: `accounts`, `categories`, `transactions` (dengan relasi FK)
- Type converters untuk `DateTime`, `TransactionType` (income/expense/transfer)
- DAO & Repository pattern
- Migration strategy

Stay tuned! 🚀

---

**Coba sendiri! Share ke sosial media dan tag @ahsai001**