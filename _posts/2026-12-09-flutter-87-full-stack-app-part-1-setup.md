---
layout: post
title: "Flutter #87: Full-Stack App Part 1 - Setup Project & Backend Foundation"
date: 2026-12-09 07:00:00 +0700
categories: [flutter]
tags: [flutter, dart, tutorial, indonesia, fullstack, backend, firebase, supabase]
---

Halo teman-teman Flutter! 👋

Kita sudah sampai di **Fase 6: PROJECT** — rangkaian proyek nyata 20 artikel terakhir. Setelah menyelesaikan E-Commerce (4 part), Chat App (4 part), Finance Tracker (4 part), dan Social Media App (4 part), sekarang kita masuk ke proyek penutup: **Full-Stack App (4 part)**.

Proyek ini beda dari yang sebelumnya: kita akan bangun **backend sendiri** (bukan cuma pakai Firebase/BaaS), lalu connect ke Flutter. Tujuannya biar kalian paham *end-to-end* — dari database, API, auth, sampai deployment.

---

## Apa yang Akan Dibangun?

Aplikasi **Task Manager Full-Stack** dengan fitur:
- ✅ Authentication (Register, Login, JWT)
- ✅ CRUD Tasks (Create, Read, Update, Delete)
- ✅ Categories & Tags
- ✅ Due dates, priority, status
- ✅ Real-time updates (WebSocket)
- ✅ Offline-first dengan sync

**Stack yang dipakai:**
| Layer | Teknologi |
|-------|-----------|
| Frontend | Flutter (Riverpod + GoRouter + Freezed) |
| Backend | **Dart Frog** (backend Dart native) |
| Database | **PostgreSQL** (via Supabase/Neon/local) |
| ORM | **Drift** (type-safe SQL) |
| Auth | JWT + Refresh Token |
| Real-time | WebSocket (dart_frog + shelf_web_socket) |
| Deploy | Docker + Railway/Render/Fly.io |

Kenapa Dart Frog? Biar **satu bahasa (Dart)** dari frontend ke backend. Kalian sudah mahir Dart — backend jadi gampang dipelajari.

---

## Persiapan Environment

Pastikan sudah terinstall:
- Flutter SDK ≥ 3.19
- Dart SDK ≥ 3.3 (sudah include di Flutter)
- Docker Desktop (untuk PostgreSQL lokal)
- IDE: VS Code + extensi **Dart**, **Flutter**, **Dart Frog**

Cek versi:
```bash
flutter --version
dart --version
docker --version
```

---

## Step 1: Inisialisasi Monorepo dengan Melos

Kita pakai **Melos** biar frontend & backend di satu repo, share model & utils.

```bash
mkdir fullstack_task_manager
cd fullstack_task_manager
melos init
```

Edit `melos.yaml`:
```yaml
name: fullstack_task_manager
packages:
  - apps/*
  - packages/*
scripts:
  bootstrap: melos bootstrap
  test: melos run test
  analyze: melos run analyze
  format: melos run format
  # Backend
  backend:dev: melos run --scope=backend dev
  backend:build: melos run --scope=backend build
  backend:migrate: melos run --scope=backend migrate
  # Frontend
  frontend:dev: melos run --scope=frontend dev
  frontend:build: melos run --scope=frontend build
```

Buat folder struktur:
```bash
mkdir -p apps/backend apps/frontend packages/shared
```

---

## Step 2: Setup Shared Package (Model & Utils)

Ini package yang di-share frontend & backend — **single source of truth** untuk model data.

```bash
cd packages/shared
dart create -t package .
```

Edit `pubspec.yaml`:
```yaml
name: shared
version: 1.0.0
description: Shared models & utilities for fullstack task manager
environment:
  sdk: '>=3.3.0 <4.0.0'
dependencies:
  freezed_annotation: ^2.4.1
  json_annotation: ^4.8.1
  equatable: ^2.0.5
  uuid: ^4.3.3
dev_dependencies:
  build_runner: ^2.4.7
  freezed: ^2.4.6
  json_serializable: ^6.7.1
  test: ^1.24.9
  very_good_analysis: ^5.1.0
```

