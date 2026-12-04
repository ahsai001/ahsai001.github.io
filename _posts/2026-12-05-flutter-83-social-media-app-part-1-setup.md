---
layout: post
title: "Flutter #83: Social Media App Part 1 - Setup & Architecture"
date: 2026-12-05 07:00:00 +0700
categories: [flutter]
tags: [flutter, dart, tutorial, indonesia]
---

Halo flutter developer! 👋 Kita memasuki fase terbaru dari seri 90 hari Flutter — **Project Phase: Social Media App (4 bagian)**. Setelah menyelesaikan E-Commerce App (4 bagian) dan Finance Tracker (4 bagian), sekarang giliran kita membangun aplikasi media sosial full-featured dari nol.

Di bagian pertama ini, kita akan menyiapkan **arsitektur modular**, **dependency injection**, **routing**, dan **theme** yang scalable. Kita akan pakai **Clean Architecture** dengan **Riverpod** sebagai state management (modern, type-safe, dan testable).

---

## 🎯 Apa yang Akan Dibangun?

Aplikasi media sosial dengan fitur:
- **Auth**: Login, Register, Forgot Password (Email/Password + Google Sign-In)
- **Feed**: Posting teks, gambar, video; Like, Comment, Share, Save
- **Profile**: User profile, followers/following, edit profile
- **Chat**: Real-time messaging (1-on-1 & Group) dengan WebSocket
- **Notification**: Push notification (FCM) + In-app notification center
- **Search**: Cari user, hashtag, post
- **Settings**: Dark mode, privacy, blocked users, logout

---

## 🏗️ Arsitektur Project

Kita pakai struktur **feature-first** dengan layer separation:

```
lib/
├── core/
│   ├── constants/          # App constants, API endpoints
│   ├── theme/              # ThemeData, ColorScheme, TextTheme
│   ├── router/             # GoRouter configuration
│   ├── di/                 # Dependency injection (riverpod providers)
│   ├── utils/              # Extensions, helpers, formatters
│   └── errors/             # Failure classes, exception handling
├── features/
│   ├── auth/
│   │   ├── data/
│   │   │   ├── datasources/   # Remote (FirebaseAuth) & Local (SharedPreferences)
│   │   │   ├── models/        # UserModel, AuthResponseModel
│   │   │   └── repositories/  # AuthRepositoryImpl
│   │   ├── domain/
│   │   │   ├── entities/      # User, AuthCredentials
│   │   │   ├── repositories/  # AuthRepository (abstract)
│   │   │   └── usecases/      # LoginUseCase, RegisterUseCase, LogoutUseCase
│   │   └── presentation/
│   │       ├── providers/     # Riverpod providers (AuthController, authState)
│   │       ├── pages/         # LoginPage, RegisterPage, ForgotPasswordPage
│   │       └── widgets/       # AuthForm, SocialLoginButtons
│   ├── feed/
│   ├── profile/
│   ├── chat/
│   ├── notification/
│   └── settings/
├── shared/
│   ├── widgets/            # Reusable UI components (Button, Input, Avatar, etc.)
│   ├── models/             # Shared models (Pagination, ApiResponse)
│   └── providers/          # Global providers (Connectivity, ThemeMode)
└── main.dart               # Entry point
```

---

## 📦 Dependencies (pubspec.yaml)

Tambahkan dependencies berikut:

```yaml
dependencies:
  flutter:
    sdk: flutter
  
  # State Management
  flutter_riverpod: ^2.5.1
  riverpod_annotation: ^2.3.5
  
  # Routing
  go_router: ^14.2.0
  
  # Firebase
  firebase_core: ^3.3.0
  firebase_auth: ^5.1.0
  cloud_firestore: ^5.2.0
  firebase_storage: ^12.1.0
  firebase_messaging: ^15.0.0
  
  # Local Storage
  shared_preferences: ^2.2.3
  hive: ^2.2.3
  hive_flutter: ^1.1.0
  
  # Network & Media
  dio: ^5.5.0
  cached_network_image: ^3.3.1
  image_picker: ^1.1.2
  video_player: ^2.8.0
  
  # UI/UX
  flutter_animate: ^4.5.0
  shimmer: ^3.0.0
  pull_to_refresh: ^2.0.0
  timeago: ^3.6.0
  intl: ^0.19.0
  
  # Utils
  freezed_annotation: ^2.4.4
  json_annotation: ^4.9.0
  equatable: ^2.0.5
  uuid: ^4.4.0
  logger: ^2.4.0

dev_dependencies:
  build_runner: ^2.4.9
  riverpod_generator: ^2.4.0
  freezed: ^2.5.2
  json_serializable: ^6.8.0
  very_good_analysis: ^6.0.0
```

Jalankan `flutter pub get` lalu `dart run build_runner build --delete-conflicting-outputs`.

---

## 🎨 Theme & Constants

### `lib/core/constants/app_constants.dart`

```dart
class AppConstants {
  static const String appName = 'SocialHub';
  static const String version = '1.0.0';
  
  // Firestore Collections
  static const String usersCollection = 'users';
  static const String postsCollection = 'posts';
  static const String commentsCollection = 'comments';
  static const String chatsCollection = 'chats';
  static const String messagesCollection = 'messages';
  static const String notificationsCollection = 'notifications';
  
  // Storage Paths
  static const String avatarsPath = 'avatars';
  static const String postsMediaPath = 'posts/media';
  static const String chatMediaPath = 'chats/media';
  
  // Pagination
  static const int defaultPageSize = 20;
  static const int maxMediaPerPost = 5;
  
  // Validation
  static const int minUsernameLength = 3;
  static const int maxUsernameLength = 30;
  static const int minBioLength = 0;
  static const int maxBioLength = 160;
}
```

### `lib/core/theme/app_theme.dart`

