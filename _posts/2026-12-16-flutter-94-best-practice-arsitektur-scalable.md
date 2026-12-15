---
layout: post
title: "Flutter #94: Best Practice Arsitektur Scalable untuk Tim Besar"
date: 2026-12-16 07:00:00 +0700
categories: [flutter]
tags: [flutter, dart, tutorial, indonesia, architecture, best-practice]
---

Setelah menyelesaikan seri 90 hari dan project-project besar seperti E-Commerce, Chat App, Finance Tracker, Social Media, dan Full-Stack App, saatnya kita bahas **best practice arsitektur scalable** yang benar-benar dipakai di tim production skala enterprise. Ini bukan teori doang — ini pola yang udah terbukti work di project besar dengan tim 10+ developer.

---

## Kenapa Butuh Arsitektur Scalable?

Kalo project kecil (1-2 dev, <20 screen), struktur folder simple `lib/screens`, `lib/widgets`, `lib/models` cukup. Tapi kalo project gede dengan tim banyak, requirements berubah cepet, dan butuh maintainability jangka panjang — **arsitektur jadi critical**.

Masalah tanpa arsitektur yang jelas:
- **Spaghetti code**: logic bisnis nyebar di mana-mana (UI, controller, service)
- **Testing susah**: sulit mock dependency, UI terikat erat dengan logic
- **Merge conflict terus**: semua dev edit file yang sama
- **Onboarding lama**: dev baru butuh bulan buat paham codebase
- **Tech debt numpuk**: fitur baru makin sulit ditambahin tanpa ngerusak yang lama

---

## Pola Arsitektur yang Recommended: Clean Architecture + Feature-First

Kombinasi **Clean Architecture** (layer separation) + **Feature-First** (organisasi per fitur) adalah sweet spot untuk Flutter enterprise.

### Layer Structure (Clean Architecture)

```
lib/
├── core/                    # Shared kernel - dipakai semua feature
│   ├── constants/           # App-wide constants
│   ├── errors/              # Failure classes, exceptions
│   ├── network/             # Dio/HTTP client config, interceptors
│   ├── storage/             # SharedPreferences, secure storage wrapper
│   ├── theme/               # ThemeData, color schemes, text styles
│   ├── utils/               # Helpers, extensions, formatters
│   └── widgets/             # Shared UI components (Button, Input, Loader)
│
├── features/                # Feature-first organization
│   ├── auth/
│   │   ├── data/
│   │   │   ├── datasources/     # Remote (API) & Local (Cache) datasources
│   │   │   ├── models/          # DTOs (Data Transfer Objects)
│   │   │   └── repositories/    # Repository implementations
│   │   ├── domain/
│   │   │   ├── entities/        # Pure Dart business objects
│   │   │   ├── repositories/    # Repository contracts (abstract)
│   │   │   └── usecases/        # Single-responsibility business logic
│   │   └── presentation/
│   │       ├── bloc/            # State management (BLoC/Cubit)
│   │       ├── pages/           # Screens/Pages
│   │       └── widgets/         # Feature-specific widgets
│   │
│   ├── product/
│   ├── cart/
│   ├── checkout/
│   └── profile/
│
├── injection_container.dart   # Dependency injection setup (get_it)
└── main.dart                  # App entry point
```

### Prinsip Utama: Dependency Rule

```
Presentation → Domain ← Data
     ↑              ↑
     └──────────────┘
        (Dependency Inversion)
```

- **Domain** tidak tahu keberadaan Data & Presentation
- **Data** implement kontrak dari Domain
- **Presentation** pake UseCase dari Domain

Ini memastikan business logic (Domain) **testable, reusable, dan independent** dari framework.

---

## Contoh Implementasi: Feature Auth

### 1. Domain Layer (Pure Dart, Zero Flutter Dependency)

```dart
// lib/features/auth/domain/entities/user.dart
class User {
  final String id;
  final String email;
  final String name;
  final String? avatarUrl;
  final DateTime createdAt;

  const User({
    required this.id,
    required this.email,
    required this.name,
    this.avatarUrl,
    required this.createdAt,
  });

  User copyWith({
    String? id,
    String? email,
    String? name,
    String? avatarUrl,
    DateTime? createdAt,
  }) => User(
    id: id ?? this.id,
    email: email ?? this.email,
    name: name ?? this.name,
    avatarUrl: avatarUrl ?? this.avatarUrl,
    createdAt: createdAt ?? this.createdAt,
  );
}
```

