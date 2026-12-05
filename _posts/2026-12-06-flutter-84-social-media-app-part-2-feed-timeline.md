---
layout: post
title: "Flutter #84: Social Media App Part 2 — Feed & Timeline"
date: 2026-12-06 07:00:00 +0700
categories: [flutter]
tags: [flutter, dart, tutorial, indonesia]
---

Hai Flutter developers! 👋

Masuk ke **Part 2** dari seri Social Media App. Di [Part 1](/2026/12/05/flutter-83-social-media-app-part-1-setup/), kita sudah setup project, auth flow (login/register), dan struktur folder *clean architecture* dengan **Riverpod** untuk state management.

Hari ini kita bangun **Feed & Timeline** — jantung dari aplikasi sosial media. Kita akan cover:
- Model data `Post` & `Comment`
- Repository pattern untuk posts
- Feed screen dengan `ListView.builder` + pagination
- Create post dialog (text + image picker)
- Like & comment interactions (optimistic UI)
- Pull-to-refresh & infinite scroll

---

## 1. Model Data: Post & Comment

Buat file `lib/features/feed/domain/entities/post.dart`:

```dart
// lib/features/feed/domain/entities/post.dart
import 'package:equatable/equatable.dart';

class Post extends Equatable {
  final String id;
  final String userId;
  final String username;
  final String userAvatar;
  final String content;
  final List<String> imageUrls;
  final int likeCount;
  final int commentCount;
  final bool isLiked;
  final DateTime createdAt;

  const Post({
    required this.id,
    required this.userId,
    required this.username,
    required this.userAvatar,
    required this.content,
    this.imageUrls = const [],
    required this.likeCount,
    required this.commentCount,
    required this.isLiked,
    required this.createdAt,
  });

  Post copyWith({
    String? id,
    String? userId,
    String? username,
    String? userAvatar,
    String? content,
    List<String>? imageUrls,
    int? likeCount,
    int? commentCount,
    bool? isLiked,
    DateTime? createdAt,
  }) {
    return Post(
      id: id ?? this.id,
      userId: userId ?? this.userId,
      username: username ?? this.username,
      userAvatar: userAvatar ?? this.userAvatar,
      content: content ?? this.content,
      imageUrls: imageUrls ?? this.imageUrls,
      likeCount: likeCount ?? this.likeCount,
      commentCount: commentCount ?? this.commentCount,
      isLiked: isLiked ?? this.isLiked,
      createdAt: createdAt ?? this.createdAt,
    );
  }

  @override
  List<Object?> get props => [
    id, userId, username, userAvatar, content,
    imageUrls, likeCount, commentCount, isLiked, createdAt,
  ];
}

class Comment extends Equatable {
  final String id;
  final String postId;
  final String userId;
  final String username;
  final String userAvatar;
  final String content;
  final DateTime createdAt;

  const Comment({
    required this.id,
    required this.postId,
    required this.userId,
    required this.username,
    required this.userAvatar,
    required this.content,
    required this.createdAt,
  });

  @override
  List<Object?> get props => [
    id, postId, userId, username, userAvatar, content, createdAt,
  ];
}
```

> **Tip:** Pakai `Equatable` biar comparison object jadi gampang (penting buat Riverpod `stateNotifier` & testing).

---

## 2. Repository Interface & Implementation

Interface di `lib/features/feed/domain/repositories/feed_repository.dart`:

```dart
// lib/features/feed/domain/repositories/feed_repository.dart
import 'package:dartz/dartz.dart';
import 'package:my_social_app/features/feed/domain/entities/post.dart';
import 'package:my_social_app/core/errors/failures.dart';

abstract class FeedRepository {
  Future<Either<Failure, List<Post>>> getFeed({
    required int page,
    required int limit,
  });

  Future<Either<Failure, Post>> createPost({
    required String content,
    required List<String> imageUrls,
  });

  Future<Either<Failure, void>> likePost(String postId);
  Future<Either<Failure, void>> unlikePost(String postId);
  Future<Either<Failure, List<Comment>>> getComments(String postId);
  Future<Either<Failure, Comment>> addComment({
    required String postId,
    required String content,
  });
}
```