```dart
import 'package:flutter/material.dart';
import 'package:google_fonts/google_fonts.dart';

class AppTheme {
  static const Color primaryLight = Color(0xFF6366F1); // Indigo
  static const Color primaryDark = Color(0xFF818CF8);
  static const Color secondaryLight = Color(0xFFEC4899); // Pink
  static const Color secondaryDark = Color(0xFFF472B6);
  static const Color surfaceLight = Color(0xFFFFFFFF);
  static const Color surfaceDark = Color(0xFF1E1E2E);
  static const Color backgroundLight = Color(0xFFF8FAFC);
  static const Color backgroundDark = Color(0xFF0F172A);
  static const Color errorLight = Color(0xFFEF4444);
  static const Color errorDark = Color(0xFFF87171);
  
  static ThemeData lightTheme = ThemeData(
    useMaterial3: true,
    brightness: Brightness.light,
    colorScheme: const ColorScheme.light(
      primary: primaryLight,
      secondary: secondaryLight,
      surface: surfaceLight,
      background: backgroundLight,
      error: errorLight,
      onPrimary: Colors.white,
      onSecondary: Colors.white,
      onSurface: Color(0xFF1E293B),
      onBackground: Color(0xFF1E293B),
      onError: Colors.white,
    ),
    textTheme: GoogleFonts.interTextTheme().apply(
      bodyColor: const Color(0xFF1E293B),
      displayColor: const Color(0xFF1E293B),
    ),
    scaffoldBackgroundColor: backgroundLight,
    appBarTheme: const AppBarTheme(
      centerTitle: true,
      elevation: 0,
      scrolledUnderElevation: 1,
      backgroundColor: surfaceLight,
      foregroundColor: Color(0xFF1E293B),
      titleTextStyle: TextStyle(
        fontSize: 20,
        fontWeight: FontWeight.w600,
        color: Color(0xFF1E293B),
      ),
    ),
    elevatedButtonTheme: ElevatedButtonThemeData(
      style: ElevatedButton.styleFrom(
        elevation: 0,
        padding: const EdgeInsets.symmetric(vertical: 16, horizontal: 24),
        shape: RoundedRectangleBorder(borderRadius: BorderRadius.circular(12)),
        textStyle: const TextStyle(fontSize: 16, fontWeight: FontWeight.w600),
      ),
    ),
    inputDecorationTheme: InputDecorationTheme(
      filled: true,
      fillColor: const Color(0xFFF1F5F9),
      border: OutlineInputBorder(
        borderRadius: BorderRadius.circular(12),
        borderSide: BorderSide.none,
      ),
      enabledBorder: OutlineInputBorder(
        borderRadius: BorderRadius.circular(12),
        borderSide: BorderSide.none,
      ),
      focusedBorder: OutlineInputBorder(
        borderRadius: BorderRadius.circular(12),
        borderSide: const BorderSide(color: primaryLight, width: 2),
      ),
      errorBorder: OutlineInputBorder(
        borderRadius: BorderRadius.circular(12),
        borderSide: const BorderSide(color: errorLight, width: 1),
      ),
      contentPadding: const EdgeInsets.symmetric(horizontal: 16, vertical: 16),
      hintStyle: const TextStyle(color: Color(0xFF94A3B8)),
    ),
    bottomNavigationBarTheme: const BottomNavigationBarThemeData(
      selectedItemColor: primaryLight,
      unselectedItemColor: Color(0xFF94A3B8),
      type: BottomNavigationBarType.fixed,
      elevation: 8,
      backgroundColor: surfaceLight,
    ),
  );
  
  static ThemeData darkTheme = ThemeData(
    useMaterial3: true,
    brightness: Brightness.dark,
    colorScheme: const ColorScheme.dark(
      primary: primaryDark,
      secondary: secondaryDark,
      surface: surfaceDark,
      background: backgroundDark,
      error: errorDark,
      onPrimary: Colors.white,
      onSecondary: Colors.white,
      onSurface: Color(0xFFF8FAFC),
      onBackground: Color(0xFFF8FAFC),
      onError: Colors.white,
    ),
    textTheme: GoogleFonts.interTextTheme(ThemeData.dark().textTheme).apply(
      bodyColor: const Color(0xFFF8FAFC),
      displayColor: const Color(0xFFF8FAFC),
    ),
    scaffoldBackgroundColor: backgroundDark,
    appBarTheme: const AppBarTheme(
      centerTitle: true,
      elevation: 0,
      scrolledUnderElevation: 1,
      backgroundColor: surfaceDark,
      foregroundColor: Color(0xFFF8FAFC),
      titleTextStyle: TextStyle(
        fontSize: 20,
        fontWeight: FontWeight.w600,
        color: Color(0xFFF8FAFC),
      ),
    ),
    elevatedButtonTheme: ElevatedButtonThemeData(
      style: ElevatedButton.styleFrom(
        elevation: 0,
        padding: const EdgeInsets.symmetric(vertical: 16, horizontal: 24),
        shape: RoundedRectangleBorder(borderRadius: BorderRadius.circular(12)),
        textStyle: const TextStyle(fontSize: 16, fontWeight: FontWeight.w600),
      ),
    ),
    inputDecorationTheme: InputDecorationTheme(
      filled: true,
      fillColor: const Color(0xFF1E293B),
      border: OutlineInputBorder(
        borderRadius: BorderRadius.circular(12),
        borderSide: BorderSide.none,
      ),
      enabledBorder: OutlineInputBorder(
        borderRadius: BorderRadius.circular(12),
        borderSide: BorderSide.none,
      ),
      focusedBorder: OutlineInputBorder(
        borderRadius: BorderRadius.circular(12),
        borderSide: const BorderSide(color: primaryDark, width: 2),
      ),
      errorBorder: OutlineInputBorder(
        borderRadius: BorderRadius.circular(12),
        borderSide: const BorderSide(color: errorDark, width: 1),
      ),
      contentPadding: const EdgeInsets.symmetric(horizontal: 16, vertical: 16),
      hintStyle: const TextStyle(color: Color(0xFF64748B)),
    ),
    bottomNavigationBarTheme: const BottomNavigationBarThemeData(
      selectedItemColor: primaryDark,
      unselectedItemColor: Color(0xFF64748B),
      type: BottomNavigationBarType.fixed,
      elevation: 8,
      backgroundColor: surfaceDark,
    ),
  );
}
```