Buat model `lib/src/models/task.dart`:
```dart
import 'package:freezed_annotation/freezed_annotation.dart';
import 'package:uuid/uuid.dart';

part 'task.freezed.dart';
part 'task.g.dart';

const _uuid = Uuid();

@freezed
class Task with _$Task {
  const factory Task({
    @Default('') String id,
    required String title,
    String? description,
    @Default(false) bool isCompleted,
    @Default('medium') String priority, // low, medium, high
    DateTime? dueDate,
    String? categoryId,
    @Default([]) List<String> tagIds,
    required DateTime createdAt,
    required DateTime updatedAt,
    required String userId,
  }) = _Task;

  factory Task.create({
    required String title,
    String? description,
    String priority = 'medium',
    DateTime? dueDate,
    String? categoryId,
    List<String> tagIds = const [],
    required String userId,
  }) => Task(
    id: _uuid.v4(),
    title: title,
    description: description,
    priority: priority,
    dueDate: dueDate,
    categoryId: categoryId,
    tagIds: tagIds,
    createdAt: DateTime.now(),
    updatedAt: DateTime.now(),
    userId: userId,
  );

  factory Task.fromJson(Map<String, dynamic> json) => _$TaskFromJson(json);
}
```

Model `lib/src/models/category.dart`:
```dart
import 'package:freezed_annotation/freezed_annotation.dart';
import 'package:uuid/uuid.dart';

part 'category.freezed.dart';
part 'category.g.dart';

const _uuid = Uuid();

@freezed
class Category with _$Category {
  const factory Category({
    @Default('') String id,
    required String name,
    required String color, // hex color
    required String icon, // material icon name
    required DateTime createdAt,
    required String userId,
  }) = _Category;

  factory Category.create({
    required String name,
    required String color,
    required String icon,
    required String userId,
  }) => Category(
    id: _uuid.v4(),
    name: name,
    color: color,
    icon: icon,
    createdAt: DateTime.now(),
    userId: userId,
  );

  factory Category.fromJson(Map<String, dynamic> json) => _$CategoryFromJson(json);
}
```

Model `lib/src/models/user.dart`:
```dart
import 'package:freezed_annotation/freezed_annotation.dart';
import 'package:uuid/uuid.dart';

part 'user.freezed.dart';
part 'user.g.dart';

const _uuid = Uuid();

@freezed
class User with _$User {
  const factory User({
    @Default('') String id,
    required String email,
    required String name,
    String? avatarUrl,
    @Default('') String passwordHash, // tidak dikirim ke client
    required DateTime createdAt,
    required DateTime updatedAt,
  }) = _User;

  factory User.create({
    required String email,
    required String name,
    String? avatarUrl,
    required String passwordHash,
  }) => User(
    id: _uuid.v4(),
    email: email,
    name: name,
    avatarUrl: avatarUrl,
    passwordHash: passwordHash,
    createdAt: DateTime.now(),
    updatedAt: DateTime.now(),
  );

  // Copy tanpa passwordHash untuk response client
  User get public => copyWith(passwordHash: '');

  factory User.fromJson(Map<String, dynamic> json) => _$UserFromJson(json);
}
```

Jalankan code generation:
```bash
melos run build
# atau manual: dart run build_runner build --delete-conflicting-outputs
```

---

## Step 3: Setup Backend dengan Dart Frog

```bash
cd apps/backend
dart_frog create .
```

Edit `pubspec.yaml`:
```yaml
name: backend
version: 1.0.0
description: Task Manager Backend API
environment:
  sdk: '>=3.3.0 <4.0.0'
dependencies:
  dart_frog: ^1.1.0
  drift: ^2.14.0
  drift_dev: ^2.14.0
  postgres: ^3.3.0
  bcrypth: ^1.0.0
  jwt_decoder: ^2.0.1
  dart_jsonwebtoken: ^2.8.0
  shelf_web_socket: ^1.0.2
  shared:
    path: ../../packages/shared
dev_dependencies:
  test: ^1.24.9
  very_good_analysis: ^5.1.0
  drift_dev: ^2.14.0
  build_runner: ^2.4.7
```

### 3.1 Database Schema dengan Drift