```dart
// lib/features/auth/domain/repositories/auth_repository.dart
abstract class AuthRepository {
  Future<Either<Failure, User>> login(String email, String password);
  Future<Either<Failure, User>> register(String email, String password, String name);
  Future<Either<Failure, void>> logout();
  Future<Either<Failure, User?>> getCurrentUser();
  Future<Either<Failure, void>> refreshToken();
}
```

```dart
// lib/features/auth/domain/usecases/login_usecase.dart
class LoginUseCase implements UseCase<User, LoginParams> {
  final AuthRepository repository;

  LoginUseCase(this.repository);

  @override
  Future<Either<Failure, User>> call(LoginParams params) async {
    return await repository.login(params.email, params.password);
  }
}

class LoginParams {
  final String email;
  final String password;
  LoginParams({required this.email, required this.password});
}
```

### 2. Data Layer (Implementation)

```dart
// lib/features/auth/data/models/user_model.dart
class UserModel extends User {
  const UserModel({
    required super.id,
    required super.email,
    required super.name,
    super.avatarUrl,
    required super.createdAt,
  });

  factory UserModel.fromJson(Map<String, dynamic> json) => UserModel(
    id: json['id'] as String,
    email: json['email'] as String,
    name: json['name'] as String,
    avatarUrl: json['avatar_url'] as String?,
    createdAt: DateTime.parse(json['created_at'] as String),
  );

  Map<String, dynamic> toJson() => {
    'id': id,
    'email': email,
    'name': name,
    'avatar_url': avatarUrl,
    'created_at': createdAt.toIso8601String(),
  };
}
```

```dart
// lib/features/auth/data/datasources/auth_remote_datasource.dart
abstract class AuthRemoteDataSource {
  Future<UserModel> login(String email, String password);
  Future<UserModel> register(String email, String password, String name);
  Future<void> logout();
  Future<UserModel?> getCurrentUser();
}

class AuthRemoteDataSourceImpl implements AuthRemoteDataSource {
  final Dio dio;
  const AuthRemoteDataSourceImpl(this.dio);

  @override
  Future<UserModel> login(String email, String password) async {
    final response = await dio.post('/auth/login', data: {'email': email, 'password': password});
    return UserModel.fromJson(response.data['user']);
  }

  @override
  Future<UserModel> register(String email, String password, String name) async {
    final response = await dio.post('/auth/register', data: {'email': email, 'password': password, 'name': name});
    return UserModel.fromJson(response.data['user']);
  }

  @override
  Future<void> logout() async {
    await dio.post('/auth/logout');
  }

  @override
  Future<UserModel?> getCurrentUser() async {
    try {
      final response = await dio.get('/auth/me');
      return UserModel.fromJson(response.data['user']);
    } on DioException catch (e) {
      if (e.response?.statusCode == 401) return null;
      rethrow;
    }
  }
}
```

```dart
// lib/features/auth/data/repositories/auth_repository_impl.dart
class AuthRepositoryImpl implements AuthRepository {
  final AuthRemoteDataSource remoteDataSource;
  final AuthLocalDataSource localDataSource;
  final NetworkInfo networkInfo;

  AuthRepositoryImpl({
    required this.remoteDataSource,
    required this.localDataSource,
    required this.networkInfo,
  });

  @override
  Future<Either<Failure, User>> login(String email, String password) async {
    if (!await networkInfo.isConnected) {
      return Left(NetworkFailure());
    }

    try {
      final user = await remoteDataSource.login(email, password);
      await localDataSource.cacheUser(user);
      return Right(user);
    } on ServerException catch (e) {
      return Left(ServerFailure(e.message));
    } on CacheException {
      return Left(CacheFailure());
    }
  }

  @override
  Future<Either<Failure, User?>> getCurrentUser() async {
    try {
      final localUser = await localDataSource.getCachedUser();
      if (await networkInfo.isConnected) {
        final remoteUser = await remoteDataSource.getCurrentUser();
        if (remoteUser != null) {
          await localDataSource.cacheUser(remoteUser);
          return Right(remoteUser);
        }
      }
      return Right(localUser);
    } on CacheException {
      return Left(CacheFailure());
    }
  }

  // ... implement register, logout, refreshToken
}
```

### 3. Presentation Layer (BLoC)