Implementasi (mock dulu, nanti ganti ke Supabase/Firebase) di `lib/features/feed/data/repositories/feed_repository_impl.dart`:

```dart
// lib/features/feed/data/repositories/feed_repository_impl.dart
import 'package:dartz/dartz.dart';
import 'package:my_social_app/features/feed/domain/entities/post.dart';
import 'package:my_social_app/features/feed/domain/repositories/feed_repository.dart';
import 'package:my_social_app/core/errors/failures.dart';

class FeedRepositoryImpl implements FeedRepository {
  // Mock data - replace with real API call
  final List<Post> _mockPosts = [
    Post(
      id: '1',
      userId: 'user_1',
      username: 'flutter_dev',
      userAvatar: 'https://i.pravatar.cc/150?u=flutter_dev',
      content: 'Flutter 3.24 released! 🎉 Hot reload faster than ever.',
      imageUrls: ['https://picsum.photos/seed/flutter324/600/400'],
      likeCount: 142,
      commentCount: 23,
      isLiked: false,
      createdAt: DateTime.now().subtract(const Duration(hours: 2)),
    ),
    Post(
      id: '2',
      userId: 'user_2',
      username: 'dart_lang',
      userAvatar: 'https://i.pravatar.cc/150?u=dart_lang',
      content: 'New Dart features: patterns, records, sealed classes. Game changer! 🚀',
      imageUrls: [],
      likeCount: 89,
      commentCount: 12,
      isLiked: true,
      createdAt: DateTime.now().subtract(const Duration(hours: 5)),
    ),
  ];

  @override
  Future<Either<Failure, List<Post>>> getFeed({
    required int page,
    required int limit,
  }) async {
    await Future.delayed(const Duration(milliseconds: 800)); // simulate network
    final start = (page - 1) * limit;
    final end = start + limit;
    final paginated = _mockPosts.skip(start).take(limit).toList();
    return Right(paginated);
  }

  @override
  Future<Either<Failure, Post>> createPost({
    required String content,
    required List<String> imageUrls,
  }) async {
    await Future.delayed(const Duration(milliseconds: 500));
    final newPost = Post(
      id: DateTime.now().millisecondsSinceEpoch.toString(),
      userId: 'current_user',
      username: 'you',
      userAvatar: 'https://i.pravatar.cc/150?u=you',
      content: content,
      imageUrls: imageUrls,
      likeCount: 0,
      commentCount: 0,
      isLiked: false,
      createdAt: DateTime.now(),
    );
    _mockPosts.insert(0, newPost);
    return Right(newPost);
  }

  @override
  Future<Either<Failure, void>> likePost(String postId) async {
    await Future.delayed(const Duration(milliseconds: 200));
    final index = _mockPosts.indexWhere((p) => p.id == postId);
    if (index != -1) {
      final post = _mockPosts[index];
      _mockPosts[index] = post.copyWith(
        likeCount: post.likeCount + 1,
        isLiked: true,
      );
    }
    return const Right(null);
  }

  @override
  Future<Either<Failure, void>> unlikePost(String postId) async {
    await Future.delayed(const Duration(milliseconds: 200));
    final index = _mockPosts.indexWhere((p) => p.id == postId);
    if (index != -1) {
      final post = _mockPosts[index];
      _mockPosts[index] = post.copyWith(
        likeCount: post.likeCount - 1,
        isLiked: false,
      );
    }
    return const Right(null);
  }

  @override
  Future<Either<Failure, List<Comment>>> getComments(String postId) async {
    await Future.delayed(const Duration(milliseconds: 400));
    return Right([
      Comment(
        id: 'c1',
        postId: postId,
        userId: 'user_3',
        username: 'commenter',
        userAvatar: 'https://i.pravatar.cc/150?u=commenter',
        content: 'Great post! Thanks for sharing.',
        createdAt: DateTime.now().subtract(const Duration(minutes: 30)),
      ),
    ]);
  }

  @override
  Future<Either<Failure, Comment>> addComment({
    required String postId,
    required String content,
  }) async {
    await Future.delayed(const Duration(milliseconds: 300));
    final comment = Comment(
      id: DateTime.now().millisecondsSinceEpoch.toString(),
      postId: postId,
      userId: 'current_user',
      username: 'you',
      userAvatar: 'https://i.pravatar.cc/150?u=you',
      content: content,
      createdAt: DateTime.now(),
    );
    // Update comment count on post
    final index = _mockPosts.indexWhere((p) => p.id == postId);
    if (index != -1) {
      final post = _mockPosts[index];
      _mockPosts[index] = post.copyWith(commentCount: post.commentCount + 1);
    }
    return Right(comment);
  }
}
```

