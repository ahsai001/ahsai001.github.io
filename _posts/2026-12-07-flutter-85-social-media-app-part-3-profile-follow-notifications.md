---
layout: post
title: "Flutter #85: Social Media App Part 3 - Profile, Follow, Notifications"
date: 2026-12-07 07:00:00 +0700
categories: [flutter]
tags: [flutter, dart, tutorial, indonesia]
---

Halo teman-teman Flutter! Kita lanjutkan **Social Media App** Part 3. Di artikel sebelumnya (Part 2), kita sudah bikin **Feed Timeline** dengan infinite scroll, pull-to-refresh, like/comment, dan optimistic UI. Hari ini kita fokus ke tiga fitur utama: **User Profile**, **Follow/Unfollow System**, dan **Real-time Notifications**.

Kalau belum baca Part 1 & 2, cek dulu:
- [Part 1: Setup & Auth](https://ahsai.my.id/blog/2026/12/05/flutter-83-social-media-app-part-1-setup/)
- [Part 2: Feed Timeline](https://ahsai.my.id/blog/2026/12/06/flutter-84-social-media-app-part-2-feed-timeline/)

---

## Arsitektur Fitur Hari Ini

```
lib/
├── features/
│   ├── profile/
│   │   ├── data/
│   │   │   ├── profile_repository.dart
│   │   │   └── profile_remote_datasource.dart
│   │   ├── domain/
│   │   │   ├── entities/user_profile.dart
│   │   │   └── repositories/profile_repository.dart
│   │   └── presentation/
│   │       ├── bloc/profile_bloc.dart
│   │       ├── pages/profile_page.dart
│   │       └── widgets/profile_header.dart
│   ├── follow/
│   │   ├── data/follow_repository.dart
│   │   ├── domain/follow_repository.dart
│   │   └── presentation/bloc/follow_bloc.dart
│   └── notifications/
│       ├── data/notification_repository.dart
│       ├── domain/notification_entity.dart
│       └── presentation/bloc/notification_bloc.dart
```

---

## 1. User Profile Entity & Repository

### Entity: UserProfile

```dart
// lib/features/profile/domain/entities/user_profile.dart
class UserProfile {
  final String id;
  final String username;
  final String displayName;
  final String bio;
  final String avatarUrl;
  final String coverUrl;
  final int followersCount;
  final int followingCount;
  final int postsCount;
  final bool isFollowing;
  final bool isOwnProfile;
  final DateTime createdAt;

  const UserProfile({
    required this.id,
    required this.username,
    required this.displayName,
    required this.bio,
    required this.avatarUrl,
    required this.coverUrl,
    required this.followersCount,
    required this.followingCount,
    required this.postsCount,
    required this.isFollowing,
    required this.isOwnProfile,
    required this.createdAt,
  });

  UserProfile copyWith({
    String? id,
    String? username,
    String? displayName,
    String? bio,
    String? avatarUrl,
    String? coverUrl,
    int? followersCount,
    int? followingCount,
    int? postsCount,
    bool? isFollowing,
    bool? isOwnProfile,
    DateTime? createdAt,
  }) {
    return UserProfile(
      id: id ?? this.id,
      username: username ?? this.username,
      displayName: displayName ?? this.displayName,
      bio: bio ?? this.bio,
      avatarUrl: avatarUrl ?? this.avatarUrl,
      coverUrl: coverUrl ?? this.coverUrl,
      followersCount: followersCount ?? this.followersCount,
      followingCount: followingCount ?? this.followingCount,
      postsCount: postsCount ?? this.postsCount,
      isFollowing: isFollowing ?? this.isFollowing,
      isOwnProfile: isOwnProfile ?? this.isOwnProfile,
      createdAt: createdAt ?? this.createdAt,
    );
  }

  factory UserProfile.fromJson(Map<String, dynamic> json) {
    return UserProfile(
      id: json['id'] as String,
      username: json['username'] as String,
      displayName: json['display_name'] as String,
      bio: json['bio'] as String? ?? '',
      avatarUrl: json['avatar_url'] as String? ?? '',
      coverUrl: json['cover_url'] as String? ?? '',
      followersCount: json['followers_count'] as int? ?? 0,
      followingCount: json['following_count'] as int? ?? 0,
      postsCount: json['posts_count'] as int? ?? 0,
      isFollowing: json['is_following'] as bool? ?? false,
      isOwnProfile: json['is_own_profile'] as bool? ?? false,
      createdAt: DateTime.parse(json['created_at'] as String),
    );
  }
}
```

### Repository Interface & Implementation

```dart
// lib/features/profile/domain/repositories/profile_repository.dart
abstract class ProfileRepository {
  Future<UserProfile> getProfile(String userId);
  Future<UserProfile> updateProfile({
    String? displayName,
    String? bio,
    String? avatarUrl,
    String? coverUrl,
  });
  Future<List<Post>> getUserPosts(String userId, {int page = 1});
  Future<void> followUser(String targetUserId);
  Future<void> unfollowUser(String targetUserId);
}

// lib/features/profile/data/profile_repository_impl.dart
class ProfileRepositoryImpl implements ProfileRepository {
  final ProfileRemoteDataSource _remoteDataSource;

  ProfileRepositoryImpl(this._remoteDataSource);

  @override
  Future<UserProfile> getProfile(String userId) async {
    final response = await _remoteDataSource.getProfile(userId);
    return UserProfile.fromJson(response);
  }

  @override
  Future<UserProfile> updateProfile({
    String? displayName,
    String? bio,
    String? avatarUrl,
    String? coverUrl,
  }) async {
    final response = await _remoteDataSource.updateProfile(
      displayName: displayName,
      bio: bio,
      avatarUrl: avatarUrl,
      coverUrl: coverUrl,
    );
    return UserProfile.fromJson(response);
  }

  @override
  Future<List<Post>> getUserPosts(String userId, {int page = 1}) async {
    final response = await _remoteDataSource.getUserPosts(userId, page: page);
    return (response['posts'] as List)
        .map((e) => Post.fromJson(e as Map<String, dynamic>))
        .toList();
  }

  @override
  Future<void> followUser(String targetUserId) async {
    await _remoteDataSource.followUser(targetUserId);
  }

  @override
  Future<void> unfollowUser(String targetUserId) async {
    await _remoteDataSource.unfollowUser(targetUserId);
  }
}
```

---

## 2. Profile BLoC dengan State Management

```dart
// lib/features/profile/presentation/bloc/profile_bloc.dart
part of 'profile_bloc.dart';

@freezed
class ProfileState with _$ProfileState {
  const factory ProfileState.initial() = _Initial;
  const factory ProfileState.loading() = _Loading;
  const factory ProfileState.loaded(UserProfile profile, List<Post> posts) = _Loaded;
  const factory ProfileState.error(String message) = _Error;
  const factory ProfileState.updating() = _Updating;
}

@freezed
class ProfileEvent with _$ProfileEvent {
  const factory ProfileEvent.loadProfile(String userId) = _LoadProfile;
  const factory ProfileEvent.refreshProfile(String userId) = _RefreshProfile;
  const factory ProfileEvent.updateProfile({
    String? displayName,
    String? bio,
    String? avatarUrl,
    String? coverUrl,
  }) = _UpdateProfile;
  const factory ProfileEvent.followUser(String targetUserId) = _FollowUser;
  const factory ProfileEvent.unfollowUser(String targetUserId) = _UnfollowUser;
  const factory ProfileEvent.loadMorePosts(String userId, int page) = _LoadMorePosts;
}

class ProfileBloc extends Bloc<ProfileEvent, ProfileState> {
  final ProfileRepository _profileRepository;
  final FollowRepository _followRepository;
  int _currentPage = 1;
  bool _hasMorePosts = true;

  ProfileBloc(this._profileRepository, this._followRepository) : super(const ProfileState.initial()) {
    on<_LoadProfile>(_onLoadProfile);
    on<_RefreshProfile>(_onRefreshProfile);
    on<_UpdateProfile>(_onUpdateProfile);
    on<_FollowUser>(_onFollowUser);
    on<_UnfollowUser>(_onUnfollowUser);
    on<_LoadMorePosts>(_onLoadMorePosts);
  }

  Future<void> _onLoadProfile(_LoadProfile event, Emitter<ProfileState> emit) async {
    emit(const ProfileState.loading());
    try {
      final profile = await _profileRepository.getProfile(event.userId);
      final posts = await _profileRepository.getUserPosts(event.userId, page: 1);
      _currentPage = 1;
      _hasMorePosts = posts.length >= 10;
      emit(ProfileState.loaded(profile, posts));
    } catch (e) {
      emit(ProfileState.error(e.toString()));
    }
  }

  Future<void> _onRefreshProfile(_RefreshProfile event, Emitter<ProfileState> emit) async {
    try {
      final profile = await _profileRepository.getProfile(event.userId);
      final posts = await _profileRepository.getUserPosts(event.userId, page: 1);
      _currentPage = 1;
      _hasMorePosts = posts.length >= 10;
      emit(ProfileState.loaded(profile, posts));
    } catch (e) {
      emit(ProfileState.error(e.toString()));
    }
  }

  Future<void> _onFollowUser(_FollowUser event, Emitter<ProfileState> emit) async {
    final currentState = state;
    if (currentState is _Loaded) {
      // Optimistic update
      final updatedProfile = currentState.profile.copyWith(
        isFollowing: true,
        followersCount: currentState.profile.followersCount + 1,
      );
      emit(ProfileState.loaded(updatedProfile, currentState.posts));
      
      try {
        await _followRepository.followUser(event.targetUserId);
      } catch (e) {
        // Rollback on error
        emit(ProfileState.loaded(currentState.profile, currentState.posts));
        emit(ProfileState.error('Gagal follow: $e'));
      }
    }
  }

  Future<void> _onUnfollowUser(_UnfollowUser event, Emitter<ProfileState> emit) async {
    final currentState = state;
    if (currentState is _Loaded) {
      final updatedProfile = currentState.profile.copyWith(
        isFollowing: false,
        followersCount: currentState.profile.followersCount - 1,
      );
      emit(ProfileState.loaded(updatedProfile, currentState.posts));
      
      try {
        await _followRepository.unfollowUser(event.targetUserId);
      } catch (e) {
        emit(ProfileState.loaded(currentState.profile, currentState.posts));
        emit(ProfileState.error('Gagal unfollow: $e'));
      }
    }
  }

  Future<void> _onLoadMorePosts(_LoadMorePosts event, Emitter<ProfileState> emit) async {
    if (!_hasMorePosts) return;
    final currentState = state;
    if (currentState is _Loaded) {
      try {
        final newPosts = await _profileRepository.getUserPosts(event.userId, page: event.page);
        if (newPosts.isEmpty) {
          _hasMorePosts = false;
          return;
        }
        final allPosts = [...currentState.posts, ...newPosts];
        _currentPage = event.page;
        _hasMorePosts = newPosts.length >= 10;
        emit(ProfileState.loaded(currentState.profile, allPosts));
      } catch (e) {
        emit(ProfileState.error('Gagal memuat postingan: $e'));
      }
    }
  }
}
```

---

## 3. Profile Page UI dengan SliverAppBar

```dart
// lib/features/profile/presentation/pages/profile_page.dart
class ProfilePage extends StatelessWidget {
  final String userId;
  const ProfilePage({super.key, required this.userId});

  @override
  Widget build(BuildContext context) {
    return BlocProvider(
      create: (context) => getIt<ProfileBloc>()..add(ProfileEvent.loadProfile(userId)),
      child: const _ProfileView(),
    );
  }
}

class _ProfileView extends StatelessWidget {
  const _ProfileView();

  @override
  Widget build(BuildContext context) {
    return BlocConsumer<ProfileBloc, ProfileState>(
      listener: (context, state) {
        if (state is ProfileState._Error) {
          ScaffoldMessenger.of(context).showSnackBar(
            SnackBar(content: Text(state.message), backgroundColor: Colors.red),
          );
        }
      },
      builder: (context, state) {
        return switch (state) {
          ProfileState._Loading() => const Center(child: CircularProgressIndicator()),
          ProfileState._Error(:final message) => Center(
              child: Column(
                mainAxisAlignment: MainAxisAlignment.center,
                children: [
                  Text('Error: $message', style: const TextStyle(color: Colors.red)),
                  const SizedBox(height: 16),
                  ElevatedButton(
                    onPressed: () => context.read<ProfileBloc>().add(
                      ProfileEvent.loadProfile(userId),
                    ),
                    child: const Text('Coba Lagi'),
                  ),
                ],
              ),
            ),
          ProfileState._Loaded(:final profile, :final posts) => _buildProfile(context, profile, posts),
          _ => const SizedBox.shrink(),
        };
      },
    );
  }

  Widget _buildProfile(BuildContext context, UserProfile profile, List<Post> posts) {
    return CustomScrollView(
      slivers: [
        _buildSliverAppBar(context, profile),
        SliverToBoxAdapter(child: _buildStatsRow(profile)),
        SliverToBoxAdapter(child: _buildActionButtons(context, profile)),
        SliverToBoxAdapter(child: _buildBio(profile)),
        _buildPostsGrid(posts),
      ],
    );
  }

  Widget _buildSliverAppBar(BuildContext context, UserProfile profile) {
    return SliverAppBar(
      expandedHeight: 200,
      pinned: true,
      flexibleSpace: FlexibleSpaceBar(
        background: Stack(
          fit: StackFit.expand,
          children: [
            profile.coverUrl.isNotEmpty
                ? Image.network(profile.coverUrl, fit: BoxFit.cover)
                : Container(color: Theme.of(context).colorScheme.primaryContainer),
            Container(
              decoration: BoxDecoration(
                gradient: LinearGradient(
                  begin: Alignment.topCenter,
                  end: Alignment.bottomCenter,
                  colors: [Colors.transparent, Colors.black.withOpacity(0.7)],
                ),
              ),
            ),
            Align(
              alignment: Alignment.bottomLeft,
              child: Padding(
                padding: const EdgeInsets.all(16),
                child: Row(
                  children: [
                    CircleAvatar(
                      radius: 40,
                      backgroundImage: profile.avatarUrl.isNotEmpty
                          ? NetworkImage(profile.avatarUrl)
                          : null,
                      child: profile.avatarUrl.isEmpty
                          ? Text(profile.displayName[0].toUpperCase(), style: const TextStyle(fontSize: 32))
                          : null,
                    ),
                    const SizedBox(width: 12),
                    Column(
                      mainAxisSize: MainAxisSize.min,
                      crossAxisAlignment: CrossAxisAlignment.start,
                      children: [
                        Text(
                          profile.displayName,
                          style: const TextStyle(
                            color: Colors.white,
                            fontSize: 24,
                            fontWeight: FontWeight.bold,
                          ),
                        ),
                        Text(
                          '@${profile.username}',
                          style: const TextStyle(color: Colors.white70, fontSize: 16),
                        ),
                      ],
                    ),
                  ],
                ),
              ),
            ),
          ],
        ),
      ),
      actions: profile.isOwnProfile
          ? [
              IconButton(
                icon: const Icon(Icons.edit, color: Colors.white),
                onPressed: () => _showEditProfileDialog(context, profile),
              ),
            ]
          : null,
    );
  }

  Widget _buildStatsRow(UserProfile profile) {
    return Padding(
      padding: const EdgeInsets.symmetric(horizontal: 16, vertical: 12),
      child: Row(
        mainAxisAlignment: MainAxisAlignment.spaceAround,
        children: [
          _StatItem(label: 'Postingan', value: profile.postsCount),
          _StatItem(label: 'Pengikut', value: profile.followersCount),
          _StatItem(label: 'Mengikuti', value: profile.followingCount),
        ],
      ),
    );
  }

  Widget _buildActionButtons(BuildContext context, UserProfile profile) {
    if (profile.isOwnProfile) {
      return const Padding(
        padding: EdgeInsets.symmetric(horizontal: 16),
        child: Row(
          children: [
            Expanded(
              child: OutlinedButton.icon(
                icon: Icon(Icons.add_photo_alternate),
                label: Text('Buat Post'),
                onPressed: null, // TODO: navigate to create post
              ),
            ),
            SizedBox(width: 12),
            Expanded(
              child: OutlinedButton.icon(
                icon: Icon(Icons.person_add),
                label: Text('Temukan Teman'),
                onPressed: null,
              ),
            ),
          ],
        ),
      );
    }

    return Padding(
      padding: const EdgeInsets.symmetric(horizontal: 16, vertical: 8),
      child: Row(
        children: [
          Expanded(
            child: ElevatedButton.icon(
              icon: Icon(profile.isFollowing ? Icons.person_remove : Icons.person_add),
              label: Text(profile.isFollowing ? 'Unfollow' : 'Follow'),
              onPressed: () {
                context.read<ProfileBloc>().add(
                  profile.isFollowing
                      ? ProfileEvent.unfollowUser(profile.id)
                      : ProfileEvent.followUser(profile.id),
                );
              },
              style: ElevatedButton.styleFrom(
                backgroundColor: profile.isFollowing ? Colors.grey : Theme.of(context).colorScheme.primary,
                foregroundColor: profile.isFollowing ? Colors.black : Colors.white,
              ),
            ),
          ),
          const SizedBox(width: 12),
          OutlinedButton.icon(
            icon: const Icon(Icons.message),
            label: const Text('Pesan'),
            onPressed: () {}, // TODO: navigate to chat
          ),
        ],
      ),
    );
  }

  Widget _buildBio(UserProfile profile) {
    if (profile.bio.isEmpty) return const SizedBox.shrink();
    return Padding(
      padding: const EdgeInsets.symmetric(horizontal: 16, vertical: 8),
      child: Text(profile.bio, style: const TextStyle(fontSize: 16)),
    );
  }

  Widget _buildPostsGrid(List<Post> posts) {
    if (posts.isEmpty) {
      return const SliverFillRemaining(
        child: Center(child: Text('Belum ada postingan')),
      );
    }
    return SliverPadding(
      padding: const EdgeInsets.all(16),
      sliver: SliverGrid(
        gridDelegate: const SliverGridDelegateWithFixedCrossAxisCount(
          crossAxisCount: 3,
          crossAxisSpacing: 4,
          mainAxisSpacing: 4,
          childAspectRatio: 1,
        ),
        delegate: SliverChildBuilderDelegate(
          (context, index) {
            final post = posts[index];
            return GestureDetector(
              onTap: () => Navigator.push(
                context,
                MaterialPageRoute(builder: (_) => PostDetailPage(postId: post.id)),
              ),
              child: post.imageUrl.isNotEmpty
                  ? Image.network(post.imageUrl, fit: BoxFit.cover)
                  : Container(
                      color: Colors.grey[200],
                      child: const Icon(Icons.image, size: 48, color: Colors.grey),
                    ),
            );
          },
          childCount: posts.length,
        ),
      ),
    );
  }

  void _showEditProfileDialog(BuildContext context, UserProfile profile) {
    final displayNameController = TextEditingController(text: profile.displayName);
    final bioController = TextEditingController(text: profile.bio);
    
    showDialog(
      context: context,
      builder: (context) => AlertDialog(
        title: const Text('Edit Profil'),
        content: Column(
          mainAxisSize: MainAxisSize.min,
          children: [
            TextField(
              controller: displayNameController,
              decoration: const InputDecoration(labelText: 'Nama Tampilan'),
            ),
            TextField(
              controller: bioController,
              decoration: const InputDecoration(labelText: 'Bio'),
              maxLines: 3,
            ),
          ],
        ),
        actions: [
          TextButton(onPressed: () => Navigator.pop(context), child: const Text('Batal')),
          FilledButton(
            onPressed: () {
              context.read<ProfileBloc>().add(ProfileEvent.updateProfile(
                displayName: displayNameController.text,
                bio: bioController.text,
              ));
              Navigator.pop(context);
            },
            child: const Text('Simpan'),
          ),
        ],
      ),
    );
  }
}

class _StatItem extends StatelessWidget {
  final String label;
  final int value;
  const _StatItem({required this.label, required this.value});

  @override
  Widget build(BuildContext context) {
    return Column(
      children: [
        Text(
          value.toString(),
          style: const TextStyle(fontSize: 20, fontWeight: FontWeight.bold),
        ),
        Text(label, style: TextStyle(color: Colors.grey[600])),
      ],
    );
  }
}
```

---

## 4. Follow System BLoC (Reusable)

```dart
// lib/features/follow/presentation/bloc/follow_bloc.dart
part of 'follow_bloc.dart';

@freezed
class FollowState with _$FollowState {
  const factory FollowState.idle() = _Idle;
  const factory FollowState.loading() = _Loading;
  const factory FollowState.success(bool isFollowing) = _Success;
  const factory FollowState.error(String message) = _Error;
}

@freezed
class FollowEvent with _$FollowEvent {
  const factory FollowEvent.follow(String targetUserId) = _Follow;
  const factory FollowEvent.unfollow(String targetUserId) = _Unfollow;
}

class FollowBloc extends Bloc<FollowEvent, FollowState> {
  final FollowRepository _followRepository;

  FollowBloc(this._followRepository) : super(const FollowState.idle()) {
    on<_Follow>(_onFollow);
    on<_Unfollow>(_onUnfollow);
  }

  Future<void> _onFollow(_Follow event, Emitter<FollowState> emit) async {
    emit(const FollowState.loading());
    try {
      await _followRepository.followUser(event.targetUserId);
      emit(const FollowState.success(true));
    } catch (e) {
      emit(FollowState.error(e.toString()));
    }
  }

  Future<void> _onUnfollow(_Unfollow event, Emitter<FollowState> emit) async {
    emit(const FollowState.loading());
    try {
      await _followRepository.unfollowUser(event.targetUserId);
      emit(const FollowState.success(false));
    } catch (e) {
      emit(FollowState.error(e.toString()));
    }
  }
}
```

---

## 5. Real-time Notifications dengan Stream

```dart
// lib/features/notifications/domain/entities/notification.dart
class AppNotification {
  final String id;
  final String type; // 'like', 'comment', 'follow', 'mention'
  final String title;
  final String body;
  final String? postId;
  final String? actorId;
  final String actorName;
  final String actorAvatar;
  final bool isRead;
  final DateTime createdAt;

  const AppNotification({
    required this.id,
    required this.type,
    required this.title,
    required this.body,
    this.postId,
    this.actorId,
    required this.actorName,
    required this.actorAvatar,
    required this.isRead,
    required this.createdAt,
  });

  factory AppNotification.fromJson(Map<String, dynamic> json) {
    return AppNotification(
      id: json['id'] as String,
      type: json['type'] as String,
      title: json['title'] as String,
      body: json['body'] as String,
      postId: json['post_id'] as String?,
      actorId: json['actor_id'] as String?,
      actorName: json['actor_name'] as String,
      actorAvatar: json['actor_avatar'] as String,
      isRead: json['is_read'] as bool? ?? false,
      createdAt: DateTime.parse(json['created_at'] as String),
    );
  }

  IconData get icon {
    switch (type) {
      case 'like': return Icons.favorite;
      case 'comment': return Icons.comment;
      case 'follow': return Icons.person_add;
      case 'mention': return Icons.alternate_email;
      default: return Icons.notifications;
    }
  }

  Color get iconColor {
    switch (type) {
      case 'like': return Colors.red;
      case 'comment': return Colors.blue;
      case 'follow': return Colors.green;
      case 'mention': return Colors.orange;
      default: return Colors.grey;
    }
  }
}
```

### Notification Repository dengan Stream (Supabase Realtime / Firebase)

```dart
// lib/features/notifications/data/notification_repository.dart
class NotificationRepositoryImpl implements NotificationRepository {
  final SupabaseClient _supabase;
  final StreamController<List<AppNotification>> _notificationsController = 
      StreamController<List<AppNotification>>.broadcast();

  @override
  Stream<List<AppNotification>> get notificationsStream => _notificationsController.stream;

  @override
  Future<List<AppNotification>> getNotifications({int page = 1, int limit = 20}) async {
    final userId = _supabase.auth.currentUser!.id;
    final response = await _supabase
        .from('notifications')
        .select()
        .eq('user_id', userId)
        .order('created_at', ascending: false)
        .range((page - 1) * limit, page * limit - 1);
    
    return (response as List)
        .map((e) => AppNotification.fromJson(e as Map<String, dynamic>))
        .toList();
  }

  @override
  Future<void> markAsRead(String notificationId) async {
    await _supabase
        .from('notifications')
        .update({'is_read': true})
        .eq('id', notificationId);
  }

  @override
  Future<void> markAllAsRead() async {
    final userId = _supabase.auth.currentUser!.id;
    await _supabase
        .from('notifications')
        .update({'is_read': true})
        .eq('user_id', userId)
        .eq('is_read', false);
  }

  @override
  void subscribeToRealtime() {
    final userId = _supabase.auth.currentUser!.id;
    _supabase
        .channel('notifications:$userId')
        .onPostgresChanges(
          event: PostgresChangeEvent.insert,
          schema: 'public',
          table: 'notifications',
          filter: PostgresChangeFilter(
            type: PostgresChangeFilterType.eq,
            column: 'user_id',
            value: userId,
          ),
          callback: (payload) {
            final newNotification = AppNotification.fromJson(payload.newRecord);
            _fetchAndEmitLatest();
          },
        )
        .subscribe();
  }

  Future<void> _fetchAndEmitLatest() async {
    final notifications = await getNotifications(limit: 50);
    _notificationsController.add(notifications);
  }

  @override
  void dispose() {
    _notificationsController.close();
  }
}
```

### Notification BLoC

```dart
// lib/features/notifications/presentation/bloc/notification_bloc.dart
part of 'notification_bloc.dart';

@freezed
class NotificationState with _$NotificationState {
  const factory NotificationState.initial() = _Initial;
  const factory NotificationState.loading() = _Loading;
  const factory NotificationState.loaded(List<AppNotification> notifications, int unreadCount) = _Loaded;
  const factory NotificationState.error(String message) = _Error;
}

@freezed
class NotificationEvent with _$NotificationEvent {
  const factory NotificationEvent.loadNotifications() = _LoadNotifications;
  const factory NotificationEvent.refreshNotifications() = _RefreshNotifications;
  const factory NotificationEvent.markAsRead(String notificationId) = _MarkAsRead;
  const factory NotificationEvent.markAllAsRead() = _MarkAllAsRead;
  const factory NotificationEvent.newNotificationReceived(AppNotification notification) = _NewNotificationReceived;
}

class NotificationBloc extends Bloc<NotificationEvent, NotificationState> {
  final NotificationRepository _notificationRepository;
  StreamSubscription? _realtimeSubscription;

  NotificationBloc(this._notificationRepository) : super(const NotificationState.initial()) {
    on<_LoadNotifications>(_onLoadNotifications);
    on<_RefreshNotifications>(_onRefreshNotifications);
    on<_MarkAsRead>(_onMarkAsRead);
    on<_MarkAllAsRead>(_onMarkAllAsRead);
    on<_NewNotificationReceived>(_onNewNotificationReceived);
    
    _subscribeToRealtime();
  }

  void _subscribeToRealtime() {
    _notificationRepository.subscribeToRealtime();
    _realtimeSubscription = _notificationRepository.notificationsStream.listen(
      (notifications) {
        if (notifications.isNotEmpty) {
          add(NotificationEvent.newNotificationReceived(notifications.first));
        }
      },
      onError: (e) => add(NotificationEvent.newNotificationReceived(
        AppNotification(
          id: 'error',
          type: 'error',
          title: 'Error',
          body: e.toString(),
          actorName: '',
          actorAvatar: '',
          isRead: true,
          createdAt: DateTime.now(),
        ),
      )),
    );
  }

  Future<void> _onLoadNotifications(_LoadNotifications event, Emitter<NotificationState> emit) async {
    emit(const NotificationState.loading());
    try {
      final notifications = await _notificationRepository.getNotifications();
      final unreadCount = notifications.where((n) => !n.isRead).length;
      emit(NotificationState.loaded(notifications, unreadCount));
    } catch (e) {
      emit(NotificationState.error(e.toString()));
    }
  }

  Future<void> _onNewNotificationReceived(_NewNotificationReceived event, Emitter<NotificationState> emit) async {
    final currentState = state;
    if (currentState is _Loaded) {
      // Check if notification already exists
      final exists = currentState.notifications.any((n) => n.id == event.notification.id);
      if (!exists) {
        final newList = [event.notification, ...currentState.notifications];
        final unreadCount = newList.where((n) => !n.isRead).length;
        emit(NotificationState.loaded(newList, unreadCount));
      }
    } else {
      add(const NotificationEvent.loadNotifications());
    }
  }

  Future<void> _onMarkAsRead(_MarkAsRead event, Emitter<NotificationState> emit) async {
    final currentState = state;
    if (currentState is _Loaded) {
      final updated = currentState.notifications.map((n) {
        if (n.id == event.notificationId) {
          return AppNotification(
            id: n.id,
            type: n.type,
            title: n.title,
            body: n.body,
            postId: n.postId,
            actorId: n.actorId,
            actorName: n.actorName,
            actorAvatar: n.actorAvatar,
            isRead: true,
            createdAt: n.createdAt,
          );
        }
        return n;
      }).toList();
      final unreadCount = updated.where((n) => !n.isRead).length;
      emit(NotificationState.loaded(updated, unreadCount));
      await _notificationRepository.markAsRead(event.notificationId);
    }
  }

  @override
  Future<void> close() {
    _realtimeSubscription?.cancel();
    _notificationRepository.dispose();
    return super.close();
  }
}
```

---

## 6. Notifications Page UI

```dart
// lib/features/notifications/presentation/pages/notifications_page.dart
class NotificationsPage extends StatelessWidget {
  const NotificationsPage({super.key});

  @override
  Widget build(BuildContext context) {
    return BlocProvider(
      create: (context) => getIt<NotificationBloc>()..add(const NotificationEvent.loadNotifications()),
      child: Scaffold(
        appBar: AppBar(
          title: const Text('Notifikasi'),
          actions: [
            BlocBuilder<NotificationBloc, NotificationState>(
              builder: (context, state) {
                if (state is NotificationState._Loaded && state.unreadCount > 0) {
                  return TextButton(
                    onPressed: () => context.read<NotificationBloc>().add(const NotificationEvent.markAllAsRead()),
                    child: Text('Tandai semua dibaca (${state.unreadCount})'),
                  );
                }
                return const SizedBox.shrink();
              },
            ),
          ],
        ),
        body: BlocBuilder<NotificationBloc, NotificationState>(
          builder: (context, state) {
            return switch (state) {
              NotificationState._Loading() => const Center(child: CircularProgressIndicator()),
              NotificationState._Error(:final message) => Center(child: Text('Error: $message')),
              NotificationState._Loaded(:final notifications) => notifications.isEmpty
                  ? const Center(child: Text('Belum ada notifikasi'))
                  : ListView.separated(
                      itemCount: notifications.length,
                      separatorBuilder: (_, __) => const Divider(height: 1),
                      itemBuilder: (context, index) {
                        final notification = notifications[index];
                        return _NotificationTile(
                          notification: notification,
                          onTap: () {
                            if (!notification.isRead) {
                              context.read<NotificationBloc>().add(NotificationEvent.markAsRead(notification.id));
                            }
                            _handleNotificationTap(context, notification);
                          },
                        );
                      },
                    ),
              _ => const SizedBox.shrink(),
            };
          },
        ),
      ),
    );
  }

  void _handleNotificationTap(BuildContext context, AppNotification notification) {
    switch (notification.type) {
      case 'like':
      case 'comment':
        if (notification.postId != null) {
          Navigator.push(context, MaterialPageRoute(
            builder: (_) => PostDetailPage(postId: notification.postId!),
          ));
        }
        break;
      case 'follow':
        if (notification.actorId != null) {
          Navigator.push(context, MaterialPageRoute(
            builder: (_) => ProfilePage(userId: notification.actorId!),
          ));
        }
        break;
    }
  }
}

class _NotificationTile extends StatelessWidget {
  final AppNotification notification;
  final VoidCallback onTap;
  const _NotificationTile({required this.notification, required this.onTap});

  @override
  Widget build(BuildContext context) {
    return ListTile(
      onTap: onTap,
      leading: CircleAvatar(
        backgroundColor: notification.iconColor.withOpacity(0.1),
        child: Icon(notification.icon, color: notification.iconColor, size: 20),
      ),
      title: RichText(
        text: TextSpan(
          style: DefaultTextStyle.of(context).style,
          children: [
            TextSpan(
              text: notification.actorName,
              style: const TextStyle(fontWeight: FontWeight.bold),
            ),
            TextSpan(text: ' ${notification.body}'),
          ],
        ),
      ),
      subtitle: Text(_formatTime(notification.createdAt)),
      trailing: !notification.isRead
          ? Container(width: 8, height: 8, decoration: const BoxDecoration(color: Colors.blue, shape: BoxShape.circle))
          : null,
    );
  }

  String _formatTime(DateTime time) {
    final diff = DateTime.now().difference(time);
    if (diff.inMinutes < 1) return 'Baru saja';
    if (diff.inHours < 1) return '${diff.inMinutes}m yang lalu';
    if (diff.inDays < 1) return '${diff.inHours}j yang lalu';
    return '${diff.inDays}h yang lalu';
  }
}
```

---

## 7. Integrasi ke Main App

### Route Configuration

```dart
// lib/app/router.dart
final GoRouter router = GoRouter(
  routes: [
    GoRoute(
      path: '/profile/:userId',
      builder: (context, state) => ProfilePage(userId: state.pathParameters['userId']!),
    ),
    GoRoute(
      path: '/notifications',
      builder: (context, state) => const NotificationsPage(),
    ),
  ],
);
```

### Dependency Injection (get_it)

```dart
// lib/di/injection.dart
final getIt = GetIt.instance;

void setupInjection() {
  // Profile
  getIt.registerLazySingleton<ProfileRemoteDataSource>(() => ProfileRemoteDataSourceImpl());
  getIt.registerLazySingleton<ProfileRepository>(() => ProfileRepositoryImpl(getIt()));
  getIt.registerFactory<ProfileBloc>(() => ProfileBloc(getIt(), getIt()));
  
  // Follow
  getIt.registerLazySingleton<FollowRepository>(() => FollowRepositoryImpl(getIt()));
  getIt.registerFactory<FollowBloc>(() => FollowBloc(getIt()));
  
  // Notifications
  getIt.registerLazySingleton<NotificationRepository>(() => NotificationRepositoryImpl());
  getIt.registerFactory<NotificationBloc>(() => NotificationBloc(getIt()));
}
```

---

## 8. Database Schema (Supabase/PostgreSQL)

```sql
-- Tabel profil user
CREATE TABLE profiles (
  id UUID PRIMARY KEY REFERENCES auth.users(id),
  username TEXT UNIQUE NOT NULL,
  display_name TEXT NOT NULL,
  bio TEXT DEFAULT '',
  avatar_url TEXT DEFAULT '',
  cover_url TEXT DEFAULT '',
  created_at TIMESTAMPTZ DEFAULT NOW()
);

-- Tabel follow (many-to-many)
CREATE TABLE follows (
  follower_id UUID REFERENCES profiles(id) ON DELETE CASCADE,
  following_id UUID REFERENCES profiles(id) ON DELETE CASCADE,
  created_at TIMESTAMPTZ DEFAULT NOW(),
  PRIMARY KEY (follower_id, following_id)
);

-- Index untuk query cepat
CREATE INDEX idx_follows_follower ON follows(follower_id);
CREATE INDEX idx_follows_following ON follows(following_id);

-- Tabel notifikasi
CREATE TABLE notifications (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  user_id UUID REFERENCES profiles(id) ON DELETE CASCADE,
  type TEXT NOT NULL, -- 'like', 'comment', 'follow', 'mention'
  title TEXT NOT NULL,
  body TEXT NOT NULL,
  post_id UUID REFERENCES posts(id) ON DELETE SET NULL,
  actor_id UUID REFERENCES profiles(id) ON DELETE SET NULL,
  is_read BOOLEAN DEFAULT FALSE,
  created_at TIMESTAMPTZ DEFAULT NOW()
);

CREATE INDEX idx_notifications_user ON notifications(user_id, created_at DESC);

-- Trigger realtime
ALTER PUBLICATION supabase_realtime ADD TABLE notifications;
```

---

## Testing Checklist

| Fitur | Test Case |
|-------|-----------|
| **Profile** | Load profile sendiri & user lain |
| | Edit profil (nama, bio, avatar) |
| | Infinite scroll posts di tab profile |
| **Follow** | Follow user → cek followersCount +1 |
| | Unfollow user → cek followersCount -1 |
| | Optimistic UI: tombol berubah instant |
| | Rollback saat API error |
| **Notifications** | Terima notifikasi real-time (like, comment, follow) |
| | Tap notifikasi → navigate ke post/profile |
| | Mark as read (single & all) |
| | Badge unread count di AppBar |

---

## Kesimpulan

Di Part 3 ini kita sudah selesaikan:
1. **User Profile** - SliverAppBar dengan cover, avatar, stats, bio, action buttons
2. **Follow System** - BLoC terpisah, optimistic update, rollback on error
3. **Real-time Notifications** - Stream dari Supabase Realtime, BLoC handle new notification, navigasi kontekstual

Next up: **Part 4 - Presence, Notifications Polish, & Search** (artikel #86). Kita akan bahas online/offline status, push notification FCM, dan pencarian user/posts.

---

**Coba sendiri!** Clone repo, jalankan `flutter pub get`, setup Supabase, dan coba fitur profile & follow. Share ke sosial media dan tag **@ahsai001**!

---

*Artikel ini bagian dari seri 90 Hari Flutter. Kode lengkap ada di [GitHub](https://github.com/ahsai001/flutter-social-media-app).*