Buat `lib/src/db/schema/tables.dart`:
```dart
import 'package:drift/drift.dart';
import 'package:shared/shared.dart';

class Users extends Table {
  TextColumn get id => text()();
  TextColumn get email => text().unique()();
  TextColumn get name => text()();
  TextColumn get avatarUrl => text().nullable()();
  TextColumn get passwordHash => text()();
  DateTimeColumn get createdAt => dateTime()();
  DateTimeColumn get updatedAt => dateTime()();
}

class Categories extends Table {
  TextColumn get id => text()();
  TextColumn get name => text()();
  TextColumn get color => text()();
  TextColumn get icon => text()();
  DateTimeColumn get createdAt => dateTime()();
  TextColumn get userId => text().references(Users, #id, onDelete: KeyAction.cascade)();
}

class Tasks extends Table {
  TextColumn get id => text()();
  TextColumn get title => text()();
  TextColumn get description => text().nullable()();
  BoolColumn get isCompleted => boolean().withDefault(const Constant(false))();
  TextColumn get priority => text().withDefault(const Constant('medium'))();
  DateTimeColumn get dueDate => dateTime().nullable()();
  TextColumn get categoryId => text().nullable().references(Categories, #id, onDelete: KeyAction.setNull)();
  DateTimeColumn get createdAt => dateTime()();
  DateTimeColumn get updatedAt => dateTime()();
  TextColumn get userId => text().references(Users, #id, onDelete: KeyAction.cascade)();
}

class Tags extends Table {
  TextColumn get id => text()();
  TextColumn get name => text()();
  TextColumn get color => text()();
  TextColumn get userId => text().references(Users, #id, onDelete: KeyAction.cascade)();
}

class TaskTags extends Table {
  TextColumn get taskId => text().references(Tasks, #id, onDelete: KeyAction.cascade)();
  TextColumn get tagId => text().references(Tags, #id, onDelete: KeyAction.cascade)();
  
  @override
  Set<Column> get primaryKey => {taskId, tagId};
}
```

Buat `lib/src/db/database.dart`:
```dart
import 'package:drift/drift.dart';
import 'package:drift/native.dart';
import 'package:postgres/postgres.dart';
import 'package:shared/shared.dart';
import 'schema/tables.dart';

part 'database.g.dart';

@DriftDatabase(tables: [Users, Categories, Tasks, Tags, TaskTags])
class AppDatabase extends _$AppDatabase {
  AppDatabase([QueryExecutor? executor]) : super(executor ?? _openConnection());

  @override
  int get schemaVersion => 1;

  static QueryExecutor _openConnection() {
    // Untuk development: pakai PostgreSQL lokal via Docker
    // Production: ganti dengan connection string dari env
    return PgDatabase.connectionFromPgDatabase(
      PostgreSQLConnection(
        'localhost',
        5432,
        'taskmanager',
        username: 'postgres',
        password: 'postgres',
      ),
    );
  }
}
```

Generate Drift:
```bash
dart run build_runner build --delete-conflicting-outputs
```

### 3.2 Dependency Injection & Repository Pattern

Buat `lib/src/repositories/task_repository.dart`:
```dart
import 'package:drift/drift.dart';
import 'package:shared/shared.dart';
import '../db/database.dart';

class TaskRepository {
  final AppDatabase _db;

  TaskRepository(this._db);

  // Query builder helpers
  Selectable<Task> _mapTask(TaskTableData data) => Task(
    id: data.id,
    title: data.title,
    description: data.description,
    isCompleted: data.isCompleted,
    priority: data.priority,
    dueDate: data.dueDate,
    categoryId: data.categoryId,
    tagIds: const [], // akan di-load terpisah
    createdAt: data.createdAt,
    updatedAt: data.updatedAt,
    userId: data.userId,
  );

  Future<List<Task>> getTasks(String userId, {bool? isCompleted}) {
    final query = _db.select(_db.tasks)..where((t) => t.userId.equals(userId));
    if (isCompleted != null) {
      query.where((t) => t.isCompleted.equals(isCompleted));
    }
    return query.get().then((rows) => rows.map(_mapTask).toList());
  }

  Future<Task?> getTask(String id, String userId) {
    return (_db.select(_db.tasks)
          ..where((t) => t.id.equals(id) & t.userId.equals(userId)))
        .getSingleOrNull()
        .then((row) => row != null ? _mapTask(row) : null);
  }

  Future<Task> createTask(TasksCompanion task) async {
    final id = await _db.into(_db.tasks).insert(task);
    final row = await (_db.select(_db.tasks)..where((t) => t.id.equals(id))).getSingle();
    return _mapTask(row);
  }

  Future<bool> updateTask(String id, String userId, TasksCompanion task) {
    return (_db.update(_db.tasks)
          ..where((t) => t.id.equals(id) & t.userId.equals(userId)))
        .write(task);
  }

  Future<int> deleteTask(String id, String userId) {
    return (_db.delete(_db.tasks)
          ..where((t) => t.id.equals(id) & t.userId.equals(userId)))
        .go();
  }
}
```