---

## 3. Riverpod Providers (Feed Notifier)

State management feed pakai `StateNotifierProvider` + `AsyncValue` untuk loading/error handling.

`lib/features/feed/presentation/providers/feed_provider.dart`:

```dart
// lib/features/feed/presentation/providers/feed_provider.dart
import 'package:flutter_riverpod/flutter_riverpod.dart';
import 'package:my_social_app/features/feed/domain/entities/post.dart';
import 'package:my_social_app/features/feed/domain/repositories/feed_repository.dart';
import 'package:my_social_app/features/feed/data/repositories/feed_repository_impl.dart';

// Repository provider
final feedRepositoryProvider = Provider<FeedRepository>((ref) {
  return FeedRepositoryImpl();
});

// Feed state
class FeedState {
  final List<Post> posts;
  final int currentPage;
  final bool hasMore;
  final bool isLoading;
  final bool isLoadingMore;
  final String? error;

  const FeedState({
    this.posts = const [],
    this.currentPage = 1,
    this.hasMore = true,
    this.isLoading = false,
    this.isLoadingMore = false,
    this.error,
  });

  FeedState copyWith({
    List<Post>? posts,
    int? currentPage,
    bool? hasMore,
    bool? isLoading,
    bool? isLoadingMore,
    String? error,
  }) {
    return FeedState(
      posts: posts ?? this.posts,
      currentPage: currentPage ?? this.currentPage,
      hasMore: hasMore ?? this.hasMore,
      isLoading: isLoading ?? this.isLoading,
      isLoadingMore: isLoadingMore ?? this.isLoadingMore,
      error: error ?? this.error,
    );
  }
}

class FeedNotifier extends StateNotifier<FeedState> {
  final FeedRepository _repository;

  FeedNotifier(this._repository) : super(const FeedState()) {
    loadInitial();
  }

  Future<void> loadInitial() async {
    state = state.copyWith(isLoading: true, error: null);
    final result = await _repository.getFeed(page: 1, limit: 10);
    result.fold(
      (failure) => state = state.copyWith(
        isLoading: false,
        error: failure.message,
      ),
      (posts) => state = state.copyWith(
        isLoading: false,
        posts: posts,
        currentPage: 1,
        hasMore: posts.length >= 10,
      ),
    );
  }

  Future<void> loadMore() async {
    if (state.isLoadingMore || !state.hasMore) return;
    state = state.copyWith(isLoadingMore: true);
    final nextPage = state.currentPage + 1;
    final result = await _repository.getFeed(page: nextPage, limit: 10);
    result.fold(
      (failure) => state = state.copyWith(isLoadingMore: false),
      (posts) => state = state.copyWith(
        isLoadingMore: false,
        posts: [...state.posts, ...posts],
        currentPage: nextPage,
        hasMore: posts.length >= 10,
      ),
    );
  }

  Future<void> createPost(String content, List<String> images) async {
    final result = await _repository.createPost(
      content: content,
      imageUrls: images,
    );
    result.fold(
      (failure) => state = state.copyWith(error: failure.message),
      (newPost) => state = state.copyWith(
        posts: [newPost, ...state.posts],
      ),
    );
  }

  Future<void> toggleLike(Post post) async {
    // Optimistic UI update
    final updatedPost = post.copyWith(
      likeCount: post.isLiked ? post.likeCount - 1 : post.likeCount + 1,
      isLiked: !post.isLiked,
    );
    final newPosts = state.posts.map((p) => p.id == post.id ? updatedPost : p).toList();
    state = state.copyWith(posts: newPosts);

    // Actual API call
    final result = post.isLiked
        ? await _repository.unlikePost(post.id)
        : await _repository.likePost(post.id);

    result.fold(
      (failure) {
        // Rollback on error
        state = state.copyWith(posts: state.posts.map((p) => p.id == post.id ? post : p).toList());
      },
      (_) {}, // Success - already updated optimistically
    );
  }

  Future<void> refresh() async {
    state = const FeedState();
    await loadInitial();
  }
}

final feedProvider = StateNotifierProvider<FeedNotifier, FeedState>((ref) {
  final repo = ref.watch(feedRepositoryProvider);
  return FeedNotifier(repo);
});
```