---

## 🔧 Dependency Injection dengan Riverpod

### `lib/core/di/providers.dart`

```dart
import 'package:riverpod_annotation/riverpod_annotation.dart';
import 'package:firebase_core/firebase_core.dart';
import 'package:firebase_auth/firebase_auth.dart';
import 'package:cloud_firestore/cloud_firestore.dart';
import 'package:firebase_storage/firebase_storage.dart';
import 'package:shared_preferences/shared_preferences.dart';
import 'package:hive_flutter/hive_flutter.dart';
import 'package:dio/dio.dart';

import '../../features/auth/data/datasources/auth_remote_datasource.dart';
import '../../features/auth/data/datasources/auth_local_datasource.dart';
import '../../features/auth/data/repositories/auth_repository_impl.dart';
import '../../features/auth/domain/repositories/auth_repository.dart';
import '../../features/auth/domain/usecases/login_usecase.dart';
import '../../features/auth/domain/usecases/register_usecase.dart';
import '../../features/auth/domain/usecases/logout_usecase.dart';
import '../../features/auth/domain/usecases/get_current_user_usecase.dart';
import '../../features/auth/presentation/providers/auth_controller.dart';

part 'providers.g.dart';

// Core Firebase
@riverpod
FirebaseAuth firebaseAuth(FirebaseAuthRef ref) => FirebaseAuth.instance;

@riverpod
FirebaseFirestore firestore(FirestoreRef ref) => FirebaseFirestore.instance;

@riverpod
FirebaseStorage firebaseStorage(FirebaseStorageRef ref) => FirebaseStorage.instance;

// Local Storage
@riverpod
Future<SharedPreferences> sharedPreferences(SharedPreferencesRef ref) async {
  return await SharedPreferences.getInstance();
}

@riverpod
Future<void> hiveInit(HiveInitRef ref) async {
  await Hive.initFlutter();
  await Hive.openBox('cache');
  await Hive.openBox('user_prefs');
}

// Network
@riverpod
Dio dio(DioRef ref) {
  final dio = Dio(BaseOptions(
    baseUrl: 'https://api.socialhub.example.com',
    connectTimeout: const Duration(seconds: 30),
    receiveTimeout: const Duration(seconds: 30),
    headers: {'Content-Type': 'application/json'},
  ));
  
  dio.interceptors.add(LogInterceptor(
    requestBody: true,
    responseBody: true,
    logPrint: (obj) => print('[DIO] $obj'),
  ));
  
  return dio;
}

// Auth Data Sources
@riverpod
AuthRemoteDataSource authRemoteDataSource(AuthRemoteDataSourceRef ref) {
  return AuthRemoteDataSourceImpl(
    firebaseAuth: ref.watch(firebaseAuthProvider),
    firestore: ref.watch(firestoreProvider),
    firebaseStorage: ref.watch(firebaseStorageProvider),
  );
}

@riverpod
AuthLocalDataSource authLocalDataSource(AuthLocalDataSourceRef ref) {
  return AuthLocalDataSourceImpl(
    sharedPreferences: ref.watch(sharedPreferencesProvider.future),
  );
}

// Auth Repository
@riverpod
AuthRepository authRepository(AuthRepositoryRef ref) {
  return AuthRepositoryImpl(
    remoteDataSource: ref.watch(authRemoteDataSourceProvider),
    localDataSource: ref.watch(authLocalDataSourceProvider),
  );
}

// Auth Use Cases
@riverpod
LoginUseCase loginUseCase(LoginUseCaseRef ref) {
  return LoginUseCase(ref.watch(authRepositoryProvider));
}

@riverpod
RegisterUseCase registerUseCase(RegisterUseCaseRef ref) {
  return RegisterUseCase(ref.watch(authRepositoryProvider));
}

@riverpod
LogoutUseCase logoutUseCase(LogoutUseCaseRef ref) {
  return LogoutUseCase(ref.watch(authRepositoryProvider));
}

@riverpod
GetCurrentUserUseCase getCurrentUserUseCase(GetCurrentUserUseCaseRef ref) {
  return GetCurrentUserUseCase(ref.watch(authRepositoryProvider));
}

// Auth Controller (Presentation)
@riverpod
AuthController authController(AuthControllerRef ref) {
  return AuthController(
    loginUseCase: ref.watch(loginUseCaseProvider),
    registerUseCase: ref.watch(registerUseCaseProvider),
    logoutUseCase: ref.watch(logoutUseCaseProvider),
    getCurrentUserUseCase: ref.watch(getCurrentUserUseCaseProvider),
  );
}

// Auth State Stream
@riverpod
Stream<User?> authStateChanges(AuthStateChangesRef ref) {
  return ref.watch(firebaseAuthProvider).authStateChanges();
}
```

---

## 🛣️ Routing dengan GoRouter

### `lib/core/router/app_router.dart`