### 3.3 Auth Service (JWT)

Buat `lib/src/services/auth_service.dart`:
```dart
import 'dart:convert';
import 'package:bcrypth/bcrypth.dart';
import 'package:dart_jsonwebtoken/dart_jsonwebtoken.dart';
import 'package:shared/shared.dart';
import '../db/database.dart';
import '../repositories/user_repository.dart';

class AuthService {
  final UserRepository _userRepo;
  final String _jwtSecret;
  final Duration _accessTokenExpiry = const Duration(hours: 1);
  final Duration _refreshTokenExpiry = const Duration(days: 30);

  AuthService(this._userRepo, this._jwtSecret);

  // Hash password
  String hashPassword(String password) => BCrypt.hashpw(password, BCrypt.gensalt());

  // Verify password
  bool verifyPassword(String password, String hash) => BCrypt.checkpw(password, hash);

  // Generate access token
  String generateAccessToken(User user) {
    final jwt = JWT({
      'sub': user.id,
      'email': user.email,
      'name': user.name,
      'type': 'access',
    });
    return jwt.sign(SecretKey(_jwtSecret), expiresIn: _accessTokenExpiry);
  }

  // Generate refresh token
  String generateRefreshToken(User user) {
    final jwt = JWT({
      'sub': user.id,
      'type': 'refresh',
    });
    return jwt.sign(SecretKey(_jwtSecret), expiresIn: _refreshTokenExpiry);
  }

  // Verify & decode token
  Map<String, dynamic>? verifyToken(String token) {
    try {
      final jwt = JWT.verify(token, SecretKey(_jwtSecret));
      return jwt.payload;
    } catch (_) {
      return null;
    }
  }

  // Register
  Future<User?> register({
    required String email,
    required String password,
    required String name,
  }) async {
    final existing = await _userRepo.getByEmail(email);
    if (existing != null) return null; // Email sudah terdaftar

    final hashed = hashPassword(password);
    final user = User.create(
      email: email,
      name: name,
      passwordHash: hashed,
    );
    return _userRepo.create(user);
  }

  // Login
  Future<({User user, String accessToken, String refreshToken})?> login({
    required String email,
    required String password,
  }) async {
    final user = await _userRepo.getByEmail(email);
    if (user == null || !verifyPassword(password, user.passwordHash)) {
      return null;
    }
    return (
      user: user,
      accessToken: generateAccessToken(user),
      refreshToken: generateRefreshToken(user),
    );
  }

  // Refresh access token
  String? refreshAccessToken(String refreshToken) {
    final payload = verifyToken(refreshToken);
    if (payload == null || payload['type'] != 'refresh') return null;
    
    final userId = payload['sub'] as String;
    final user = _userRepo.getById(userId);
    if (user == null) return null;
    
    return generateAccessToken(user);
  }
}
```

### 3.4 Routing & Middleware

Buat `lib/src/middleware/auth_middleware.dart`:
```dart
import 'dart:convert';
import 'package:dart_frog/dart_frog.dart';
import '../services/auth_service.dart';

Handler middleware(Handler handler) {
  return handler.use(requestLogger()).use(authMiddleware());
}

Middleware requestLogger() {
  return (handler) => (context) async {
    final stopwatch = Stopwatch()..start();
    final response = await handler(context);
    stopwatch.stop();
    print('[${context.request.method}] ${context.request.uri.path} - ${response.statusCode} (${stopwatch.elapsedMilliseconds}ms)');
    return response;
  };
}

Middleware authMiddleware() {
  return (handler) => (context) async {
    // Public routes yang tidak butuh auth
    final publicPaths = ['/auth/login', '/auth/register', '/health'];
    if (publicPaths.contains(context.request.uri.path)) {
      return handler(context);
    }

    final authHeader = context.request.headers.value('Authorization');
    if (authHeader == null || !authHeader.startsWith('Bearer ')) {
      return Response.json(statusCode: 401, body: {'error': 'Unauthorized'});
    }

    final token = authHeader.substring(7);
    final authService = context.read<AuthService>();
    final payload = authService.verifyToken(token);

    if (payload == null || payload['type'] != 'access') {
      return Response.json(statusCode: 401, body: {'error': 'Invalid token'});
    }

    // Attach user ID ke context
    return handler(context.provide<String>(payload['sub'] as String));
  };
}
```