---

## 4. Feed Screen UI

`lib/features/feed/presentation/screens/feed_screen.dart`:

```dart
// lib/features/feed/presentation/screens/feed_screen.dart
import 'package:flutter/material.dart';
import 'package:flutter_riverpod/flutter_riverpod.dart';
import 'package:my_social_app/features/feed/domain/entities/post.dart';
import 'package:my_social_app/features/feed/presentation/providers/feed_provider.dart';
import 'package:my_social_app/features/feed/presentation/widgets/post_card.dart';
import 'package:my_social_app/features/feed/presentation/widgets/create_post_dialog.dart';

class FeedScreen extends ConsumerStatefulWidget {
  const FeedScreen({super.key});

  @override
  ConsumerState<FeedScreen> createState() => _FeedScreenState();
}

class _FeedScreenState extends ConsumerState<FeedScreen> {
  final ScrollController _scrollController = ScrollController();

  @override
  void initState() {
    super.initState();
    _scrollController.addListener(_onScroll);
  }

  void _onScroll() {
    if (_scrollController.position.pixels >=
        _scrollController.position.maxScrollExtent - 200) {
      ref.read(feedProvider.notifier).loadMore();
    }
  }

  @override
  void dispose() {
    _scrollController.dispose();
    super.dispose();
  }

  @override
  Widget build(BuildContext context) {
    final feedState = ref.watch(feedProvider);

    return Scaffold(
      appBar: AppBar(
        title: const Text('Timeline'),
        centerTitle: true,
        actions: [
          IconButton(
            icon: const Icon(Icons.add),
            onPressed: () => _showCreatePostDialog(context),
          ),
        ],
      ),
      body: RefreshIndicator(
        onRefresh: () => ref.read(feedProvider.notifier).refresh(),
        child: feedState.isLoading && feedState.posts.isEmpty
            ? const Center(child: CircularProgressIndicator())
            : feedState.error != null && feedState.posts.isEmpty
                ? Center(
                    child: Column(
                      mainAxisAlignment: MainAxisAlignment.center,
                      children: [
                        Text('Error: ${feedState.error}'),
                        const SizedBox(height: 16),
                        ElevatedButton(
                          onPressed: () => ref.read(feedProvider.notifier).loadInitial(),
                          child: const Text('Coba Lagi'),
                        ),
                      ],
                    ),
                  )
                : ListView.builder(
                    controller: _scrollController,
                    padding: const EdgeInsets.symmetric(vertical: 8),
                    itemCount: feedState.posts.length + (feedState.isLoadingMore ? 1 : 0),
                    itemBuilder: (context, index) {
                      if (index == feedState.posts.length) {
                        return const Center(
                          child: Padding(
                            padding: EdgeInsets.all(16),
                            child: CircularProgressIndicator(),
                          ),
                        );
                      }
                      final post = feedState.posts[index];
                      return PostCard(
                        post: post,
                        onLike: () => ref.read(feedProvider.notifier).toggleLike(post),
                        onComment: () => _showCommentsBottomSheet(context, post),
                      );
                    },
                  ),
      ),
    );
  }

  void _showCreatePostDialog(BuildContext context) {
    showModalBottomSheet(
      context: context,
      isScrollControlled: true,
      builder: (_) => const CreatePostDialog(),
    );
  }

  void _showCommentsBottomSheet(BuildContext context, Post post) {
    showModalBottomSheet(
      context: context,
      isScrollControlled: true,
      builder: (_) => CommentsBottomSheet(postId: post.id),
    );
  }
}
```

