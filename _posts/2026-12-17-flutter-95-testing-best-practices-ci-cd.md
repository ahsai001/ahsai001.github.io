---
layout: post
title: "Flutter #95: Testing Best Practices & CI/CD Integration — Strategi Testing Komprehensif dari Unit hingga Production"
date: 2026-12-17 07:00:00 +0700
categories: [flutter]
tags: [flutter, dart, tutorial, indonesia, testing, ci-cd, github-actions]
---

Kita sudah belajar unit testing (artikel #35), widget testing (#36), dan integration testing (#37). Sekarang saatnya menyatukan semuanya ke dalam **strategi testing yang kohesif** dan mengotomatiskan semuanya di pipeline CI/CD. Artikel ini akan membahas testing pyramid practical, test organization, mocking strategies, dan GitHub Actions workflow yang siap pakai.

---

## Testing Pyramid di Konteks Flutter

```
        /\
       /  \     Integration Tests (Sedikit)
      /----\    - Full app flows
     /      \   - Real device/emulator
    /--------\  Widget Tests (Sedang)
   /          \ - Widget tree behavior
  /------------\ Unit Tests (Banyak)
 /              \ - Pure logic, services, models
/________________\
```

**Prinsip utama:**
- **Unit tests (70%)**: Cepat, isolasi total, jalan di CI setiap commit
- **Widget tests (20%)**: Test UI behavior tanpa device, jalan di CI
- **Integration tests (10%)**: Slow, butuh device, jalan di PR/nightly

---

## 1. Struktur Folder Test yang Scalable

```
test/
├── unit/
│   ├── models/
│   │   └── transaction_model_test.dart
│   ├── services/
│   │   ├── api_service_test.dart
│   │   └── storage_service_test.dart
│   ├── repositories/
│   │   └── transaction_repository_test.dart
│   └── utils/
│       └── date_formatter_test.dart
├── widget/
│   ├── screens/
│   │   ├── home_screen_test.dart
│   │   └── transaction_form_test.dart
│   └── widgets/
│       ├── transaction_card_test.dart
│       └── category_chip_test.dart
├── integration/
│   ├── app_flow_test.dart
│   └── auth_flow_test.dart
├── helpers/
│   ├── test_helpers.dart
│   ├── mock_data.dart
│   └── widget_tester_extensions.dart
└── test_config.dart
```

---

## 2. Konfigurasi Test Global (`test/test_config.dart`)

```dart
// test/test_config.dart
import 'package:flutter_test/flutter_test.dart';

/// Setup global yang dijalankan sebelum semua test
void configureTestEnvironment() {
  TestWidgetsFlutterBinding.ensureInitialized();
  
  // Set default timeout untuk async operations
  // Default 30 detik, bisa diubah per test dengan `tester.pumpWidget(..., timeout: ...)`
}

/// Helper untuk memastikan widget tree sudah stable
Future<void> pumpAndSettle(WidgetTester tester, {Duration? timeout}) async {
  await tester.pumpAndSettle(timeout ?? const Duration(seconds: 5));
}

/// Extension untuk WidgetTester yang berguna
extension WidgetTesterExtensions on WidgetTester {
  /// Tap dan tunggu animasi selesai
  Future<void> tapAndSettle(Finder finder) async {
    await tap(finder);
    await pumpAndSettle(this);
  }
  
  /// Enter text dan tunggu rebuild
  Future<void> enterTextAndSettle(Finder finder, String text) async {
    await enterText(finder, text);
    await pumpAndSettle(this);
  }
}
```

---

## 3. Mocking Strategy dengan `mocktail`

Gunakan `mocktail` (lebih modern dari `mockito`, tidak perlu code generation):

```yaml
# pubspec.yaml
dev_dependencies:
  flutter_test:
    sdk: flutter
  mocktail: ^1.0.0
  bloc_test: ^9.1.0
  integration_test:
    sdk: flutter
```

```dart
// test/helpers/mock_data.dart
import 'package:mocktail/mocktail.dart';
import 'package:finance_tracker/models/transaction.dart';
import 'package:finance_tracker/repositories/transaction_repository.dart';

class MockTransactionRepository extends Mock implements TransactionRepository {}

/// Factory untuk test data yang konsisten
class TestData {
  static Transaction createTransaction({
    String id = 'test-1',
    String title = 'Test Transaction',
    double amount = 100000,
    TransactionType type = TransactionType.expense,
    DateTime? date,
    String categoryId = 'food',
  }) {
    return Transaction(
      id: id,
      title: title,
      amount: amount,
      type: type,
      date: date ?? DateTime.now(),
      categoryId: categoryId,
    );
  }
  
  static List<Transaction> createTransactionList({int count = 5}) {
    return List.generate(count, (i) => createTransaction(
      id: 'test-$i',
      title: 'Transaction $i',
      amount: (i + 1) * 50000.0,
    ));
  }
}
```

---

## 4. Unit Test: Repository Pattern dengan Mock

```dart
// test/unit/repositories/transaction_repository_test.dart
import 'package:flutter_test/flutter_test.dart';
import 'package:mocktail/mocktail.dart';
import 'package:finance_tracker/models/transaction.dart';
import 'package:finance_tracker/repositories/transaction_repository.dart';
import 'package:finance_tracker/services/api_service.dart';
import '../../helpers/mock_data.dart';
import '../../helpers/test_helpers.dart';

void main() {
  configureTestEnvironment();
  
  group('TransactionRepository', () {
    late MockApiService mockApiService;
    late TransactionRepository repository;
    
    setUp(() {
      mockApiService = MockApiService();
      repository = TransactionRepository(apiService: mockApiService);
      
      // Register fallback values untuk mocktail
      registerFallbackValue(Transaction.empty());
      registerFallbackValue(<Transaction>[]);
    });
    
    group('getTransactions', () {
      test('returns transactions when API succeeds', () async {
        // Arrange
        final transactions = TestData.createTransactionList(count: 3);
        when(() => mockApiService.getTransactions())
            .thenAnswer((_) async => transactions);
        
        // Act
        final result = await repository.getTransactions();
        
        // Assert
        expect(result, equals(transactions));
        verify(() => mockApiService.getTransactions()).called(1);
      });
      
      test('throws exception when API fails', () async {
        // Arrange
        when(() => mockApiService.getTransactions())
            .thenThrow(Exception('Network error'));
        
        // Act & Assert
        expect(
          () => repository.getTransactions(),
          throwsA(isA<Exception>()),
        );
      });
      
      test('caches results on second call', () async {
        // Arrange
        final transactions = TestData.createTransactionList();
        when(() => mockApiService.getTransactions())
            .thenAnswer((_) async => transactions);
        
        // Act
        await repository.getTransactions();
        await repository.getTransactions();
        
        // Assert - API hanya dipanggil sekali karena caching
        verify(() => mockApiService.getTransactions()).called(1);
      });
    });
    
    group('addTransaction', () {
      test('calls API and invalidates cache', () async {
        // Arrange
        final transaction = TestData.createTransaction();
        when(() => mockApiService.createTransaction(any()))
            .thenAnswer((_) async => transaction);
        
        // Act
        final result = await repository.addTransaction(transaction);
        
        // Assert
        expect(result, equals(transaction));
        verify(() => mockApiService.createTransaction(transaction)).called(1);
        // Cache seharusnya di-invalidate
        expect(repository.isCacheValid, isFalse);
      });
    });
  });
}
```

---

## 5. Widget Test: Screen dengan BLoC

```dart
// test/widget/screens/home_screen_test.dart
import 'package:flutter_test/flutter_test.dart';
import 'package:mocktail/mocktail.dart';
import 'package:bloc_test/bloc_test.dart';
import 'package:flutter_bloc/flutter_bloc.dart';
import 'package:finance_tracker/presentation/screens/home_screen.dart';
import 'package:finance_tracker/presentation/bloc/transaction_bloc.dart';
import 'package:finance_tracker/models/transaction.dart';
import '../../helpers/mock_data.dart';
import '../../helpers/test_helpers.dart';

class MockTransactionBloc extends MockBloc<TransactionEvent, TransactionState>
    implements TransactionBloc {}

void main() {
  configureTestEnvironment();
  
  group('HomeScreen', () {
    late MockTransactionBloc mockBloc;
    
    setUp(() {
      mockBloc = MockTransactionBloc();
    });
    
    Widget createWidgetUnderTest() {
      return MaterialApp(
        home: BlocProvider<TransactionBloc>.value(
          value: mockBloc,
          child: const HomeScreen(),
        ),
      );
    }
    
    testWidgets('shows loading indicator when state is loading', (tester) async {
      // Arrange
      whenListen(
        mockBloc,
        Stream.fromIterable([TransactionLoading()]),
        initialState: TransactionLoading(),
      );
      
      // Act
      await tester.pumpWidget(createWidgetUnderTest());
      
      // Assert
      expect(find.byType(CircularProgressIndicator), findsOneWidget);
    });
    
    testWidgets('shows transaction list when loaded', (tester) async {
      // Arrange
      final transactions = TestData.createTransactionList(count: 3);
      whenListen(
        mockBloc,
        Stream.fromIterable([TransactionLoaded(transactions)]),
        initialState: TransactionLoaded(transactions),
      );
      
      // Act
      await tester.pumpWidget(createWidgetUnderTest());
      await pumpAndSettle(tester);
      
      // Assert
      expect(find.byType(ListView), findsOneWidget);
      expect(find.text('Transaction 0'), findsOneWidget);
      expect(find.text('Transaction 1'), findsOneWidget);
      expect(find.text('Transaction 2'), findsOneWidget);
    });
    
    testWidgets('shows empty state when no transactions', (tester) async {
      // Arrange
      whenListen(
        mockBloc,
        Stream.fromIterable([TransactionLoaded([])]),
        initialState: TransactionLoaded([]),
      );
      
      // Act
      await tester.pumpWidget(createWidgetUnderTest());
      await pumpAndSettle(tester);
      
      // Assert
      expect(find.text('Belum ada transaksi'), findsOneWidget);
      expect(find.byIcon(Icons.add), findsOneWidget);
    });
    
    testWidgets('navigates to add transaction on FAB tap', (tester) async {
      // Arrange
      final transactions = TestData.createTransactionList();
      whenListen(
        mockBloc,
        Stream.fromIterable([TransactionLoaded(transactions)]),
        initialState: TransactionLoaded(transactions),
      );
      
      // Act
      await tester.pumpWidget(createWidgetUnderTest());
      await pumpAndSettle(tester);
      await tester.tapAndSettle(find.byType(FloatingActionButton));
      
      // Assert - verifikasi navigasi (perlu setup route observer untuk test lengkap)
      // Di sini kita cek apakah event ditambahkan ke bloc
      verify(() => mockBloc.add(const NavigateToAddTransaction())).called(1);
    });
  });
}
```

---

## 6. Widget Test: Reusable Component

```dart
// test/widget/widgets/transaction_card_test.dart
import 'package:flutter_test/flutter_test.dart';
import 'package:finance_tracker/presentation/widgets/transaction_card.dart';
import 'package:finance_tracker/models/transaction.dart';
import '../../helpers/mock_data.dart';
import '../../helpers/test_helpers.dart';

void main() {
  configureTestEnvironment();
  
  group('TransactionCard', () {
    testWidgets('displays transaction info correctly', (tester) async {
      // Arrange
      final transaction = TestData.createTransaction(
        title: 'Makan Siang',
        amount: 45000,
        type: TransactionType.expense,
        categoryId: 'food',
      );
      
      // Act
      await tester.pumpWidget(
        MaterialApp(
          home: Scaffold(
            body: TransactionCard(transaction: transaction),
          ),
        ),
      );
      await pumpAndSettle(tester);
      
      // Assert
      expect(find.text('Makan Siang'), findsOneWidget);
      expect(find.text('-Rp45.000'), findsOneWidget); // Format expense
      expect(find.byIcon(Icons.restaurant), findsOneWidget); // Category icon
    });
    
    testWidgets('shows income with positive sign and green color', (tester) async {
      // Arrange
      final transaction = TestData.createTransaction(
        title: 'Gaji Bulanan',
        amount: 5000000,
        type: TransactionType.income,
        categoryId: 'salary',
      );
      
      // Act
      await tester.pumpWidget(
        MaterialApp(
          home: Scaffold(
            body: TransactionCard(transaction: transaction),
          ),
        ),
      );
      await pumpAndSettle(tester);
      
      // Assert
      expect(find.text('+Rp5.000.000'), findsOneWidget);
      // Verifikasi warna (perlu akses ke widget tree)
      final textFinder = find.text('+Rp5.000.000');
      final textWidget = tester.widget<Text>(textFinder);
      expect(textWidget.style?.color, equals(Colors.green));
    });
    
    testWidgets('calls onTap when tapped', (tester) async {
      // Arrange
      var tapped = false;
      final transaction = TestData.createTransaction();
      
      // Act
      await tester.pumpWidget(
        MaterialApp(
          home: Scaffold(
            body: TransactionCard(
              transaction: transaction,
              onTap: () => tapped = true,
            ),
          ),
        ),
      );
      await pumpAndSettle(tester);
      
      await tester.tapAndSettle(find.byType(TransactionCard));
      
      // Assert
      expect(tapped, isTrue);
    });
  });
}
```

---

## 7. Integration Test: Full App Flow

```dart
// integration_test/app_flow_test.dart
import 'package:flutter_test/flutter_test.dart';
import 'package:integration_test/integration_test.dart';
import 'package:finance_tracker/main.dart' as app;

void main() {
  IntegrationTestWidgetsFlutterBinding.ensureInitialized();
  
  group('App Flow Integration Tests', () {
    testWidgets('complete transaction flow: add -> list -> detail -> delete', (tester) async {
      // Start app
      app.main();
      await tester.pumpAndSettle(const Duration(seconds: 10));
      
      // Verify home screen loads
      expect(find.text('Finance Tracker'), findsOneWidget);
      expect(find.byType(FloatingActionButton), findsOneWidget);
      
      // Tap FAB to add transaction
      await tester.tap(find.byType(FloatingActionButton));
      await tester.pumpAndSettle();
      
      // Fill form
      await tester.enterText(find.byKey(const Key('title_field')), 'Test Integration');
      await tester.enterText(find.byKey(const Key('amount_field')), '150000');
      await tester.tap(find.byKey(const Key('category_dropdown')));
      await tester.pumpAndSettle();
      await tester.tap(find.text('Makanan').last);
      await tester.pumpAndSettle();
      
      // Save
      await tester.tap(find.byKey(const Key('save_button')));
      await tester.pumpAndSettle(const Duration(seconds: 5));
      
      // Verify back on home with new transaction
      expect(find.text('Test Integration'), findsOneWidget);
      expect(find.text('-Rp150.000'), findsOneWidget);
      
      // Tap transaction to view detail
      await tester.tap(find.text('Test Integration'));
      await tester.pumpAndSettle();
      
      expect(find.text('Detail Transaksi'), findsOneWidget);
      expect(find.text('Test Integration'), findsOneWidget);
      
      // Delete transaction
      await tester.tap(find.byIcon(Icons.delete));
      await tester.pumpAndSettle();
      await tester.tap(find.text('Hapus').last); // Confirm dialog
      await tester.pumpAndSettle(const Duration(seconds: 3));
      
      // Verify deleted
      expect(find.text('Test Integration'), findsNothing);
    });
    
    testWidgets('navigation drawer works correctly', (tester) async {
      app.main();
      await tester.pumpAndSettle(const Duration(seconds: 10));
      
      // Open drawer
      await tester.tap(find.byIcon(Icons.menu));
      await tester.pumpAndSettle();
      
      // Verify drawer items
      expect(find.text('Dashboard'), findsOneWidget);
      expect(find.text('Laporan'), findsOneWidget);
      expect(find.text('Pengaturan'), findsOneWidget);
      
      // Navigate to reports
      await tester.tap(find.text('Laporan'));
      await tester.pumpAndSettle();
      
      expect(find.text('Laporan Keuangan'), findsOneWidget);
    });
  });
}
```

---

## 8. GitHub Actions CI/CD Workflow

```yaml
# .github/workflows/ci.yml
name: CI/CD Pipeline

on:
  push:
    branches: [master, develop]
  pull_request:
    branches: [master]

env:
  FLUTTER_VERSION: '3.24.0'
  JAVA_VERSION: '17'

jobs:
  # ===========================================
  # STAGE 1: CODE QUALITY & STATIC ANALYSIS
  # ===========================================
  analyze:
    name: Analyze & Format
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      
      - name: Setup Flutter
        uses: subosito/flutter-action@v2
        with:
          flutter-version: ${{ env.FLUTTER_VERSION }}
          channel: stable
      
      - name: Get dependencies
        run: flutter pub get
      
      - name: Check formatting
        run: dart format --output=none --set-exit-if-changed .
      
      - name: Run static analysis
        run: flutter analyze --no-fatal-infos
      
      - name: Check for unused code
        run: dart run dart_code_metrics:metrics check-unused-code lib test

  # ===========================================
  # STAGE 2: UNIT & WIDGET TESTS
  # ===========================================
  test:
    name: Unit & Widget Tests
    runs-on: ubuntu-latest
    needs: analyze
    steps:
      - uses: actions/checkout@v4
      
      - name: Setup Flutter
        uses: subosito/flutter-action@v2
        with:
          flutter-version: ${{ env.FLUTTER_VERSION }}
          channel: stable
      
      - name: Get dependencies
        run: flutter pub get
      
      - name: Generate mocks (jika pakai build_runner)
        run: dart run build_runner build --delete-conflicting-outputs
      
      - name: Run unit tests
        run: flutter test test/unit --coverage --reporter=github
      
      - name: Run widget tests
        run: flutter test test/widget --coverage --reporter=github
      
      - name: Combine coverage
        run: |
          lcov --add-tracefile coverage/lcov.info \
            --add-tracefile coverage/lcov.info \
            --output-file coverage/combined.info
      
      - name: Upload coverage to Codecov
        uses: codecov/codecov-action@v4
        with:
          files: ./coverage/combined.info
          flags: unittests
          fail_ci_if_error: false
      
      - name: Check coverage threshold
        run: |
          COVERAGE=$(lcov --summary coverage/combined.info 2>/dev/null | \
            grep 'lines' | sed 's/.*: \([0-9.]*\)%.*/\1/')
          echo "Coverage: $COVERAGE%"
          if (( $(echo "$COVERAGE < 80" | bc -l) )); then
            echo "Coverage below 80%!"
            exit 1
          fi

  # ===========================================
  # STAGE 3: INTEGRATION TESTS (PR only)
  # ===========================================
  integration-test:
    name: Integration Tests
    runs-on: macos-latest  # Butuh macOS untuk iOS simulator
    needs: test
    if: github.event_name == 'pull_request'
    timeout-minutes: 30
    steps:
      - uses: actions/checkout@v4
      
      - name: Setup Flutter
        uses: subosito/flutter-action@v2
        with:
          flutter-version: ${{ env.FLUTTER_VERSION }}
          channel: stable
      
      - name: Setup Java
        uses: actions/setup-java@v4
        with:
          distribution: 'temurin'
          java-version: ${{ env.JAVA_VERSION }}
      
      - name: Get dependencies
        run: flutter pub get
      
      - name: Start iOS Simulator
        run: |
          xcrun simctl boot "iPhone 15"
          xcrun simctl list devices
      
      - name: Run integration tests (iOS)
        run: |
          flutter test integration_test/app_flow_test.dart \
            -d "iPhone 15" \
            --timeout=5m
      
      - name: Upload test artifacts on failure
        if: failure()
        uses: actions/upload-artifact@v4
        with:
          name: integration-test-failure
          path: |
            integration_test/**/failure_*.png
            integration_test/**/test_output_*.json

  # ===========================================
  # STAGE 4: BUILD ARTIFACTS
  # ===========================================
  build-android:
    name: Build Android (APK & AAB)
    runs-on: ubuntu-latest
    needs: test
    if: github.event_name == 'push' && github.ref == 'refs/heads/master'
    steps:
      - uses: actions/checkout@v4
      
      - name: Setup Flutter
        uses: subosito/flutter-action@v2
        with:
          flutter-version: ${{ env.FLUTTER_VERSION }}
          channel: stable
      
      - name: Setup Java
        uses: actions/setup-java@v4
        with:
          distribution: 'temurin'
          java-version: ${{ env.JAVA_VERSION }}
      
      - name: Get dependencies
        run: flutter pub get
      
      - name: Build APK (debug)
        run: flutter build apk --debug
      
      - name: Build AAB (release)
        run: flutter build appbundle --release
      
      - name: Upload APK artifact
        uses: actions/upload-artifact@v4
        with:
          name: app-debug-apk
          path: build/app/outputs/flutter-apk/app-debug.apk
      
      - name: Upload AAB artifact
        uses: actions/upload-artifact@v4
        with:
          name: app-release-aab
          path: build/app/outputs/bundle/release/app-release.aab

  build-ios:
    name: Build iOS (Archive)
    runs-on: macos-latest
    needs: test
    if: github.event_name == 'push' && github.ref == 'refs/heads/master'
    steps:
      - uses: actions/checkout@v4
      
      - name: Setup Flutter
        uses: subosito/flutter-action@v2
        with:
          flutter-version: ${{ env.FLUTTER_VERSION }}
          channel: stable
      
      - name: Setup CocoaPods
        run: |
          sudo gem install cocoapods
          cd ios && pod install
      
      - name: Get dependencies
        run: flutter pub get
      
      - name: Build iOS (release)
        run: flutter build ios --release --no-codesign
      
      - name: Create IPA (unsigned)
        run: |
          mkdir -p build/ios/ipa
          xcrun xcodebuild -exportArchive \
            -archivePath build/ios/archive/Runner.xcarchive \
            -exportPath build/ios/ipa \
            -exportOptionsPlist ios/ExportOptions.plist
      
      - name: Upload IPA artifact
        uses: actions/upload-artifact@v4
        with:
          name: app-unsigned-ipa
          path: build/ios/ipa/Runner.ipa

  # ===========================================
  # STAGE 5: DEPLOY TO PLAY STORE (Manual trigger)
  # ===========================================
  deploy-playstore:
    name: Deploy to Play Store
    runs-on: ubuntu-latest
    needs: build-android
    if: github.event_name == 'workflow_dispatch'
    environment: production
    steps:
      - name: Download AAB
        uses: actions/download-artifact@v4
        with:
          name: app-release-aab
          path: build/
      
      - name: Deploy to Play Store Internal Testing
        uses: r0adkll/upload-google-play@v1
        with:
          serviceAccountJsonPlainText: ${{ secrets.PLAY_STORE_SERVICE_ACCOUNT }}
          packageName: com.ahsai.financetracker
          releaseFiles: build/app-release.aab
          track: internal
          status: completed
      
      - name: Notify Telegram
        run: |
          curl -X POST "https://api.telegram.org/bot${{ secrets.TELEGRAM_BOT_TOKEN }}/sendMessage" \
            -d chat_id="${{ secrets.TELEGRAM_CHAT_ID }}" \
            -d text="🚀 Finance Tracker deployed to Play Store Internal Testing!"

  # ===========================================
  # STAGE 6: DEPLOY TO TESTFLIGHT (Manual trigger)
  # ===========================================
  deploy-testflight:
    name: Deploy to TestFlight
    runs-on: macos-latest
    needs: build-ios
    if: github.event_name == 'workflow_dispatch'
    environment: production
    steps:
      - name: Download IPA
        uses: actions/download-artifact@v4
        with:
          name: app-unsigned-ipa
          path: build/
      
      - name: Sign and Upload to TestFlight
        uses: apple-actions/upload-testflight-build@v1
        with:
          app-path: build/Runner.ipa
          issuer-id: ${{ secrets.APP_STORE_CONNECT_ISSUER_ID }}
          api-key-id: ${{ secrets.APP_STORE_CONNECT_API_KEY_ID }}
          api-private-key: ${{ secrets.APP_STORE_CONNECT_PRIVATE_KEY }}
      
      - name: Notify Telegram
        run: |
          curl -X POST "https://api.telegram.org/bot${{ secrets.TELEGRAM_BOT_TOKEN }}/sendMessage" \
            -d chat_id="${{ secrets.TELEGRAM_CHAT_ID }}" \
            -d text="🚀 Finance Tracker uploaded to TestFlight!"
```

---

## 9. Coverage Configuration

```yaml
# coverage_options.yaml (di root project)
coverage:
  exclude:
    - '**/*.g.dart'
    - '**/*.freezed.dart'
    - '**/main.dart'
    - '**/generated/**'
    - '**/*.config.dart'
  thresholds:
    global:
      lines: 80
      functions: 80
      branches: 70
    per_file:
      lines: 50
```

```bash
# Script untuk generate coverage report yang rapi
# scripts/coverage_report.sh
#!/bin/bash
flutter test --coverage
genhtml coverage/lcov.info -o coverage/html
echo "Coverage report: coverage/html/index.html"
```

---

## 10. Best Practices Checklist

| Kategori | Checklist |
|----------|-----------|
| **Unit Test** | ✅ Test pure functions, models, services<br>✅ Mock dependencies dengan mocktail<br>✅ Test edge cases: empty, null, error<br>✅ Target coverage >80% |
| **Widget Test** | ✅ Test UI states: loading, success, error, empty<br>✅ Test user interactions: tap, scroll, input<br>✅ Test accessibility semantics<br>✅ PumpAndSettle setelah async actions |
| **Integration Test** | ✅ Test critical user flows only<br>✅ Run di device/emulator asli<br>✅ Tag tests: `@Tag('critical')` untuk filter<br>✅ Cleanup state antar test |
| **CI/CD** | ✅ Fail fast: analyze → unit → widget → integration<br>✅ Cache dependencies antar job<br>✅ Parallel jobs untuk speed<br>✅ Artifact upload untuk debugging<br>✅ Separate deploy jobs (manual trigger) |
| **Maintenance** | ✅ Update Flutter version di workflow tiap release stabil<br>✅ Review coverage report mingguan<br>✅ Refactor flaky tests segera<br>✅ Document test conventions di README |

---

## 11. Menjalankan Test Secara Lokal

```bash
# Semua test dengan coverage
flutter test --coverage

# Hanya unit test
flutter test test/unit

# Hanya widget test  
flutter test test/widget

# Hanya integration test (butuh device)
flutter test integration_test/app_flow_test.dart -d <device_id>

# Watch mode untuk development
flutter test --watch

# Generate HTML coverage report
genhtml coverage/lcov.info -o coverage/html
open coverage/html/index.html  # macOS
# xdg-open coverage/html/index.html  # Linux
```

---

## Kesimpulan

Strategi testing yang baik **bukan tentang quantity tapi quality**:
1. **Unit test** untuk logika bisnis kompleks (repository, service, model)
2. **Widget test** untuk komponen UI kritis dan state management
3. **Integration test** hanya untuk *happy path* utama aplikasi
4. **CI/CD** mengotomatisasi semuanya dengan fail-fast pipeline

Dengan setup di atas, setiap PR akan diverifikasi otomatis, dan deploy ke store jadi one-click. **Investasi testing di awal = hemat waktu debugging di production.**

---

**Coba sendiri!** Clone repo, jalankan `flutter test --coverage`, dan lihat coverage report HTML. Share ke sosial media dan tag **@ahsai001**!