```dart
import 'package:go_router/go_router.dart';
import 'package:riverpod_annotation/riverpod_annotation.dart';
import 'package:firebase_auth/firebase_auth.dart';

import '../../features/auth/presentation/pages/login_page.dart';
import '../../features/auth/presentation/pages/register_page.dart';
import '../../features/auth/presentation/pages/forgot_password_page.dart';
import '../../features/auth/presentation/pages/complete_profile_page.dart';
import '../../features/feed/presentation/pages/feed_page.dart';
import '../../features/profile/presentation/pages/profile_page.dart';
import '../../features/chat/presentation/pages/chat_list_page.dart';
import '../../features/chat/presentation/pages/chat_detail_page.dart';
import '../../features/notification/presentation/pages/notification_page.dart';
import '../../features/settings/presentation/pages/settings_page.dart';
import '../../shared/widgets/main_scaffold.dart';

part 'app_router.g.dart';

@riverpod
GoRouter appRouter(AppRouterRef ref) {
  final authState = ref.watch(authStateChangesProvider);
  
  return GoRouter(
    initialLocation: '/',
    debugLogDiagnostics: true,
    redirect: (context, state) {
      final isLoggedIn = authState.asData?.value != null;
      final isAuthRoute = state.matchedLocation.startsWith('/login') ||
                          state.matchedLocation.startsWith('/register') ||
                          state.matchedLocation.startsWith('/forgot-password');
      final isOnboardingRoute = state.matchedLocation.startsWith('/complete-profile');
      
      // Belum login & akses route protected -> redirect ke login
      if (!isLoggedIn && !isAuthRoute && !isOnboardingRoute) {
        return '/login';
      }
      
      // Sudah login & akses auth route -> redirect ke feed
      if (isLoggedIn && isAuthRoute) {
        return '/feed';
      }
      
      // Sudah login tapi belum complete profile -> redirect ke complete profile
      // (Logic ini di-handle di AuthController, tapi bisa ditambah di sini juga)
      
      return null;
    },
    routes: [
      // Auth Routes (No Bottom Nav)
      GoRoute(
        path: '/login',
        name: 'login',
        builder: (context, state) => const LoginPage(),
      ),
      GoRoute(
        path: '/register',
        name: 'register',
        builder: (context, state) => const RegisterPage(),
      ),
      GoRoute(
        path: '/forgot-password',
        name: 'forgotPassword',
        builder: (context, state) => const ForgotPasswordPage(),
      ),
      GoRoute(
        path: '/complete-profile',
        name: 'completeProfile',
        builder: (context, state) => const CompleteProfilePage(),
      ),
      
      // Main App Shell (Bottom Navigation)
      StatefulShellRoute.indexedStack(
        builder: (context, state, navigationShell) {
          return MainScaffold(navigationShell: navigationShell);
        },
        branches: [
          // Feed Tab
          StatefulShellBranch(
            routes: [
              GoRoute(
                path: '/feed',
                name: 'feed',
                builder: (context, state) => const FeedPage(),
                routes: [
                  GoRoute(
                    path: 'post/:postId',
                    name: 'postDetail',
                    builder: (context, state) {
                      final postId = state.pathParameters['postId']!;
                      return PostDetailPage(postId: postId);
                    },
                  ),
                ],
              ),
            ],
          ),
          
          // Search Tab
          StatefulShellBranch(
            routes: [
              GoRoute(
                path: '/search',
                name: 'search',
                builder: (context, state) => const SearchPage(),
              ),
            ],
          ),
          
          // Create Post Tab (Center - Floating Action)
          StatefulShellBranch(
            routes: [
              GoRoute(
                path: '/create',
                name: 'createPost',
                builder: (context, state) => const CreatePostPage(),
              ),
            ],
          ),
          
          // Chat Tab
          StatefulShellBranch(
            routes: [
              GoRoute(
                path: '/chat',
                name: 'chatList',
                builder: (context, state) => const ChatListPage(),
                routes: [
                  GoRoute(
                    path: ':chatId',
                    name: 'chatDetail',
                    builder: (context, state) {
                      final chatId = state.pathParameters['chatId']!;
                      return ChatDetailPage(chatId: chatId);
                    },
                  ),
                ],
              ),
            ],
          ),
          
          // Profile Tab
          StatefulShellBranch(
            routes: [
              GoRoute(
                path: '/profile',
                name: 'profile',
                builder: (context, state) => const ProfilePage(),
                routes: [
                  GoRoute(
                    path: 'edit',
                    name: 'editProfile',
                    builder: (context, state) => const EditProfilePage(),
                  ),
                  GoRoute(
                    path: ':userId',
                    name: 'userProfile',
                    builder: (context, state) {
                      final userId = state.pathParameters['userId']!;
                      return UserProfilePage(userId: userId);
                    },
                  ),
                ],
              ),
            ],
          ),
        ],
      ),
      
      // Standalone Pages (Full Screen)
      GoRoute(
        path: '/notifications',
        name: 'notifications',
        builder: (context, state) => const NotificationPage(),
      ),
      GoRoute(
        path: '/settings',
        name: 'settings',
        builder: (context, state) => const SettingsPage(),
      ),
    ],
  );
}
```

---

## 🎯 Main Entry Point

### `lib/main.dart`

```dart
import 'package:flutter/material.dart';
import 'package:flutter_riverpod/flutter_riverpod.dart';
import 'package:firebase_core/firebase_core.dart';
import 'package:hive_flutter/hive_flutter.dart';
import 'package:google_fonts/google_fonts.dart';

import 'core/theme/app_theme.dart';
import 'core/router/app_router.dart';
import 'core/di/providers.dart';
import 'firebase_options.dart';

void main() async {
  WidgetsFlutterBinding.ensureInitialized();
  
  // Initialize Firebase
  await Firebase.initializeApp(
    options: DefaultFirebaseOptions.currentPlatform,
  );
  
  // Initialize Hive
  await Hive.initFlutter();
  await Hive.openBox('cache');
  await Hive.openBox('user_prefs');
  
  // Initialize Google Fonts (optional: load from network)
  // GoogleFonts.config.allowRuntimeFetching = true;
  
  runApp(
    const ProviderScope(
      child: SocialHubApp(),
    ),
  );
}

class SocialHubApp extends ConsumerWidget {
  const SocialHubApp({super.key});
  
  @override
  Widget build(BuildContext context, WidgetRef ref) {
    final router = ref.watch(appRouterProvider);
    
    return MaterialApp.router(
      title: 'SocialHub',
      debugShowCheckedModeBanner: false,
      theme: AppTheme.lightTheme,
      darkTheme: AppTheme.darkTheme,
      themeMode: ThemeMode.system, // Bisa diganti ke ThemeMode.light/dark
      routerConfig: router,
      builder: (context, child) {
        // Global MediaQuery scaling (optional)
        return MediaQuery(
          data: MediaQuery.of(context).copyWith(
            textScaler: TextScaler.linear(
              MediaQuery.of(context).textScaler.scale(1).clamp(0.85, 1.15),
            ),
          ),
          child: child!,
        );
      },
    );
  }
}
```