---

## 5. Post Card Widget

`lib/features/feed/presentation/widgets/post_card.dart`:

```dart
// lib/features/feed/presentation/widgets/post_card.dart
import 'package:flutter/material.dart';
import 'package:my_social_app/features/feed/domain/entities/post.dart';
import 'package:cached_network_image/cached_network_image.dart';
import 'package:intl/intl.dart';

class PostCard extends StatelessWidget {
  final Post post;
  final VoidCallback onLike;
  final VoidCallback onComment;

  const PostCard({
    super.key,
    required this.post,
    required this.onLike,
    required this.onComment,
  });

  @override
  Widget build(BuildContext context) {
    return Card(
      margin: const EdgeInsets.symmetric(horizontal: 12, vertical: 6),
      child: Column(
        crossAxisAlignment: CrossAxisAlignment.start,
        children: [
          // Header: User info
          ListTile(
            leading: CircleAvatar(
              backgroundImage: CachedNetworkImageProvider(post.userAvatar),
            ),
            title: Text(post.username, style: const TextStyle(fontWeight: FontWeight.w600)),
            subtitle: Text(_formatTime(post.createdAt)),
            trailing: const Icon(Icons.more_horiz),
          ),

          // Content
          Padding(
            padding: const EdgeInsets.symmetric(horizontal: 16),
            child: Text(post.content, style: const TextStyle(fontSize: 15)),
          ),

          // Images
          if (post.imageUrls.isNotEmpty) ...[
            const SizedBox(height: 8),
            SizedBox(
              height: 300,
              child: ListView.builder(
                scrollDirection: Axis.horizontal,
                padding: const EdgeInsets.symmetric(horizontal: 12),
                itemCount: post.imageUrls.length,
                itemBuilder: (_, i) => Padding(
                  padding: const EdgeInsets.only(right: 8),
                  child: ClipRRect(
                    borderRadius: BorderRadius.circular(12),
                    child: CachedNetworkImage(
                      imageUrl: post.imageUrls[i],
                      width: 300,
                      fit: BoxFit.cover,
                      placeholder: (_, __) => Container(
                        width: 300,
                        color: Colors.grey[200],
                        child: const Center(child: CircularProgressIndicator(strokeWidth: 2)),
                      ),
                    ),
                  ),
                ),
              ),
            ),
          ],

          // Actions: Like, Comment, Share
          const Divider(height: 1),
          Padding(
            padding: const EdgeInsets.symmetric(horizontal: 8, vertical: 4),
            child: Row(
              children: [
                _ActionButton(
                  icon: post.isLiked ? Icons.favorite : Icons.favorite_border,
                  label: post.likeCount.toString(),
                  color: post.isLiked ? Colors.red : null,
                  onTap: onLike,
                ),
                _ActionButton(
                  icon: Icons.chat_bubble_outline,
                  label: post.commentCount.toString(),
                  onTap: onComment,
                ),
                _ActionButton(
                  icon: Icons.share_outlined,
                  label: 'Share',
                  onTap: () {},
                ),
              ],
            ),
          ),
        ],
      ),
    );
  }

  String _formatTime(DateTime dt) {
    final diff = DateTime.now().difference(dt);
    if (diff.inMinutes < 1) return 'Baru saja';
    if (diff.inHours < 1) return '${diff.inMinutes}m';
    if (diff.inDays < 1) return '${diff.inHours}j';
    return DateFormat('dd MMM').format(dt);
  }
}

class _ActionButton extends StatelessWidget {
  final IconData icon;
  final String label;
  final Color? color;
  final VoidCallback onTap;

  const _ActionButton({
    required this.icon,
    required this.label,
    this.color,
    required this.onTap,
  });

  @override
  Widget build(BuildContext context) {
    return Expanded(
      child: InkWell(
        onTap: onTap,
        borderRadius: BorderRadius.circular(20),
        child: Padding(
          padding: const EdgeInsets.symmetric(vertical: 8),
          child: Row(
            mainAxisAlignment: MainAxisAlignment.center,
            children: [
              Icon(icon, size: 20, color: color),
              const SizedBox(width: 4),
              Text(label, style: TextStyle(color: color, fontWeight: FontWeight.w500)),
            ],
          ),
        ),
      ),
    );
  }
}
```