```dart
// lib/features/auth/presentation/bloc/auth_bloc.dart
@freezed
class AuthState with _$AuthState {
  const factory AuthState.initial() = _Initial;
  const factory AuthState.loading() = _Loading;
  const factory AuthState.authenticated(User user) = _Authenticated;
  const factory AuthState.unauthenticated() = _Unauthenticated;
  const factory AuthState.error(String message) = _Error;
}

@freezed
class AuthEvent with _$AuthEvent {
  const factory AuthEvent.login(String email, String password) = _Login;
  const factory AuthEvent.register(String email, String password, String name) = _Register;
  const factory AuthEvent.logout() = _Logout;
  const factory AuthEvent.checkAuthStatus() = _CheckAuthStatus;
}

class AuthBloc extends Bloc<AuthEvent, AuthState> {
  final LoginUseCase loginUseCase;
  final RegisterUseCase registerUseCase;
  final LogoutUseCase logoutUseCase;
  final GetCurrentUserUseCase getCurrentUserUseCase;

  AuthBloc({
    required this.loginUseCase,
    required this.registerUseCase,
    required this.logoutUseCase,
    required this.getCurrentUserUseCase,
  }) : super(const AuthState.initial()) {
    on<_Login>(_onLogin);
    on<_Register>(_onRegister);
    on<_Logout>(_onLogout);
    on<_CheckAuthStatus>(_onCheckAuthStatus);
  }

  Future<void> _onLogin(_Login event, Emitter<AuthState> emit) async {
    emit(const AuthState.loading());
    final result = await loginUseCase(LoginParams(email: event.email, password: event.password));
    result.fold(
      (failure) => emit(AuthState.error(failure.message)),
      (user) => emit(AuthState.authenticated(user)),
    );
  }

  Future<void> _onCheckAuthStatus(_CheckAuthStatus event, Emitter<AuthState> emit) async {
    emit(const AuthState.loading());
    final result = await getCurrentUserUseCase(NoParams());
    result.fold(
      (failure) => emit(const AuthState.unauthenticated()),
      (user) => user != null ? emit(AuthState.authenticated(user)) : emit(const AuthState.unauthenticated()),
    );
  }

  // ... _onRegister, _onLogout
}
```

---

## Dependency Injection Setup

```dart
// lib/injection_container.dart
final sl = GetIt.instance;

Future<void> initDependencies() async {
  // Core
  sl.registerLazySingleton<NetworkInfo>(() => NetworkInfoImpl(Connectivity()));
  sl.registerLazySingleton<Dio>(() => _createDio());
  sl.registerLazySingleton<SharedPreferences>(() => SharedPreferences.getInstance());

  // Features - Auth
  _initAuthFeature();

  // Features - Product, Cart, dll...
}

void _initAuthFeature() {
  // Data sources
  sl.registerLazySingleton<AuthRemoteDataSource>(() => AuthRemoteDataSourceImpl(sl()));
  sl.registerLazySingleton<AuthLocalDataSource>(() => AuthLocalDataSourceImpl(sl()));

  // Repository
  sl.registerLazySingleton<AuthRepository>(() => AuthRepositoryImpl(
    remoteDataSource: sl(),
    localDataSource: sl(),
    networkInfo: sl(),
  ));

  // Use cases
  sl.registerLazySingleton(() => LoginUseCase(sl()));
  sl.registerLazySingleton(() => RegisterUseCase(sl()));
  sl.registerLazySingleton(() => LogoutUseCase(sl()));
  sl.registerLazySingleton(() => GetCurrentUserUseCase(sl()));

  // BLoC
  sl.registerFactory(() => AuthBloc(
    loginUseCase: sl(),
    registerUseCase: sl(),
    logoutUseCase: sl(),
    getCurrentUserUseCase: sl(),
  ));
}

Dio _createDio() {
  final dio = Dio(BaseOptions(
    baseUrl: 'https://api.yourapp.com/v1',
    connectTimeout: const Duration(seconds: 30),
    receiveTimeout: const Duration(seconds: 30),
  ));

  dio.interceptors.addAll([
    LogInterceptor(requestBody: true, responseBody: true),
    AuthInterceptor(sl()), // Auto attach token, handle refresh
  ]);

  return dio;
}
```

---

## Testing Strategy per Layer

### Domain (Unit Test - Paling Mudah & Cepat)

```dart
// test/features/auth/domain/usecases/login_usecase_test.dart
void main() {
  late LoginUseCase useCase;
  late MockAuthRepository mockRepository;

  setUp(() {
    mockRepository = MockAuthRepository();
    useCase = LoginUseCase(mockRepository);
  });

  const tEmail = 'test@example.com';
  const tPassword = 'password123';
  final tUser = User(id: '1', email: tEmail, name: 'Test', createdAt: DateTime.now());

  test('should return User when login successful', () async {
    when(mockRepository.login(tEmail, tPassword)).thenAnswer((_) async => Right(tUser));

    final result = await useCase(LoginParams(email: tEmail, password: tPassword));

    expect(result, Right(tUser));
    verify(mockRepository.login(tEmail, tPassword));
    verifyNoMoreInteractions(mockRepository);
  });

  test('should return Failure when login fails', () async {
    when(mockRepository.login(tEmail, tPassword)).thenAnswer((_) async => Left(ServerFailure('Invalid credentials')));

    final result = await useCase(LoginParams(email: tEmail, password: tPassword));

    expect(result, Left(ServerFailure('Invalid credentials')));
  });
}
```