---

## 🔐 Auth Feature - Contoh Implementasi

### Domain Layer

`lib/features/auth/domain/entities/user.dart`
```dart
import 'package:equatable/equatable.dart';

class User extends Equatable {
  final String id;
  final String email;
  final String username;
  final String displayName;
  final String? bio;
  final String? avatarUrl;
  final int followersCount;
  final int followingCount;
  final int postsCount;
  final bool isVerified;
  final DateTime createdAt;
  final DateTime? lastActiveAt;
  
  const User({
    required this.id,
    required this.email,
    required this.username,
    required this.displayName,
    this.bio,
    this.avatarUrl,
    this.followersCount = 0,
    this.followingCount = 0,
    this.postsCount = 0,
    this.isVerified = false,
    required this.createdAt,
    this.lastActiveAt,
  });
  
  User copyWith({
    String? id,
    String? email,
    String? username,
    String? displayName,
    String? bio,
    String? avatarUrl,
    int? followersCount,
    int? followingCount,
    int? postsCount,
    bool? isVerified,
    DateTime? createdAt,
    DateTime? lastActiveAt,
  }) {
    return User(
      id: id ?? this.id,
      email: email ?? this.email,
      username: username ?? this.username,
      displayName: displayName ?? this.displayName,
      bio: bio ?? this.bio,
      avatarUrl: avatarUrl ?? this.avatarUrl,
      followersCount: followersCount ?? this.followersCount,
      followingCount: followingCount ?? this.followingCount,
      postsCount: postsCount ?? this.postsCount,
      isVerified: isVerified ?? this.isVerified,
      createdAt: createdAt ?? this.createdAt,
      lastActiveAt: lastActiveAt ?? this.lastActiveAt,
    );
  }
  
  @override
  List<Object?> get props => [
    id, email, username, displayName, bio, avatarUrl,
    followersCount, followingCount, postsCount, isVerified,
    createdAt, lastActiveAt,
  ];
}
```

`lib/features/auth/domain/repositories/auth_repository.dart`
```dart
import 'package:dartz/dartz.dart';
import 'package:firebase_auth/firebase_auth.dart' hide User;
import '../../entities/user.dart';
import '../../../../core/errors/failures.dart';

abstract class AuthRepository {
  Future<Either<Failure, User>> login({
    required String email,
    required String password,
  });
  
  Future<Either<Failure, User>> register({
    required String email,
    required String password,
    required String username,
    required String displayName,
  });
  
  Future<Either<Failure, void>> logout();
  
  Future<Either<Failure, User?>> getCurrentUser();
  
  Future<Either<Failure, void>> sendPasswordResetEmail(String email);
  
  Future<Either<Failure, User>> signInWithGoogle();
  
  Stream<User?> get authStateChanges;
}
```

### Data Layer