---

## 6. Create Post Dialog (Bottom Sheet)

`lib/features/feed/presentation/widgets/create_post_dialog.dart`:

```dart
// lib/features/feed/presentation/widgets/create_post_dialog.dart
import 'dart:io';
import 'package:flutter/material.dart';
import 'package:flutter_riverpod/flutter_riverpod.dart';
import 'package:image_picker/image_picker.dart';
import 'package:my_social_app/features/feed/presentation/providers/feed_provider.dart';

class CreatePostDialog extends ConsumerStatefulWidget {
  const CreatePostDialog({super.key});

  @override
  ConsumerState<CreatePostDialog> createState() => _CreatePostDialogState();
}

class _CreatePostDialogState extends ConsumerState<CreatePostDialog> {
  final _controller = TextEditingController();
  final _picker = ImagePicker();
  final List<XFile> _selectedImages = [];
  bool _isPosting = false;

  Future<void> _pickImage() async {
    if (_selectedImages.length >= 4) return;
    final image = await _picker.pickImage(source: ImageSource.gallery, imageQuality: 80);
    if (image != null) {
      setState(() => _selectedImages.add(image));
    }
  }

  Future<void> _submit() async {
    if (_controller.text.trim().isEmpty && _selectedImages.isEmpty) return;
    setState(() => _isPosting = true);

    // TODO: Upload images to storage (Supabase/Firebase) -> get URLs
    // Mock: simulate upload
    await Future.delayed(const Duration(seconds: 1));
    final imageUrls = _selectedImages.map((f) => 'https://picsum.photos/seed/${DateTime.now().millisecondsSinceEpoch}/600/400').toList();

    await ref.read(feedProvider.notifier).createPost(_controller.text.trim(), imageUrls);
    if (mounted) Navigator.pop(context);
  }

  @override
  Widget build(BuildContext context) {
    return Padding(
      padding: EdgeInsets.only(
        bottom: MediaQuery.of(context).viewInsets.bottom,
        left: 16, right: 16, top: 16,
      ),
      child: Column(
        mainAxisSize: MainAxisSize.min,
        crossAxisAlignment: CrossAxisAlignment.stretch,
        children: [
          Row(
            mainAxisAlignment: MainAxisAlignment.spaceBetween,
            children: [
              const Text('Buat Postingan', style: TextStyle(fontSize: 18, fontWeight: FontWeight.w600)),
              TextButton(
                onPressed: _isPosting ? null : () => Navigator.pop(context),
                child: const Text('Batal'),
              ),
            ],
          ),
          TextField(
            controller: _controller,
            maxLines: 5,
            minLines: 3,
            decoration: const InputDecoration(
              hintText: 'Apa yang Anda pikirkan?',
              border: InputBorder.none,
            ),
          ),
          if (_selectedImages.isNotEmpty) ...[
            const SizedBox(height: 8),
            SizedBox(
              height: 100,
              child: ListView.builder(
                scrollDirection: Axis.horizontal,
                itemCount: _selectedImages.length + 1,
                itemBuilder: (_, i) {
                  if (i == _selectedImages.length) {
                    return _AddImageButton(onTap: _pickImage);
                  }
                  return _ImageThumbnail(file: _selectedImages[i], onRemove: () {
                    setState(() => _selectedImages.removeAt(i));
                  });
                },
              ),
            ),
          ],
          const SizedBox(height: 8),
          ElevatedButton(
            onPressed: _isPosting ? null : _submit,
            child: _isPosting
                ? const SizedBox(height: 20, width: 20, child: CircularProgressIndicator(strokeWidth: 2))
                : const Text('Posting'),
          ),
          const SizedBox(height: 16),
        ],
      ),
    );
  }
}

class _AddImageButton extends StatelessWidget {
  final VoidCallback onTap;
  const _AddImageButton({required this.onTap});

  @override
  Widget build(BuildContext context) {
    return GestureDetector(
      onTap: onTap,
      child: Container(
        width: 100,
        margin: const EdgeInsets.only(right: 8),
        decoration: BoxDecoration(
          border: Border.all(color: Colors.grey[400]!, style: BorderStyle.solid),
          borderRadius: BorderRadius.circular(12),
        ),
        child: const Center(child: Icon(Icons.add_photo_alternate, size: 32)),
      ),
    );
  }
}

class _ImageThumbnail extends StatelessWidget {
  final XFile file;
  final VoidCallback onRemove;
  const _ImageThumbnail({required this.file, required this.onRemove});

  @override
  Widget build(BuildContext context) {
    return Stack(
      children: [
        Container(
          width: 100,
          margin: const EdgeInsets.only(right: 8),
          decoration: BoxDecoration(
            borderRadius: BorderRadius.circular(12),
            image: DecorationImage(image: FileImage(File(file.path)), fit: BoxFit.cover),
          ),
        ),
        Positioned(
          right: 4, top: 4,
          child: GestureDetector(
            onTap: onRemove,
            child: Container(
              decoration: const BoxDecoration(color: Colors.black54, shape: BoxShape.circle),
              child: const Icon(Icons.close, size: 16, color: Colors.white),
            ),
          ),
        ),
      ],
    );
  }
}
```