### Data (Unit Test dengan Mock)

```dart
// test/features/auth/data/repositories/auth_repository_impl_test.dart
void main() {
  late AuthRepositoryImpl repository;
  late MockAuthRemoteDataSource mockRemote;
  late MockAuthLocalDataSource mockLocal;
  late MockNetworkInfo mockNetwork;

  setUp(() {
    mockRemote = MockAuthRemoteDataSource();
    mockLocal = MockAuthLocalDataSource();
    mockNetwork = MockNetworkInfo();
    repository = AuthRepositoryImpl(
      remoteDataSource: mockRemote,
      localDataSource: mockLocal,
      networkInfo: mockNetwork,
    );
  });

  // Test online success, offline failure, cache fallback, etc.
}
```

### Presentation (Bloc Test)

```dart
// test/features/auth/presentation/bloc/auth_bloc_test.dart
void main() {
  late AuthBloc bloc;
  late MockLoginUseCase mockLoginUseCase;

  setUp(() {
    mockLoginUseCase = MockLoginUseCase();
    bloc = AuthBloc(loginUseCase: mockLoginUseCase, ...);
  });

  blocTest<AuthBloc, AuthState>(
    'emits [loading, authenticated] when login succeeds',
    build: () {
      when(mockLoginUseCase(any())).thenAnswer((_) async => Right(tUser));
      return bloc;
    },
    act: (bloc) => bloc.add(AuthEvent.login('test@test.com', 'password')),
    expect: () => [const AuthState.loading(), AuthState.authenticated(tUser)],
  );
}
```

---

## Konfigurasi CI/CD untuk Arsitektur Ini

```yaml
# .github/workflows/ci.yml
name: CI

on: [push, pull_request]

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: subosito/flutter-action@v2
        with:
          flutter-version: '3.24.0'
      - run: flutter pub get
      - run: flutter analyze --no-fatal-infos
      - run: flutter test --coverage --reporter=github
      - uses: codecov/codecov-action@v3
        with:
          token: ${{ secrets.CODECOV_TOKEN }}
          files: ./coverage/lcov.info
```

---

## Keuntungan Pendekatan Ini untuk Tim Besar

| Aspek | Before (Flat) | After (Clean + Feature-First) |
|-------|---------------|-------------------------------|
| **Parallel Dev** | Conflict terus di file sama | Tim beda feature = beda folder, minimal conflict |
| **Testing** | Sulit mock, integration test only | Unit test domain 100% coverage, blazing fast |
| **Onboarding** | 1-2 bulan paham codebase | 1-2 minggu paham 1 feature end-to-end |
| **Refactor** | Takut ngerusak tempat lain | Refactor 1 feature tanpa sentuh yang lain |
| **Reuse** | Copy-paste logic | UseCase dipakai di BLoC, CLI tool, background task |
| **Code Review** | Review 500+ lines PR | Review per feature kecil, focused |

---

## Tips Tambahan untuk Enterprise

1. **Code Generation**: Pake `freezed` untuk state/entity, `json_serializable` untuk model, `build_runner` untuk generate. Kurangi boilerplate, kurangi bug manual.

2. **Lint Rules**: Pasang `very_good_analysis` atau custom `analysis_options.yaml` yang strict. Enforce lewat CI.

3. **Feature Flags**: Untuk rollout gradual, wrap feature baru di `FeatureFlag` widget yang cek config remote.

4. **Modularisasi Lanjutan**: Kalo project *sangat* gede, pecah jadi **Flutter packages** terpisah (melos monorepo):
   ```
   packages/
   ├── core/
   ├── features_auth/
   ├── features_product/
   └── app/          # Main app yang depend ke packages di atas
   ```

5. **Documentation**: Setiap feature wajib punya `README.md` di folder feature-nya: arsitektur singkat, API contract, cara test, known issues.

---

## Kesimpulan

Clean Architecture + Feature-First bukan silver bullet, tapi **foundation yang solid** untuk project skala enterprise. Investasi awal setup struktur folder, DI, dan test infrastructure bakal **bayar mahal di kemudian hari** pas project gede, tim berkembang, dan deadline ketat.

Mulai dari **feature paling critical** (biasanya Auth), implement pattern ini, lalu replikasi ke feature lain. Consistency > perfection.

---

**Coba sendiri!** Share ke sosial media dan tag **@ahsai001**