`lib/features/auth/data/datasources/auth_remote_datasource.dart`
```dart
import 'package:dartz/dartz.dart';
import 'package:firebase_auth/firebase_auth.dart' hide User;
import 'package:cloud_firestore/cloud_firestore.dart';
import 'package:firebase_storage/firebase_storage.dart';
import '../../../domain/entities/user.dart';
import '../../../../core/errors/failures.dart';

abstract class AuthRemoteDataSource {
  Future<Either<Failure, User>> login(String email, String password);
  Future<Either<Failure, User>> register({
    required String email,
    required String password,
    required String username,
    required String displayName,
  });
  Future<Either<Failure, void>> logout();
  Future<Either<Failure, User?>> getCurrentUser();
  Future<Either<Failure, void>> sendPasswordResetEmail(String email);
  Future<Either<Failure, User>> signInWithGoogle();
  Stream<User?> get authStateChanges;
}

class AuthRemoteDataSourceImpl implements AuthRemoteDataSource {
  final FirebaseAuth _firebaseAuth;
  final FirebaseFirestore _firestore;
  final FirebaseStorage _storage;
  
  AuthRemoteDataSourceImpl({
    required FirebaseAuth firebaseAuth,
    required FirebaseFirestore firestore,
    required FirebaseStorage storage,
  }) : _firebaseAuth = firebaseAuth,
       _firestore = firestore,
       _storage = storage;
  
  @override
  Future<Either<Failure, User>> login(String email, String password) async {
    try {
      final credential = await _firebaseAuth.signInWithEmailAndPassword(
        email: email,
        password: password,
      );
      
      if (credential.user == null) {
        return Left(AuthFailure('Login gagal: user tidak ditemukan'));
      }
      
      final userDoc = await _firestore
          .collection('users')
          .doc(credential.user!.uid)
          .get();
      
      if (!userDoc.exists) {
        return Left(AuthFailure('Data user tidak lengkap'));
      }
      
      return Right(_userFromDocument(userDoc));
    } on FirebaseAuthException catch (e) {
      return Left(_mapAuthException(e));
    } catch (e) {
      return Left(ServerFailure(e.toString()));
    }
  }
  
  @override
  Future<Either<Failure, User>> register({
    required String email,
    required String password,
    required String username,
    required String displayName,
  }) async {
    try {
      final credential = await _firebaseAuth.createUserWithEmailAndPassword(
        email: email,
        password: password,
      );
      
      if (credential.user == null) {
        return Left(AuthFailure('Registrasi gagal'));
      }
      
      // Cek username unique
      final usernameQuery = await _firestore
          .collection('users')
          .where('username', isEqualTo: username.toLowerCase())
          .limit(1)
          .get();
      
      if (usernameQuery.docs.isNotEmpty) {
        await credential.user!.delete();
        return Left(AuthFailure('Username sudah digunakan'));
      }
      
      final user = User(
        id: credential.user!.uid,
        email: email,
        username: username.toLowerCase(),
        displayName: displayName,
        createdAt: DateTime.now(),
      );
      
      await _firestore
          .collection('users')
          .doc(credential.user!.uid)
          .set(user.toJson());
      
      return Right(user);
    } on FirebaseAuthException catch (e) {
      return Left(_mapAuthException(e));
    } catch (e) {
      return Left(ServerFailure(e.toString()));
    }
  }
  
  @override
  Future<Either<Failure, void>> logout() async {
    try {
      await _firebaseAuth.signOut();
      return const Right(null);
    } catch (e) {
      return Left(ServerFailure(e.toString()));
    }
  }
  
  @override
  Future<Either<Failure, User?>> getCurrentUser() async {
    try {
      final firebaseUser = _firebaseAuth.currentUser;
      if (firebaseUser == null) return const Right(null);
      
      final userDoc = await _firestore
          .collection('users')
          .doc(firebaseUser.uid)
          .get();
      
      if (!userDoc.exists) return const Right(null);
      
      return Right(_userFromDocument(userDoc));
    } catch (e) {
      return Left(ServerFailure(e.toString()));
    }
  }
  
  @override
  Future<Either<Failure, void>> sendPasswordResetEmail(String email) async {
    try {
      await _firebaseAuth.sendPasswordResetEmail(email: email);
      return const Right(null);
    } on FirebaseAuthException catch (e) {
      return Left(_mapAuthException(e));
    } catch (e) {
      return Left(ServerFailure(e.toString()));
    }
  }
  
  @override
  Future<Either<Failure, User>> signInWithGoogle() async {
    // TODO: Implement Google Sign In
    return Left(UnimplementedFailure('Google Sign In belum diimplementasikan'));
  }
  
  @override
  Stream<User?> get authStateChanges {
    return _firebaseAuth.authStateChanges().asyncMap((firebaseUser) async {
      if (firebaseUser == null) return null;
      
      final userDoc = await _firestore
          .collection('users')
          .doc(firebaseUser.uid)
          .get();
      
      if (!userDoc.exists) return null;
      
      return _userFromDocument(userDoc);
    });
  }
  
  User _userFromDocument(DocumentSnapshot doc) {
    final data = doc.data() as Map<String, dynamic>;
    return User(
      id: doc.id,
      email: data['email'] ?? '',
      username: data['username'] ?? '',
      displayName: data['displayName'] ?? '',
      bio: data['bio'],
      avatarUrl: data['avatarUrl'],
      followersCount: data['followersCount'] ?? 0,
      followingCount: data['followingCount'] ?? 0,
      postsCount: data['postsCount'] ?? 0,
      isVerified: data['isVerified'] ?? false,
      createdAt: (data['createdAt'] as Timestamp?)?.toDate() ?? DateTime.now(),
      lastActiveAt: (data['lastActiveAt'] as Timestamp?)?.toDate(),
    );
  }
  
  Failure _mapAuthException(FirebaseAuthException e) {
    switch (e.code) {
      case 'user-not-found':
      case 'wrong-password':
      case 'invalid-credential':
        return AuthFailure('Email atau password salah');
      case 'email-already-in-use':
        return AuthFailure('Email sudah terdaftar');
      case 'weak-password':
        return AuthFailure('Password terlalu lemah (minimal 6 karakter)');
      case 'invalid-email':
        return AuthFailure('Format email tidak valid');
      case 'user-disabled':
        return AuthFailure('Akun telah dinonaktifkan');
      case 'operation-not-allowed':
        return AuthFailure('Operasi tidak diizinkan');
      case 'too-many-requests':
        return AuthFailure('Terlalu banyak percobaan, coba lagi nanti');
      default:
        return AuthFailure(e.message ?? 'Terjadi kesalahan autentikasi');
    }
  }
}
```

### Presentation Layer - AuthController

`lib/features/auth/presentation/providers/auth_controller.dart`
```dart
import 'package:riverpod_annotation/riverpod_annotation.dart';
import 'package:firebase_auth/firebase_auth.dart' hide User;

import '../../../../core/errors/failures.dart';
import '../../../domain/usecases/login_usecase.dart';
import '../../../domain/usecases/register_usecase.dart';
import '../../../domain/usecases/logout_usecase.dart';
import '../../../domain/usecases/get_current_user_usecase.dart';

part 'auth_controller.g.dart';

@riverpod
class AuthController extends _$AuthController {
  @override
  AsyncValue<User?> build() {
    // Initial state - akan di-update oleh authStateChanges stream
    return const AsyncValue.loading();
  }
  
  Future<void> login({
    required String email,
    required String password,
  }) async {
    state = const AsyncValue.loading();
    
    final result = await ref.read(loginUseCaseProvider)(
      email: email,
      password: password,
    );
    
    result.fold(
      (failure) => state = AsyncValue.error(failure, StackTrace.current),
      (user) => state = AsyncValue.data(user),
    );
  }
  
  Future<void> register({
    required String email,
    required String password,
    required String username,
    required String displayName,
  }) async {
    state = const AsyncValue.loading();
    
    final result = await ref.read(registerUseCaseProvider)(
      email: email,
      password: password,
      username: username,
      displayName: displayName,
    );
    
    result.fold(
      (failure) => state = AsyncValue.error(failure, StackTrace.current),
      (user) => state = AsyncValue.data(user),
    );
  }
  
  Future<void> logout() async {
    state = const AsyncValue.loading();
    
    final result = await ref.read(logoutUseCaseProvider)();
    
    result.fold(
      (failure) => state = AsyncValue.error(failure, StackTrace.current),
      (_) => state = const AsyncValue.data(null),
    );
  }
  
  Future<void> checkCurrentUser() async {
    final result = await ref.read(getCurrentUserUseCaseProvider)();
    
    result.fold(
      (failure) => state = AsyncValue.error(failure, StackTrace.current),
      (user) => state = AsyncValue.data(user),
    );
  }
  
  void updateUser(User user) {
    state = AsyncValue.data(user);
  }
}
```