---

## 7. Comments Bottom Sheet

`lib/features/feed/presentation/widgets/comments_bottom_sheet.dart`:

```dart
// lib/features/feed/presentation/widgets/comments_bottom_sheet.dart
import 'package:flutter/material.dart';
import 'package:flutter_riverpod/flutter_riverpod.dart';
import 'package:my_social_app/features/feed/domain/entities/comment.dart';
import 'package:my_social_app/features/feed/domain/repositories/feed_repository.dart';
import 'package:my_social_app/features/feed/data/repositories/feed_repository_impl.dart';
import 'package:cached_network_image/cached_network_image.dart';

// Provider untuk comments per post
final commentsProvider = FutureProvider.family<List<Comment>, String>((ref, postId) async {
  final repo = ref.watch(feedRepositoryProvider);
  final result = await repo.getComments(postId);
  return result.fold((l) => [], (r) => r);
});

class CommentsBottomSheet extends ConsumerStatefulWidget {
  final String postId;
  const CommentsBottomSheet({super.key, required this.postId});

  @override
  ConsumerState<CommentsBottomSheet> createState() => _CommentsBottomSheetState();
}

class _CommentsBottomSheetState extends ConsumerState<CommentsBottomSheet> {
  final _controller = TextEditingController();
  bool _isPosting = false;

  Future<void> _addComment() async {
    if (_controller.text.trim().isEmpty) return;
    setState(() => _isPosting = true);

    final repo = ref.read(feedRepositoryProvider);
    await repo.addComment(postId: widget.postId, content: _controller.text.trim());
    _controller.clear();
    ref.invalidate(commentsProvider(widget.postId)); // refresh comments
    setState(() => _isPosting = false);
  }

  @override
  Widget build(BuildContext context) {
    final commentsAsync = ref.watch(commentsProvider(widget.postId));

    return DraggableScrollableSheet(
      initialChildSize: 0.6,
      maxChildSize: 0.9,
      minChildSize: 0.4,
      expand: false,
      builder: (_, scrollController) {
        return Column(
          children: [
            Container(
              padding: const EdgeInsets.all(16),
              decoration: const BoxDecoration(
                border: Border(bottom: BorderSide(color: Colors.grey)),
              ),
              child: const Text('Komentar', style: TextStyle(fontSize: 18, fontWeight: FontWeight.w600)),
            ),
            Expanded(
              child: commentsAsync.when(
                data: (comments) => ListView.builder(
                  controller: scrollController,
                  padding: const EdgeInsets.all(16),
                  itemCount: comments.length,
                  itemBuilder: (_, i) => _CommentTile(comment: comments[i]),
                ),
                loading: () => const Center(child: CircularProgressIndicator()),
                error: (_, __) => const Center(child: Text('Gagal memuat komentar')),
              ),
            ),
            // Input komentar
            SafeArea(
              child: Padding(
                padding: const EdgeInsets.all(16),
                child: Row(
                  children: [
                    Expanded(
                      child: TextField(
                        controller: _controller,
                        decoration: const InputDecoration(
                          hintText: 'Tulis komentar...',
                          border: OutlineInputBorder(),
                          contentPadding: EdgeInsets.symmetric(horizontal: 12, vertical: 8),
                        ),
                      ),
                    ),
                    const SizedBox(width: 8),
                    IconButton(
                      onPressed: _isPosting ? null : _addComment,
                      icon: _isPosting
                          ? const SizedBox(width: 20, height: 20, child: CircularProgressIndicator(strokeWidth: 2))
                          : const Icon(Icons.send, color: Colors.blue),
                    ),
                  ],
                ),
              ),
            ),
          ],
        );
      },
    );
  }
}

class _CommentTile extends StatelessWidget {
  final Comment comment;
  const _CommentTile({required this.comment});

  @override
  Widget build(BuildContext context) {
    return Padding(
      padding: const EdgeInsets.only(bottom: 12),
      child: Row(
        crossAxisAlignment: CrossAxisAlignment.start,
        children: [
          CircleAvatar(
            radius: 18,
            backgroundImage: CachedNetworkImageProvider(comment.userAvatar),
          ),
          const SizedBox(width: 10),
          Expanded(
            child: Column(
              crossAxisAlignment: CrossAxisAlignment.start,
              children: [
                Text(comment.username, style: const TextStyle(fontWeight: FontWeight.w600)),
                const SizedBox(height: 2),
                Text(comment.content),
              ],
            ),
          ),
        ],
      ),
    );
  }
}
```