### 3.5 Route Handlers

Buat `lib/routes/auth.dart`:
```dart
import 'dart:convert';
import 'package:dart_frog/dart_frog.dart';
import 'package:shared/shared.dart';
import '../services/auth_service.dart';
import '../repositories/user_repository.dart';

Future<Response> onRequest(RequestContext context) async {
  return switch (context.request.method) {
    HttpMethod.post => _handlePost(context),
    _ => Response.json(statusCode: 405, body: {'error': 'Method not allowed'}),
  };
}

Future<Response> _handlePost(RequestContext context) async {
  final path = context.request.uri.path;
  final authService = context.read<AuthService>();
  final body = await context.request.json() as Map<String, dynamic>;

  if (path.endsWith('/register')) {
    return _register(authService, body);
  } else if (path.endsWith('/login')) {
    return _login(authService, body);
  } else if (path.endsWith('/refresh')) {
    return _refresh(authService, body);
  }

  return Response.json(statusCode: 404, body: {'error': 'Not found'});
}

Future<Response> _register(AuthService auth, Map<String, dynamic> body) async {
  final email = body['email'] as String?;
  final password = body['password'] as String?;
  final name = body['name'] as String?;

  if (email == null || password == null || name == null) {
    return Response.json(statusCode: 400, body: {'error': 'Missing fields'});
  }

  final result = await auth.register(email: email, password: password, name: name);
  if (result == null) {
    return Response.json(statusCode: 409, body: {'error': 'Email already registered'});
  }

  final accessToken = auth.generateAccessToken(result);
  final refreshToken = auth.generateRefreshToken(result);

  return Response.json(body: {
    'user': result.public.toJson(),
    'accessToken': accessToken,
    'refreshToken': refreshToken,
  });
}

Future<Response> _login(AuthService auth, Map<String, dynamic> body) async {
  final email = body['email'] as String?;
  final password = body['password'] as String?;

  if (email == null || password == null) {
    return Response.json(statusCode: 400, body: {'error': 'Missing credentials'});
  }

  final result = await auth.login(email: email, password: password);
  if (result == null) {
    return Response.json(statusCode: 401, body: {'error': 'Invalid credentials'});
  }

  return Response.json(body: {
    'user': result.user.public.toJson(),
    'accessToken': result.accessToken,
    'refreshToken': result.refreshToken,
  });
}

Future<Response> _refresh(AuthService auth, Map<String, dynamic> body) async {
  final refreshToken = body['refreshToken'] as String?;
  if (refreshToken == null) {
    return Response.json(statusCode: 400, body: {'error': 'Refresh token required'});
  }

  final newAccessToken = auth.refreshAccessToken(refreshToken);
  if (newAccessToken == null) {
    return Response.json(statusCode: 401, body: {'error': 'Invalid refresh token'});
  }

  return Response.json(body: {'accessToken': newAccessToken});
}
```