---

## 🎨 Contoh UI - Login Page

`lib/features/auth/presentation/pages/login_page.dart`
```dart
import 'package:flutter/material.dart';
import 'package:flutter_riverpod/flutter_riverpod.dart';
import 'package:flutter_animate/flutter_animate.dart';
import 'package:go_router/go_router.dart';

import '../../../../core/theme/app_theme.dart';
import '../../../../shared/widgets/custom_button.dart';
import '../../../../shared/widgets/custom_text_field.dart';
import '../providers/auth_controller.dart';

class LoginPage extends ConsumerStatefulWidget {
  const LoginPage({super.key});
  
  @override
  ConsumerState<LoginPage> createState() => _LoginPageState();
}

class _LoginPageState extends ConsumerState<LoginPage> {
  final _formKey = GlobalKey<FormState>();
  final _emailController = TextEditingController();
  final _passwordController = TextEditingController();
  bool _obscurePassword = true;
  bool _rememberMe = false;
  
  @override
  void dispose() {
    _emailController.dispose();
    _passwordController.dispose();
    super.dispose();
  }
  
  Future<void> _handleLogin() async {
    if (!_formKey.currentState!.validate()) return;
    
    await ref.read(authControllerProvider.notifier).login(
      email: _emailController.text.trim(),
      password: _passwordController.text,
    );
    
    final state = ref.read(authControllerProvider);
    if (state.hasError && mounted) {
      ScaffoldMessenger.of(context).showSnackBar(
        SnackBar(
          content: Text(state.error.toString()),
          backgroundColor: AppTheme.errorLight,
          behavior: SnackBarBehavior.floating,
          shape: RoundedRectangleBorder(borderRadius: BorderRadius.circular(12)),
        ),
      );
    } else if (state.hasValue && mounted) {
      context.go('/feed');
    }
  }
  
  @override
  Widget build(BuildContext context) {
    final theme = Theme.of(context);
    final isDark = theme.brightness == Brightness.dark;
    
    return Scaffold(
      body: SafeArea(
        child: SingleChildScrollView(
          padding: const EdgeInsets.all(24),
          child: Form(
            key: _formKey,
            child: Column(
              crossAxisAlignment: CrossAxisAlignment.stretch,
              children: [
                const SizedBox(height: 40),
                
                // Logo & Title
                Column(
                  children: [
                    Container(
                      width: 80,
                      height: 80,
                      decoration: BoxDecoration(
                        gradient: LinearGradient(
                          colors: isDark 
                              ? [AppTheme.primaryDark, AppTheme.secondaryDark]
                              : [AppTheme.primaryLight, AppTheme.secondaryLight],
                          begin: Alignment.topLeft,
                          end: Alignment.bottomRight,
                        ),
                        borderRadius: BorderRadius.circular(20),
                        boxShadow: [
                          BoxShadow(
                            color: (isDark ? AppTheme.primaryDark : AppTheme.primaryLight)
                                .withOpacity(0.3),
                            blurRadius: 20,
                            offset: const Offset(0, 8),
                          ),
                        ],
                      ),
                      child: const Icon(
                        Icons.chat_bubble_outline_rounded,
                        color: Colors.white,
                        size: 40,
                      ),
                    ).animate().scale(duration: 600.ms, curve: Curves.elasticOut),
                    
                    const SizedBox(height: 24),
                    
                    Text(
                      'Welcome Back!',
                      style: theme.textTheme.headlineMedium?.copyWith(
                        fontWeight: FontWeight.bold,
                      ),
                    ).animate().fadeIn(delay: 200.ms).slideY(begin: 0.2),
                    
                    const SizedBox(height: 8),
                    
                    Text(
                      'Masuk ke SocialHub untuk melanjutkan',
                      style: theme.textTheme.bodyLarge?.copyWith(
                        color: theme.colorScheme.onSurface.withOpacity(0.7),
                      ),
                    ).animate().fadeIn(delay: 300.ms).slideY(begin: 0.2),
                  ],
                ),
                
                const SizedBox(height: 40),
                
                // Email Field
                CustomTextField(
                  controller: _emailController,
                  label: 'Email',
                  hint: 'masukkan email Anda',
                  keyboardType: TextInputType.emailAddress,
                  prefixIcon: Icons.email_outlined,
                  validator: (value) {
                    if (value == null || value.isEmpty) {
                      return 'Email wajib diisi';
                    }
                    if (!RegExp(r'^[\w-\.]+@([\w-]+\.)+[\w-]{2,4}$').hasMatch(value)) {
                      return 'Format email tidak valid';
                    }
                    return null;
                  },
                ).animate().fadeIn(delay: 400.ms).slideX(begin: -0.2),
                
                const SizedBox(height: 16),
                
                // Password Field
                CustomTextField(
                  controller: _passwordController,
                  label: 'Password',
                  hint: 'masukkan password',
                  obscureText: _obscurePassword,
                  prefixIcon: Icons.lock_outline_rounded,
                  suffixIcon: IconButton(
                    icon: Icon(
                      _obscurePassword 
                          ? Icons.visibility_off_outlined 
                          : Icons.visibility_outlined,
                      color: theme.colorScheme.onSurface.withOpacity(0.5),
                    ),
                    onPressed: () => setState(() => _obscurePassword = !_obscurePassword),
                  ),
                  validator: (value) {
                    if (value == null || value.isEmpty) {
                      return 'Password wajib diisi';
                    }
                    if (value.length < 6) {
                      return 'Password minimal 6 karakter';
                    }
                    return null;
                  },
                ).animate().fadeIn(delay: 500.ms).slideX(begin: -0.2),
                
                const SizedBox(height: 16),
                
                // Remember Me & Forgot Password
                Row(
                  mainAxisAlignment: MainAxisAlignment.spaceBetween,
                  children: [
                    Row(
                      children: [
                        Checkbox(
                          value: _rememberMe,
                          onChanged: (value) => setState(() => _rememberMe = value ?? false),
                          shape: RoundedRectangleBorder(borderRadius: BorderRadius.circular(4)),
                        ),
                        Text(
                          'Ingat saya',
                          style: theme.textTheme.bodyMedium,
                        ),
                      ],
                    ),
                    TextButton(
                      onPressed: () => context.push('/forgot-password'),
                      child: Text(
                        'Lupa Password?',
                        style: TextStyle(
                          color: theme.colorScheme.primary,
                          fontWeight: FontWeight.w600,
                        ),
                      ),
                    ),
                  ],
                ).animate().fadeIn(delay: 600.ms),
                
                const SizedBox(height: 24),
                
                // Login Button
                Consumer(
                  builder: (context, ref, _) {
                    final authState = ref.watch(authControllerProvider);
                    final isLoading = authState.isLoading;
                    
                    return CustomButton(
                      text: 'Masuk',
                      onPressed: _handleLogin,
                      isLoading: isLoading,
                    );
                  },
                ).animate().fadeIn(delay: 700.ms).slideY(begin: 0.2),
                
                const SizedBox(height: 24),
                
                // Divider
                Row(
                  children: [
                    Expanded(child: Divider(color: theme.dividerColor)),
                    Padding(
                      padding: const EdgeInsets.symmetric(horizontal: 16),
                      child: Text(
                        'atau',
                        style: theme.textTheme.bodySmall?.copyWith(
                          color: theme.colorScheme.onSurface.withOpacity(0.5),
                        ),
                      ),
                    ),
                    Expanded(child: Divider(color: theme.dividerColor)),
                  ],
                ).animate().fadeIn(delay: 800.ms),
                
                const SizedBox(height: 24),
                
                // Social Login Buttons
                Row(
                  children: [
                    Expanded(
                      child: OutlinedButton.icon(
                        onPressed: () {
                          // TODO: Google Sign In
                        },
                        icon: Image.asset(
                          'assets/icons/google.png',
                          width: 20,
                          height: 20,
                          errorBuilder: (_, __, ___) => const Icon(Icons.g_mobiledata, size: 20),
                        ),
                        label: const Text('Google'),
                        style: OutlinedButton.styleFrom(
                          padding: const EdgeInsets.symmetric(vertical: 14),
                          shape: RoundedRectangleBorder(borderRadius: BorderRadius.circular(12)),
                        ),
                      ),
                    ),
                    const SizedBox(width: 12),
                    Expanded(
                      child: OutlinedButton.icon(
                        onPressed: () {
                          // TODO: Apple Sign In
                        },
                        icon: const Icon(Icons.apple, size: 20),
                        label: const Text('Apple'),
                        style: OutlinedButton.styleFrom(
                          padding: const EdgeInsets.symmetric(vertical: 14),
                          shape: RoundedRectangleBorder(borderRadius: BorderRadius.circular(12)),
                        ),
                      ),
                    ),
                  ],
                ).animate().fadeIn(delay: 900.ms).slideY(begin: 0.2),
                
                const SizedBox(height: 32),
                
                // Register Link
                Row(
                  mainAxisAlignment: MainAxisAlignment.center,
                  children: [
                    Text(
                      'Belum punya akun? ',
                      style: theme.textTheme.bodyMedium?.copyWith(
                        color: theme.colorScheme.onSurface.withOpacity(0.7),
                      ),
                    ),
                    TextButton(
                      onPressed: () => context.push('/register'),
                      child: Text(
                        'Daftar',
                        style: TextStyle(
                          color: theme.colorScheme.primary,
                          fontWeight: FontWeight.w600,
                        ),
                      ),
                    ),
                  ],
                ).animate().fadeIn(delay: 1000.ms),
              ],
            ),
          ),
        ),
      ),
    );
  }
}
```