---

## 8. Wiring ke Main App

Tambah route di `lib/app/router.dart` (pakai `go_router`):

```dart
// lib/app/router.dart
import 'package:go_router/go_router.dart';
import 'package:my_social_app/features/feed/presentation/screens/feed_screen.dart';
import 'package:my_social_app/features/auth/presentation/screens/login_screen.dart';

final router = GoRouter(
  initialLocation: '/feed',
  routes: [
    GoRoute(path: '/login', builder: (_, __) => const LoginScreen()),
    GoRoute(path: '/feed', builder: (_, __) => const FeedScreen()),
    // ... other routes
  ],
);
```

---

## 9. Dependencies (pubspec.yaml)

Pastikan package ini sudah ada:

```yaml
dependencies:
  flutter:
    sdk: flutter
  flutter_riverpod: ^2.4.0
  go_router: ^12.0.0
  cached_network_image: ^3.3.0
  image_picker: ^1.0.0
  equatable: ^2.0.5
  dartz: ^0.10.1
  intl: ^0.18.0
```

Jalankan `flutter pub get`.

---

## 🎯 Ringkasan Part 2

| Fitur | Status |
|-------|--------|
| Feed model (Post, Comment) | ✅ |
| Repository pattern + mock impl | ✅ |
| Riverpod FeedNotifier (pagination, optimistic like) | ✅ |
| Feed screen (pull-to-refresh, infinite scroll) | ✅ |
| PostCard dengan gambar horizontal scroll | ✅ |
| Create post bottom sheet (text + multi-image picker) | ✅ |
| Comments bottom sheet (real-time feel) | ✅ |

---

## 🚀 Next: Part 3

Di **Part 3** kita akan build:
- **Profile screen** (tabs: Posts, Media, Likes)
- **Follow/Unfollow** system
- **Notifications** tab
- **Search** users & posts
- **Real-time updates** dengan Supabase Realtime / Firebase

Stay tuned! 🔥

---

**Coba sendiri!** Share ke sosial media dan tag **@ahsai001** 🚀