Buat `lib/routes/tasks.dart`:
```dart
import 'dart:convert';
import 'package:dart_frog/dart_frog.dart';
import 'package:shared/shared.dart';
import '../repositories/task_repository.dart';

Future<Response> onRequest(RequestContext context) async {
  final userId = context.read<String>(); // dari auth middleware
  final repo = context.read<TaskRepository>();
  
  return switch (context.request.method) {
    HttpMethod.get => _getTasks(context, repo, userId),
    HttpMethod.post => _createTask(context, repo, userId),
    HttpMethod.patch => _updateTask(context, repo, userId),
    HttpMethod.delete => _deleteTask(context, repo, userId),
    _ => Response.json(statusCode: 405, body: {'error': 'Method not allowed'}),
  };
}

Future<Response> _getTasks(RequestContext context, TaskRepository repo, String userId) async {
  final completed = context.request.uri.queryParameters['completed'];
  final bool? isCompleted = completed == 'true' ? true : completed == 'false' ? false : null;
  
  final tasks = await repo.getTasks(userId, isCompleted: isCompleted);
  return Response.json(body: {'tasks': tasks.map((t) => t.toJson()).toList()});
}

Future<Response> _createTask(RequestContext context, TaskRepository repo, String userId) async {
  final body = await context.request.json() as Map<String, dynamic>;
  
  final title = body['title'] as String?;
  if (title == null || title.trim().isEmpty) {
    return Response.json(statusCode: 400, body: {'error': 'Title required'});
  }

  final task = Task.create(
    title: title,
    description: body['description'] as String?,
    priority: body['priority'] as String? ?? 'medium',
    dueDate: body['dueDate'] != null ? DateTime.parse(body['dueDate'] as String) : null,
    categoryId: body['categoryId'] as String?,
    tagIds: (body['tagIds'] as List?)?.cast<String>() ?? [],
    userId: userId,
  );

  final created = await repo.createTask(TasksCompanion.insert(
    id: task.id,
    title: task.title,
    description: Value(task.description),
    priority: task.priority,
    dueDate: Value(task.dueDate),
    categoryId: Value(task.categoryId),
    userId: task.userId,
  ));

  return Response.json(statusCode: 201, body: created.toJson());
}

Future<Response> _updateTask(RequestContext context, TaskRepository repo, String userId) async {
  final taskId = context.request.uri.pathSegments.last;
  final body = await context.request.json() as Map<String, dynamic>;
  
  final companion = TasksCompanion(
    title: body['title'] != null ? Value(body['title'] as String) : const Value.absent(),
    description: body['description'] != null ? Value(body['description'] as String) : const Value.absent(),
    isCompleted: body['isCompleted'] != null ? Value(body['isCompleted'] as bool) : const Value.absent(),
    priority: body['priority'] != null ? Value(body['priority'] as String) : const Value.absent(),
    dueDate: body['dueDate'] != null ? Value(DateTime.parse(body['dueDate'] as String)) : const Value.absent(),
    categoryId: body['categoryId'] != null ? Value(body['categoryId'] as String) : const Value.absent(),
    updatedAt: Value(DateTime.now()),
  );

  final success = await repo.updateTask(taskId, userId, companion);
  if (!success) {
    return Response.json(statusCode: 404, body: {'error': 'Task not found'});
  }

  final task = await repo.getTask(taskId, userId);
  return Response.json(body: task!.toJson());
}

Future<Response> _deleteTask(RequestContext context, TaskRepository repo, String userId) async {
  final taskId = context.request.uri.pathSegments.last;
  final deleted = await repo.deleteTask(taskId, userId);
  if (deleted == 0) {
    return Response.json(statusCode: 404, body: {'error': 'Task not found'});
  }
  return Response.json(body: {'success': true});
}
```

---

## Step 4: Jalankan PostgreSQL Lokal dengan Docker

Buat `docker-compose.yml` di root project:
```yaml
version: '3.8'
services:
  postgres:
    image: postgres:16-alpine
    environment:
      POSTGRES_DB: taskmanager
      POSTGRES_USER: postgres
      POSTGRES_PASSWORD: postgres
    ports:
      - "5432:5432"
    volumes:
      - postgres_data:/var/lib/postgresql/data
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U postgres"]
      interval: 5s
      timeout: 5s
      retries: 5

volumes:
  postgres_data:
```

Jalankan:
```bash
docker-compose up -d
```

Tunggu hingga healthy (`docker-compose ps`).

---

## Step 5: Run Backend

Buat `.env` di `apps/backend`:
```env
DATABASE_URL=postgres://postgres:postgres@localhost:5432/taskmanager
JWT_SECRET=your-super-secret-jwt-key-change-in-production
PORT=8080
```

Jalankan migrasi (Drift otomatis buat tabel saat pertama kali connect):
```bash
cd apps/backend
dart_frog dev
```

Backend berjalan di `http://localhost:8080`.