---

## 🚀 Langkah Selanjutnya

Di artikel ini kita sudah menyiapkan:
1. ✅ **Arsitektur Clean Architecture** dengan feature-first structure
2. ✅ **Theme System** (Light/Dark mode dengan Material 3)
3. ✅ **Dependency Injection** dengan Riverpod
4. ✅ **Routing** dengan GoRouter (Shell route untuk bottom nav)
5. ✅ **Auth Feature** lengkap: Domain, Data, Presentation layer
6. ✅ **Login Page** dengan animasi dan validasi

**Artikel selanjutnya (Part 2):** Kita akan membangun **Feed System** — Posting teks/gambar/video, Like, Comment, Share, Save, Infinite Scroll dengan Pagination, dan Real-time updates menggunakan Firestore listeners.

---

## 💡 Tips Pro

> **Riverpod vs Provider:** Riverpod 2.x dengan `riverpod_generator` dan `@riverpod` annotation jauh lebih type-safe, testable, dan tidak butuh `context.read`. Selalu gunakan `ref.read` di event handler dan `ref.watch` di build method.

> **GoRouter Shell Route:** `StatefulShellRoute.indexedStack` mempertahankan state setiap tab (scroll position, form input) saat berpindah tab — critical untuk UX media sosial.

> **Firebase Auth State:** Stream `authStateChanges` dari FirebaseAuth otomatis handle session persistence. Kombinasi dengan Riverpod `StreamProvider` bikin auth state reactive di seluruh app.

---

**Coba sendiri! Share ke sosial media dan tag @ahsai001** 🚀

#Flutter #Dart #SocialMediaApp #CleanArchitecture #Riverpod #GoRouter #Firebase #TutorialIndonesia