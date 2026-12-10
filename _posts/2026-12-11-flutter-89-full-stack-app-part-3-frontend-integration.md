---
layout: post
title: "Flutter #89: Full-Stack App Part 3 - Frontend Integration & State Management"
date: 2026-12-11 07:00:00 +0700
categories: [flutter]
tags: [flutter, dart, tutorial, indonesia]
---

Kita sudah sampai di **artikel ke-89** dari seri 90 hari Flutter! 🎉

Di artikel sebelumnya (#87 dan #88), kita sudah membangun **backend API lengkap** dengan:
- Database schema (PostgreSQL + Prisma)
- REST API endpoints (Express.js + TypeScript)
- Authentication dengan JWT
- CRUD operations untuk Users, Posts, Comments

Sekarang saatnya **mengintegrasikan frontend Flutter** dengan backend tersebut. Kita akan membangun aplikasi full-stack yang sepenuhnya fungsional dengan state management yang proper, error handling, dan UX yang smooth.

---

## Arsitektur Frontend yang Akan Kita Bangun

```
lib/
├── main.dart                    # Entry point & provider setup
├── config/
│   ├── api_config.dart         # Base URL, endpoints, interceptors
│   └── theme.dart              # App theme
├── models/
│   ├── user.dart               # User model + fromJson/toJson
│   ├── post.dart               # Post model
│   └── comment.dart            # Comment model
├── services/
│   ├── api_service.dart        # HTTP client dengan Dio
│   ├── auth_service.dart       # Token management, login/register
│   ├── post_service.dart       # Post CRUD operations
│   └── storage_service.dart    # Secure storage untuk token
├── providers/
│   ├── auth_provider.dart      # Auth state management
│   ├── post_provider.dart      # Posts state management
│   └── comment_provider.dart   # Comments state management
├── screens/
│   ├── auth/
│   │   ├── login_screen.dart
│   │   └── register_screen.dart
│   ├── home/
│   │   ├── home_screen.dart
│   │   ├── create_post_screen.dart
│   │   └── post_detail_screen.dart
│   └── profile/
│       └── profile_screen.dart
├── widgets/
│   ├── post_card.dart
│   ├── comment_list.dart
│   ├── loading_indicator.dart
│   └── error_widget.dart
└── utils/
    ├── constants.dart
    └── validators.dart
```

---

## 1. Setup Dependencies & Configuration

### pubspec.yaml

```yaml
dependencies:
  flutter:
    sdk: flutter
  provider: ^6.1.1
  dio: ^5.4.0
  flutter_secure_storage: ^9.0.0
  go_router: ^13.0.0
  intl: ^0.19.0
  cached_network_image: ^3.3.0
  pull_to_refresh: ^2.0.0
  image_picker: ^1.0.7
  permission_handler: ^11.1.0
```

### config/api_config.dart

```dart
class ApiConfig {
  // Ganti dengan IP/localhost backend kamu
  static const String baseUrl = 'http://10.0.2.2:3000/api'; // Android emulator
  // static const String baseUrl = 'http://localhost:3000/api'; // iOS simulator
  // static const String baseUrl = 'https://api.yourdomain.com/api'; // Production
  
  static const Duration connectTimeout = Duration(seconds: 30);
  static const Duration receiveTimeout = Duration(seconds: 30);
  
  // Endpoints
  static const String authLogin = '/auth/login';
  static const String authRegister = '/auth/register';
  static const String authMe = '/auth/me';
  static const String posts = '/posts';
  static const String comments = '/comments';
  static const String users = '/users';
}
```

---

## 2. Models (Data Layer)

### models/user.dart

```dart
class User {
  final String id;
  final String email;
  final String username;
  final String? avatarUrl;
  final String? bio;
  final DateTime createdAt;
  final int followersCount;
  final int followingCount;

  User({
    required this.id,
    required this.email,
    required this.username,
    this.avatarUrl,
    this.bio,
    required this.createdAt,
    required this.followersCount,
    required this.followingCount,
  });

  factory User.fromJson(Map<String, dynamic> json) {
    return User(
      id: json['id'] as String,
      email: json['email'] as String,
      username: json['username'] as String,
      avatarUrl: json['avatarUrl'] as String?,
      bio: json['bio'] as String?,
      createdAt: DateTime.parse(json['createdAt'] as String),
      followersCount: json['followersCount'] as int? ?? 0,
      followingCount: json['followingCount'] as int? ?? 0,
    );
  }

  Map<String, dynamic> toJson() => {
    'id': id,
    'email': email,
    'username': username,
    'avatarUrl': avatarUrl,
    'bio': bio,
    'createdAt': createdAt.toIso8601String(),
    'followersCount': followersCount,
    'followingCount': followingCount,
  };

  User copyWith({
    String? username,
    String? avatarUrl,
    String? bio,
    int? followersCount,
    int? followingCount,
  }) {
    return User(
      id: id,
      email: email,
      username: username ?? this.username,
      avatarUrl: avatarUrl ?? this.avatarUrl,
      bio: bio ?? this.bio,
      createdAt: createdAt,
      followersCount: followersCount ?? this.followersCount,
      followingCount: followingCount ?? this.followingCount,
    );
  }
}
```

### models/post.dart

```dart
class Post {
  final String id;
  final String content;
  final String? imageUrl;
  final User author;
  final int likesCount;
  final int commentsCount;
  final bool isLiked;
  final DateTime createdAt;
  final DateTime updatedAt;

  Post({
    required this.id,
    required this.content,
    this.imageUrl,
    required this.author,
    required this.likesCount,
    required this.commentsCount,
    required this.isLiked,
    required this.createdAt,
    required this.updatedAt,
  });

  factory Post.fromJson(Map<String, dynamic> json) {
    return Post(
      id: json['id'] as String,
      content: json['content'] as String,
      imageUrl: json['imageUrl'] as String?,
      author: User.fromJson(json['author'] as Map<String, dynamic>),
      likesCount: json['likesCount'] as int? ?? 0,
      commentsCount: json['commentsCount'] as int? ?? 0,
      isLiked: json['isLiked'] as bool? ?? false,
      createdAt: DateTime.parse(json['createdAt'] as String),
      updatedAt: DateTime.parse(json['updatedAt'] as String),
    );
  }

  Map<String, dynamic> toJson() => {
    'id': id,
    'content': content,
    'imageUrl': imageUrl,
    'author': author.toJson(),
    'likesCount': likesCount,
    'commentsCount': commentsCount,
    'isLiked': isLiked,
    'createdAt': createdAt.toIso8601String(),
    'updatedAt': updatedAt.toIso8601String(),
  };

  Post copyWith({
    String? content,
    String? imageUrl,
    int? likesCount,
    int? commentsCount,
    bool? isLiked,
  }) {
    return Post(
      id: id,
      content: content ?? this.content,
      imageUrl: imageUrl ?? this.imageUrl,
      author: author,
      likesCount: likesCount ?? this.likesCount,
      commentsCount: commentsCount ?? this.commentsCount,
      isLiked: isLiked ?? this.isLiked,
      createdAt: createdAt,
      updatedAt: DateTime.now(),
    );
  }
}
```

---

## 3. Services (Network Layer)

### services/api_service.dart

```dart
import 'package:dio/dio.dart';
import 'package:flutter_secure_storage/flutter_secure_storage.dart';
import '../config/api_config.dart';

class ApiService {
  final Dio _dio;
  final FlutterSecureStorage _storage = const FlutterSecureStorage();

  ApiService() : _dio = Dio(BaseOptions(
    baseUrl: ApiConfig.baseUrl,
    connectTimeout: ApiConfig.connectTimeout,
    receiveTimeout: ApiConfig.receiveTimeout,
    headers: {'Content-Type': 'application/json'},
  )) {
    _setupInterceptors();
  }

  Dio get dio => _dio;

  void _setupInterceptors() {
    // Request interceptor - tambahkan auth token
    _dio.interceptors.add(InterceptorsWrapper(
      onRequest: (options, handler) async {
        final token = await _storage.read(key: 'access_token');
        if (token != null) {
          options.headers['Authorization'] = 'Bearer $token';
        }
        handler.next(options);
      },
      onError: (error, handler) async {
        // Handle 401 - token expired, coba refresh
        if (error.response?.statusCode == 401) {
          final refreshed = await _tryRefreshToken();
          if (refreshed) {
            // Retry request dengan token baru
            final token = await _storage.read(key: 'access_token');
            error.requestOptions.headers['Authorization'] = 'Bearer $token';
            final response = await _dio.fetch(error.requestOptions);
            return handler.resolve(response);
          }
        }
        handler.next(error);
      },
    ));

    // Logging interceptor (hanya di debug mode)
    _dio.interceptors.add(LogInterceptor(
      requestBody: true,
      responseBody: true,
      requestHeader: false,
      responseHeader: false,
    ));
  }

  Future<bool> _tryRefreshToken() async {
    try {
      final refreshToken = await _storage.read(key: 'refresh_token');
      if (refreshToken == null) return false;

      final response = await _dio.post('/auth/refresh', data: {
        'refreshToken': refreshToken,
      });

      if (response.data['accessToken'] != null) {
        await _storage.write(key: 'access_token', value: response.data['accessToken']);
        await _storage.write(key: 'refresh_token', value: response.data['refreshToken']);
        return true;
      }
    } catch (e) {
      // Clear tokens jika refresh gagal
      await clearTokens();
    }
    return false;
  }

  Future<void> saveTokens(String accessToken, String refreshToken) async {
    await _storage.write(key: 'access_token', value: accessToken);
    await _storage.write(key: 'refresh_token', value: refreshToken);
  }

  Future<void> clearTokens() async {
    await _storage.delete(key: 'access_token');
    await _storage.delete(key: 'refresh_token');
  }

  Future<String?> getAccessToken() async {
    return await _storage.read(key: 'access_token');
  }

  Future<bool> isLoggedIn() async {
    final token = await _storage.read(key: 'access_token');
    return token != null;
  }
}
```

### services/auth_service.dart

```dart
import '../models/user.dart';
import 'api_service.dart';

class AuthService {
  final ApiService _apiService;

  AuthService(this._apiService);

  Future<AuthResult> login(String email, String password) async {
    try {
      final response = await _apiService.dio.post(
        ApiConfig.authLogin,
        data: {'email': email, 'password': password},
      );

      final accessToken = response.data['accessToken'] as String;
      final refreshToken = response.data['refreshToken'] as String;
      final userData = response.data['user'] as Map<String, dynamic>;

      await _apiService.saveTokens(accessToken, refreshToken);

      return AuthResult.success(User.fromJson(userData));
    } on DioException catch (e) {
      return AuthResult.failure(_handleError(e));
    } catch (e) {
      return AuthResult.failure('Terjadi kesalahan: $e');
    }
  }

  Future<AuthResult> register(String email, String username, String password) async {
    try {
      final response = await _apiService.dio.post(
        ApiConfig.authRegister,
        data: {
          'email': email,
          'username': username,
          'password': password,
        },
      );

      final accessToken = response.data['accessToken'] as String;
      final refreshToken = response.data['refreshToken'] as String;
      final userData = response.data['user'] as Map<String, dynamic>;

      await _apiService.saveTokens(accessToken, refreshToken);

      return AuthResult.success(User.fromJson(userData));
    } on DioException catch (e) {
      return AuthResult.failure(_handleError(e));
    } catch (e) {
      return AuthResult.failure('Terjadi kesalahan: $e');
    }
  }

  Future<User?> getCurrentUser() async {
    try {
      final response = await _apiService.dio.get(ApiConfig.authMe);
      return User.fromJson(response.data as Map<String, dynamic>);
    } catch (e) {
      return null;
    }
  }

  Future<void> logout() async {
    await _apiService.clearTokens();
  }

  String _handleError(DioException e) {
    if (e.response?.data != null) {
      return e.response?.data['message'] as String? ?? 'Login gagal';
    }
    switch (e.type) {
      case DioExceptionType.connectionTimeout:
      case DioExceptionType.receiveTimeout:
      case DioExceptionType.sendTimeout:
        return 'Koneksi timeout. Periksa internet Anda.';
      case DioExceptionType.connectionError:
        return 'Tidak dapat terhubung ke server.';
      default:
        return 'Terjadi kesalahan jaringan.';
    }
  }
}

class AuthResult {
  final bool isSuccess;
  final User? user;
  final String? error;

  AuthResult._({required this.isSuccess, this.user, this.error});

  factory AuthResult.success(User user) => AuthResult._(isSuccess: true, user: user);
  factory AuthResult.failure(String error) => AuthResult._(isSuccess: false, error: error);
}
```

---

## 4. Providers (State Management)

### providers/auth_provider.dart

```dart
import 'package:flutter/foundation.dart';
import '../models/user.dart';
import '../services/auth_service.dart';

class AuthProvider extends ChangeNotifier {
  final AuthService _authService;
  
  User? _user;
  bool _isLoading = false;
  String? _error;

  AuthProvider(this._authService);

  User? get user => _user;
  bool get isLoading => _isLoading;
  String? get error => _error;
  bool get isAuthenticated => _user != null;

  Future<bool> login(String email, String password) async {
    _setLoading(true);
    _clearError();

    final result = await _authService.login(email, password);
    
    if (result.isSuccess) {
      _user = result.user;
      _setLoading(false);
      notifyListeners();
      return true;
    } else {
      _error = result.error;
      _setLoading(false);
      notifyListeners();
      return false;
    }
  }

  Future<bool> register(String email, String username, String password) async {
    _setLoading(true);
    _clearError();

    final result = await _authService.register(email, username, password);
    
    if (result.isSuccess) {
      _user = result.user;
      _setLoading(false);
      notifyListeners();
      return true;
    } else {
      _error = result.error;
      _setLoading(false);
      notifyListeners();
      return false;
    }
  }

  Future<void> loadUser() async {
    _setLoading(true);
    _user = await _authService.getCurrentUser();
    _setLoading(false);
    notifyListeners();
  }

  Future<void> logout() async {
    await _authService.logout();
    _user = null;
    notifyListeners();
  }

  void updateUser(User updatedUser) {
    _user = updatedUser;
    notifyListeners();
  }

  void _setLoading(bool loading) {
    _isLoading = loading;
    notifyListeners();
  }

  void _clearError() {
    _error = null;
  }

  void clearError() {
    _error = null;
    notifyListeners();
  }
}
```

### providers/post_provider.dart

```dart
import 'package:flutter/foundation.dart';
import '../models/post.dart';
import '../services/post_service.dart';

class PostProvider extends ChangeNotifier {
  final PostService _postService;
  
  List<Post> _posts = [];
  bool _isLoading = false;
  bool _isLoadingMore = false;
  String? _error;
  int _currentPage = 1;
  bool _hasMore = true;

  PostProvider(this._postService);

  List<Post> get posts => _posts;
  bool get isLoading => _isLoading;
  bool get isLoadingMore => _isLoadingMore;
  String? get error => _error;
  bool get hasMore => _hasMore;

  Future<void> fetchPosts({bool refresh = false}) async {
    if (refresh) {
      _currentPage = 1;
      _hasMore = true;
      _posts = [];
      _isLoading = true;
      _error = null;
      notifyListeners();
    } else if (_isLoadingMore || !_hasMore) {
      return;
    } else {
      _isLoadingMore = true;
      notifyListeners();
    }

    try {
      final newPosts = await _postService.getPosts(page: _currentPage);
      
      if (refresh) {
        _posts = newPosts;
      } else {
        _posts.addAll(newPosts);
      }
      
      _hasMore = newPosts.length >= 10; // assuming 10 per page
      _currentPage++;
      _error = null;
    } catch (e) {
      _error = e.toString();
    } finally {
      _isLoading = false;
      _isLoadingMore = false;
      notifyListeners();
    }
  }

  Future<bool> createPost(String content, {String? imageUrl}) async {
    try {
      final newPost = await _postService.createPost(content, imageUrl: imageUrl);
      _posts.insert(0, newPost);
      notifyListeners();
      return true;
    } catch (e) {
      _error = e.toString();
      notifyListeners();
      return false;
    }
  }

  Future<bool> likePost(String postId) async {
    final index = _posts.indexWhere((p) => p.id == postId);
    if (index == -1) return false;

    final post = _posts[index];
    final optimisticPost = post.copyWith(
      likesCount: post.isLiked ? post.likesCount - 1 : post.likesCount + 1,
      isLiked: !post.isLiked,
    );
    
    _posts[index] = optimisticPost;
    notifyListeners();

    try {
      await _postService.likePost(postId);
      return true;
    } catch (e) {
      // Rollback on error
      _posts[index] = post;
      notifyListeners();
      return false;
    }
  }

  Future<bool> deletePost(String postId) async {
    try {
      await _postService.deletePost(postId);
      _posts.removeWhere((p) => p.id == postId);
      notifyListeners();
      return true;
    } catch (e) {
      _error = e.toString();
      notifyListeners();
      return false;
    }
  }

  void clearError() {
    _error = null;
    notifyListeners();
  }
}
```

---

## 5. Screens (UI Layer)

### screens/auth/login_screen.dart

```dart
import 'package:flutter/material.dart';
import 'package:provider/provider.dart';
import '../../providers/auth_provider.dart';
import '../../utils/validators.dart';
import '../../widgets/loading_indicator.dart';

class LoginScreen extends StatefulWidget {
  const LoginScreen({super.key});

  @override
  State<LoginScreen> createState() => _LoginScreenState();
}

class _LoginScreenState extends State<LoginScreen> {
  final _formKey = GlobalKey<FormState>();
  final _emailController = TextEditingController();
  final _passwordController = TextEditingController();
  bool _obscurePassword = true;

  @override
  void dispose() {
    _emailController.dispose();
    _passwordController.dispose();
    super.dispose();
  }

  Future<void> _handleLogin() async {
    if (!_formKey.currentState!.validate()) return;

    final authProvider = context.read<AuthProvider>();
    final success = await authProvider.login(
      _emailController.text.trim(),
      _passwordController.text,
    );

    if (success && mounted) {
      Navigator.of(context).pushReplacementNamed('/home');
    }
  }

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      body: SafeArea(
        child: Center(
          child: SingleChildScrollView(
            padding: const EdgeInsets.all(24),
            child: Form(
              key: _formKey,
              child: Column(
                mainAxisAlignment: MainAxisAlignment.center,
                crossAxisAlignment: CrossAxisAlignment.stretch,
                children: [
                  const Icon(Icons.chat_bubble_outline, size: 80, color: Colors.blue),
                  const SizedBox(height: 16),
                  Text(
                    'Selamat Datang Kembali',
                    style: Theme.of(context).textTheme.headlineMedium?.copyWith(
                      fontWeight: FontWeight.bold,
                    ),
                    textAlign: TextAlign.center,
                  ),
                  const SizedBox(height: 8),
                  Text(
                    'Login untuk melanjutkan',
                    style: Theme.of(context).textTheme.bodyLarge?.copyWith(
                      color: Colors.grey[600],
                    ),
                    textAlign: TextAlign.center,
                  ),
                  const SizedBox(height: 32),
                  TextFormField(
                    controller: _emailController,
                    keyboardType: TextInputType.emailAddress,
                    decoration: const InputDecoration(
                      labelText: 'Email',
                      prefixIcon: Icon(Icons.email_outlined),
                      border: OutlineInputBorder(),
                    ),
                    validator: Validators.validateEmail,
                  ),
                  const SizedBox(height: 16),
                  TextFormField(
                    controller: _passwordController,
                    obscureText: _obscurePassword,
                    decoration: InputDecoration(
                      labelText: 'Password',
                      prefixIcon: const Icon(Icons.lock_outline),
                      suffixIcon: IconButton(
                        icon: Icon(_obscurePassword ? Icons.visibility_off : Icons.visibility),
                        onPressed: () => setState(() => _obscurePassword = !_obscurePassword),
                      ),
                      border: const OutlineInputBorder(),
                    ),
                    validator: Validators.validatePassword,
                  ),
                  const SizedBox(height: 24),
                  Consumer<AuthProvider>(
                    builder: (context, auth, _) {
                      if (auth.error != null) {
                        return Padding(
                          padding: const EdgeInsets.only(bottom: 16),
                          child: Text(
                            auth.error!,
                            style: const TextStyle(color: Colors.red),
                            textAlign: TextAlign.center,
                          ),
                        );
                      }
                      return const SizedBox.shrink();
                    },
                  ),
                  Consumer<AuthProvider>(
                    builder: (context, auth, _) {
                      return SizedBox(
                        height: 50,
                        child: ElevatedButton(
                          onPressed: auth.isLoading ? null : _handleLogin,
                          child: auth.isLoading
                              ? const LoadingIndicator(size: 24)
                              : const Text('Login', style: TextStyle(fontSize: 16)),
                        ),
                      );
                    },
                  ),
                  const SizedBox(height: 16),
                  Row(
                    mainAxisAlignment: MainAxisAlignment.center,
                    children: [
                      const Text('Belum punya akun? '),
                      TextButton(
                        onPressed: () => Navigator.pushNamed(context, '/register'),
                        child: const Text('Daftar'),
                      ),
                    ],
                  ),
                ],
              ),
            ),
          ),
        ),
      ),
    );
  }
}
```

### screens/home/home_screen.dart

```dart
import 'package:flutter/material.dart';
import 'package:provider/provider.dart';
import 'package:pull_to_refresh/pull_to_refresh.dart';
import '../../providers/auth_provider.dart';
import '../../providers/post_provider.dart';
import '../../widgets/post_card.dart';
import '../../widgets/loading_indicator.dart';
import '../../widgets/error_widget.dart';
import '../auth/login_screen.dart';
import 'create_post_screen.dart';
import 'post_detail_screen.dart';

class HomeScreen extends StatefulWidget {
  const HomeScreen({super.key});

  @override
  State<HomeScreen> createState() => _HomeScreenState();
}

class _HomeScreenState extends State<HomeScreen> {
  final RefreshController _refreshController = RefreshController(initialRefresh: false);

  @override
  void initState() {
    super.initState();
    WidgetsBinding.instance.addPostFrameCallback((_) {
      context.read<PostProvider>().fetchPosts(refresh: true);
    });
  }

  @override
  void dispose() {
    _refreshController.dispose();
    super.dispose();
  }

  void _onRefresh() async {
    await context.read<PostProvider>().fetchPosts(refresh: true);
    _refreshController.refreshCompleted();
  }

  void _onLoading() async {
    await context.read<PostProvider>().fetchPosts();
    _refreshController.loadComplete();
  }

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(
        title: const Text('Feed'),
        actions: [
          IconButton(
            icon: const Icon(Icons.logout),
            onPressed: () async {
              await context.read<AuthProvider>().logout();
              if (mounted) {
                Navigator.of(context).pushAndRemoveUntil(
                  MaterialPageRoute(builder: (_) => const LoginScreen()),
                  (route) => false,
                );
              }
            },
          ),
        ],
      ),
      body: Consumer<PostProvider>(
        builder: (context, postProvider, _) {
          if (postProvider.isLoading && postProvider.posts.isEmpty) {
            return const Center(child: LoadingIndicator());
          }

          if (postProvider.error != null && postProvider.posts.isEmpty) {
            return CustomErrorWidget(
              message: postProvider.error!,
              onRetry: () => postProvider.fetchPosts(refresh: true),
            );
          }

          return SmartRefresher(
            controller: _refreshController,
            enablePullDown: true,
            enablePullUp: postProvider.hasMore,
            onRefresh: _onRefresh,
            onLoading: _onLoading,
            header: const WaterDropHeader(),
            footer: const ClassicFooter(
              loadingText: 'Memuat lebih banyak...',
              noDataText: 'Tidak ada post lain',
            ),
            child: ListView.builder(
              padding: const EdgeInsets.all(16),
              itemCount: postProvider.posts.length + (postProvider.isLoadingMore ? 1 : 0),
              itemBuilder: (context, index) {
                if (index == postProvider.posts.length) {
                  return const Center(
                    child: Padding(
                      padding: EdgeInsets.all(16),
                      child: LoadingIndicator(size: 24),
                    ),
                  );
                }

                final post = postProvider.posts[index];
                return PostCard(
                  post: post,
                  onTap: () => Navigator.pushNamed(
                    context,
                    '/post-detail',
                    arguments: post.id,
                  ),
                  onLike: () => postProvider.likePost(post.id),
                  onDelete: postProvider.user?.id == post.author.id
                      ? () => _showDeleteConfirmation(context, post.id, postProvider)
                      : null,
                );
              },
            ),
          );
        },
      ),
      floatingActionButton: FloatingActionButton(
        onPressed: () => Navigator.pushNamed(context, '/create-post'),
        child: const Icon(Icons.add),
      ),
    );
  }

  void _showDeleteConfirmation(BuildContext context, String postId, PostProvider provider) {
    showDialog(
      context: context,
      builder: (context) => AlertDialog(
        title: const Text('Hapus Post'),
        content: const Text('Apakah Anda yakin ingin menghapus post ini?'),
        actions: [
          TextButton(
            onPressed: () => Navigator.pop(context),
            child: const Text('Batal'),
          ),
          TextButton(
            onPressed: () {
              Navigator.pop(context);
              provider.deletePost(postId);
            },
            style: TextButton.styleFrom(foregroundColor: Colors.red),
            child: const Text('Hapus'),
          ),
        ],
      ),
    );
  }
}
```

### widgets/post_card.dart

```dart
import 'package:flutter/material.dart';
import 'package:cached_network_image/cached_network_image.dart';
import 'package:intl/intl.dart';
import '../../models/post.dart';

class PostCard extends StatelessWidget {
  final Post post;
  final VoidCallback onTap;
  final VoidCallback onLike;
  final VoidCallback? onDelete;

  const PostCard({
    super.key,
    required this.post,
    required this.onTap,
    required this.onLike,
    this.onDelete,
  });

  @override
  Widget build(BuildContext context) {
    return Card(
      margin: const EdgeInsets.only(bottom: 16),
      elevation: 2,
      shape: RoundedRectangleBorder(borderRadius: BorderRadius.circular(12)),
      child: InkWell(
        onTap: onTap,
        borderRadius: BorderRadius.circular(12),
        child: Padding(
          padding: const EdgeInsets.all(16),
          child: Column(
            crossAxisAlignment: CrossAxisAlignment.start,
            children: [
              // Header: Author info
              Row(
                children: [
                  CircleAvatar(
                    radius: 20,
                    backgroundImage: post.author.avatarUrl != null
                        ? CachedNetworkImageProvider(post.author.avatarUrl!)
                        : null,
                    child: post.author.avatarUrl == null
                        ? Text(post.author.username[0].toUpperCase())
                        : null,
                  ),
                  const SizedBox(width: 12),
                  Expanded(
                    child: Column(
                      crossAxisAlignment: CrossAxisAlignment.start,
                      children: [
                        Text(
                          post.author.username,
                          style: const TextStyle(
                            fontWeight: FontWeight.w600,
                            fontSize: 16,
                          ),
                        ),
                        Text(
                          DateFormat('dd MMM yyyy, HH:mm', 'id_ID').format(post.createdAt),
                          style: TextStyle(
                            color: Colors.grey[600],
                            fontSize: 12,
                          ),
                        ),
                      ],
                    ),
                  ),
                  if (onDelete != null)
                    PopupMenuButton<String>(
                      onSelected: (value) {
                        if (value == 'delete') onDelete!();
                      },
                      itemBuilder: (context) => [
                        const PopupMenuItem(
                          value: 'delete',
                          child: Row(
                            children: [
                              Icon(Icons.delete, color: Colors.red, size: 20),
                              SizedBox(width: 8),
                              Text('Hapus'),
                            ],
                          ),
                        ),
                      ],
                    ),
                ],
              ),
              const SizedBox(height: 12),
              // Content
              Text(
                post.content,
                style: const TextStyle(fontSize: 16, height: 1.5),
              ),
              // Image
              if (post.imageUrl != null) ...[
                const SizedBox(height: 12),
                ClipRRect(
                  borderRadius: BorderRadius.circular(8),
                  child: CachedNetworkImage(
                    imageUrl: post.imageUrl!,
                    width: double.infinity,
                    fit: BoxFit.cover,
                    placeholder: (context, url) => Container(
                      height: 200,
                      color: Colors.grey[200],
                      child: const Center(child: CircularProgressIndicator()),
                    ),
                    errorWidget: (context, url, error) => Container(
                      height: 200,
                      color: Colors.grey[200],
                      child: const Icon(Icons.error, color: Colors.red),
                    ),
                  ),
                ),
              ],
              const SizedBox(height: 12),
              // Actions
              Row(
                children: [
                  _ActionButton(
                    icon: post.isLiked ? Icons.favorite : Icons.favorite_border,
                    label: '${post.likesCount}',
                    color: post.isLiked ? Colors.red : Colors.grey[600]!,
                    onTap: onLike,
                  ),
                  const SizedBox(width: 16),
                  _ActionButton(
                    icon: Icons.chat_bubble_outline,
                    label: '${post.commentsCount}',
                    color: Colors.grey[600]!,
                    onTap: onTap,
                  ),
                  const Spacer(),
                  Text(
                    '${post.commentsCount} komentar',
                    style: TextStyle(color: Colors.grey[500], fontSize: 13),
                  ),
                ],
              ),
            ],
          ),
        ),
      ),
    );
  }
}

class _ActionButton extends StatelessWidget {
  final IconData icon;
  final String label;
  final Color color;
  final VoidCallback onTap;

  const _ActionButton({
    required this.icon,
    required this.label,
    required this.color,
    required this.onTap,
  });

  @override
  Widget build(BuildContext context) {
    return InkWell(
      onTap: onTap,
      borderRadius: BorderRadius.circular(20),
      child: Padding(
        padding: const EdgeInsets.symmetric(horizontal: 12, vertical: 8),
        child: Row(
          mainAxisSize: MainAxisSize.min,
          children: [
            Icon(icon, color: color, size: 20),
            const SizedBox(width: 6),
            Text(label, style: TextStyle(color: color, fontWeight: FontWeight.w500)),
          ],
        ),
      ),
    );
  }
}
```

---

## 6. Routing & Main Entry Point

### main.dart

```dart
import 'package:flutter/material.dart';
import 'package:provider/provider.dart';
import 'package:go_router/go_router.dart';
import 'config/api_config.dart';
import 'config/theme.dart';
import 'services/api_service.dart';
import 'services/auth_service.dart';
import 'services/post_service.dart';
import 'providers/auth_provider.dart';
import 'providers/post_provider.dart';
import 'screens/auth/login_screen.dart';
import 'screens/auth/register_screen.dart';
import 'screens/home/home_screen.dart';
import 'screens/home/create_post_screen.dart';
import 'screens/home/post_detail_screen.dart';
import 'screens/profile/profile_screen.dart';

void main() {
  runApp(const MyApp());
}

final _router = GoRouter(
  initialLocation: '/login',
  routes: [
    GoRoute(
      path: '/login',
      builder: (context, state) => const LoginScreen(),
    ),
    GoRoute(
      path: '/register',
      builder: (context, state) => const RegisterScreen(),
    ),
    GoRoute(
      path: '/home',
      builder: (context, state) => const HomeScreen(),
    ),
    GoRoute(
      path: '/create-post',
      builder: (context, state) => const CreatePostScreen(),
    ),
    GoRoute(
      path: '/post-detail/:postId',
      builder: (context, state) => PostDetailScreen(
        postId: state.pathParameters['postId']!,
      ),
    ),
    GoRoute(
      path: '/profile/:userId',
      builder: (context, state) => ProfileScreen(
        userId: state.pathParameters['userId']!,
      ),
    ),
  ],
  redirect: (context, state) async {
    final authProvider = context.read<AuthProvider>();
    final isLoggedIn = authProvider.isAuthenticated;
    final isAuthRoute = state.matchedLocation == '/login' || 
                       state.matchedLocation == '/register';
    
    if (!isLoggedIn && !isAuthRoute) {
      return '/login';
    }
    if (isLoggedIn && isAuthRoute) {
      return '/home';
    }
    return null;
  },
);

class MyApp extends StatelessWidget {
  const MyApp({super.key});

  @override
  Widget build(BuildContext context) {
    // Initialize services
    final apiService = ApiService();
    final authService = AuthService(apiService);
    final postService = PostService(apiService);

    return MultiProvider(
      providers: [
        ChangeNotifierProvider(create: (_) => AuthProvider(authService)..loadUser()),
        ChangeNotifierProvider(create: (_) => PostProvider(postService)),
      ],
      child: MaterialApp.router(
        title: 'FullStack Flutter App',
        theme: AppTheme.lightTheme,
        darkTheme: AppTheme.darkTheme,
        themeMode: ThemeMode.system,
        routerConfig: _router,
        debugShowCheckedModeBanner: false,
      ),
    );
  }
}
```

---

## 7. Error Handling & UX Best Practices

### widgets/error_widget.dart

```dart
import 'package:flutter/material.dart';

class CustomErrorWidget extends StatelessWidget {
  final String message;
  final VoidCallback onRetry;

  const CustomErrorWidget({
    super.key,
    required this.message,
    required this.onRetry,
  });

  @override
  Widget build(BuildContext context) {
    return Center(
      child: Padding(
        padding: const EdgeInsets.all(24),
        child: Column(
          mainAxisAlignment: MainAxisAlignment.center,
          children: [
            Icon(
              Icons.error_outline,
              size: 64,
              color: Colors.red[300],
            ),
            const SizedBox(height: 16),
            Text(
              'Oops! Terjadi Kesalahan',
              style: Theme.of(context).textTheme.headlineSmall?.copyWith(
                fontWeight: FontWeight.bold,
              ),
              textAlign: TextAlign.center,
            ),
            const SizedBox(height: 8),
            Text(
              message,
              style: TextStyle(color: Colors.grey[600]),
              textAlign: TextAlign.center,
            ),
            const SizedBox(height: 24),
            ElevatedButton.icon(
              onPressed: onRetry,
              icon: const Icon(Icons.refresh),
              label: const Text('Coba Lagi'),
            ),
          ],
        ),
      ),
    );
  }
}
```

### utils/validators.dart

```dart
class Validators {
  static String? validateEmail(String? value) {
    if (value == null || value.isEmpty) {
      return 'Email tidak boleh kosong';
    }
    final emailRegex = RegExp(r'^[\w-\.]+@([\w-]+\.)+[\w-]{2,4}$');
    if (!emailRegex.hasMatch(value)) {
      return 'Format email tidak valid';
    }
    return null;
  }

  static String? validatePassword(String? value) {
    if (value == null || value.isEmpty) {
      return 'Password tidak boleh kosong';
    }
    if (value.length < 6) {
      return 'Password minimal 6 karakter';
    }
    return null;
  }

  static String? validateUsername(String? value) {
    if (value == null || value.isEmpty) {
      return 'Username tidak boleh kosong';
    }
    if (value.length < 3) {
      return 'Username minimal 3 karakter';
    }
    final usernameRegex = RegExp(r'^[a-zA-Z0-9_]+$');
    if (!usernameRegex.hasMatch(value)) {
      return 'Username hanya boleh huruf, angka, dan underscore';
    }
    return null;
  }

  static String? validateRequired(String? value, String fieldName) {
    if (value == null || value.trim().isEmpty) {
      return '$fieldName tidak boleh kosong';
    }
    return null;
  }
}
```

---

## 8. Menjalankan & Testing

### Checklist Sebelum Run:

1. **Backend Running**: Pastikan Express.js backend jalan di port 3000
2. **Database**: PostgreSQL sudah migrasi (`npx prisma migrate deploy`)
3. **IP Address**: Update `ApiConfig.baseUrl`:
   - Android Emulator: `http://10.0.2.2:3000/api`
   - iOS Simulator: `http://localhost:3000/api`
   - Physical Device: `http://<YOUR_PC_IP>:3000/api`

### Running the App:

```bash
flutter pub get
flutter run
```

### Testing Checklist:

- [ ] Register user baru berhasil
- [ ] Login dengan kredensial yang benar
- [ ] Login dengan kredensial salah → error handling
- [ ] Fetch posts dari API
- [ ] Pull-to-refresh memuat ulang
- [ ] Infinite scroll load more
- [ ] Create post dengan gambar
- [ ] Like/unlike post (optimistic UI)
- [ ] Delete post sendiri
- [ ] Logout & clear tokens
- [ ] Token refresh otomatis saat expired
- [ ] Offline handling (coba matikan internet)

---

## Kesimpulan

Dalam artikel ini kita telah membangun **frontend Flutter lengkap** yang terintegrasi dengan backend Express.js:

| Fitur | Implementasi |
|-------|--------------|
| **State Management** | Provider pattern dengan optimistic updates |
| **Network** | Dio + Interceptors (auth, logging, token refresh) |
| **Storage** | Flutter Secure Storage untuk JWT tokens |
| **Routing** | GoRouter dengan auth guards |
| **UI** | Material 3, pull-to-refresh, infinite scroll |
| **Error Handling** | Global error widget, retry mechanism |
| **Models** | Type-safe dari JSON dengan copyWith |

**Next Step (Artikel #90)**: Kita akan melengkapi dengan:
- Unit & Widget Testing
- CI/CD Pipeline dengan GitHub Actions
- Build APK/AAB untuk Play Store
- Deployment ke production

---

Coba sendiri! Share ke sosial media dan tag @ahsai001 🚀