Test register:
```bash
curl -X POST http://localhost:8080/auth/register \
  -H "Content-Type: application/json" \
  -d '{"email":"test@example.com","password":"secret123","name":"Test User"}'
```

Test login:
```bash
curl -X POST http://localhost:8080/auth/login \
  -H "Content-Type: application/json" \
  -d '{"email":"test@example.com","password":"secret123"}'
```

Simpan `accessToken` dari response.

Test create task:
```bash
curl -X POST http://localhost:8080/api/tasks \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer YOUR_ACCESS_TOKEN" \
  -d '{"title":"Belajar Full-Stack Flutter","priority":"high"}'
```

---

## Step 6: Setup Frontend Flutter

```bash
cd apps/frontend
flutter create . --org com.ahsai.taskmanager --project-name task_manager_frontend
```

Edit `pubspec.yaml`:
```yaml
name: task_manager_frontend
description: Task Manager Full-Stack Flutter App
version: 1.0.0+1
environment:
  sdk: '>=3.3.0 <4.0.0'
dependencies:
  flutter:
    sdk: flutter
  flutter_riverpod: ^2.4.9
  go_router: ^13.0.1
  freezed_annotation: ^2.4.1
  json_annotation: ^4.8.1
  dio: ^5.4.0
  flutter_secure_storage: ^9.0.0
  shared:
    path: ../../packages/shared
  intl: ^0.19.0
dev_dependencies:
  flutter_test:
    sdk: flutter
  flutter_lints: ^3.0.1
  build_runner: ^2.4.7
  freezed: ^2.4.6
  json_serializable: ^6.7.1
  riverpod_generator: ^2.3.9
  custom_lint: ^0.6.0
  riverpod_lint: ^2.3.7
flutter:
  uses-material-design: true
```

Generate code:
```bash
flutter pub get
dart run build_runner build --delete-conflicting-outputs
```

---

## Struktur Project Akhir

```
fullstack_task_manager/
├── melos.yaml
├── docker-compose.yml
├── apps/
│   ├── backend/
│   │   ├── lib/
│   │   │   ├── main.dart
│   │   │   ├── routes/
│   │   │   │   ├── auth.dart
│   │   │   │   └── tasks.dart
│   │   │   ├── middleware/
│   │   │   │   └── auth_middleware.dart
│   │   │   ├── services/
│   │   │   │   └── auth_service.dart
│   │   │   ├── repositories/
│   │   │   │   ├── user_repository.dart
│   │   │   │   └── task_repository.dart
│   │   │   └── db/
│   │   │       ├── database.dart
│   │   │       └── schema/tables.dart
│   │   ├── pubspec.yaml
│   │   └── .env
│   └── frontend/
│       ├── lib/
│       │   ├── main.dart
│       │   ├── core/
│       │   ├── features/
│       │   └── shared/
│       └── pubspec.yaml
└── packages/
    └── shared/
        ├── lib/
        │   └── src/models/
        │       ├── task.dart
        │       ├── category.dart
        │       └── user.dart
        └── pubspec.yaml
```

---

## Kesimpulan Part 1

Di artikel ini kita sudah:
1. ✅ Setup **Melos monorepo** untuk share code
2. ✅ Buat **Shared Package** dengan Freezed models (Task, Category, User)
3. ✅ Setup **Dart Frog backend** dengan Drift ORM + PostgreSQL
4. ✅ Implement **Auth Service** (Register, Login, JWT Access + Refresh Token)
5. ✅ Buat **Repository Pattern** untuk Task
6. ✅ Setup **Middleware** auth & logging
7. ✅ Jalankan **PostgreSQL via Docker**
8. ✅ Test API dengan `curl`

---

## Next: Part 2 - Frontend Architecture & State Management

Artikel selanjutnya kita akan:
- Setup **Riverpod + GoRouter** di Flutter
- Buat **Auth Flow** (Splash → Login/Register → Home)
- Implement **API Client** dengan Dio + Interceptor (auto refresh token)
- Buat **Task List UI** dengan real-time WebSocket

---

**Coba sendiri!** Clone repo, jalankan `docker-compose up -d`, lalu `melos bootstrap` dan `melos backend:dev`. Share ke sosial media dan tag **@ahsai001** 🚀