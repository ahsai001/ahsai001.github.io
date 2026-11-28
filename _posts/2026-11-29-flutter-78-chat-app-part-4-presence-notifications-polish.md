---
layout: post
title: "Flutter #78: Chat App Part 4 — Presence, Push Notifications & Polish"
date: 2026-11-29 07:00:00 +0700
categories: [flutter]
tags: [flutter, dart, tutorial, indonesia, chat-app, firebase, notifications]
---

Halo teman-teman! Selamat datang di **Flutter #78** — part terakhir dari seri *Chat App* 4 bagian. Di part 1 kita setup project & auth, part 2 realtime messaging dengan Firestore, part 3 UI message + media + grup. Hari ini kita **nge-finish** dengan:

1. **User Presence** (online/offline, last seen)
2. **Push Notifications** via FCM (Firebase Cloud Messaging)
3. **Polish & UX** (typing indicator, read receipts, image zoom, pull-to-refresh)

Kita pakai stack: **Flutter 3.24+**, **Firebase (Auth, Firestore, FCM, Storage)**, **Provider** untuk state, **go_router** navigasi. Siap? Gas! 🚀

---

## 1. User Presence — Online / Offline & Last Seen

Presence di Firestore butuh **Realtime Database** (RTDB) karena punya `onDisconnect` native. Tapi kita bisa *simulasi* di Firestore dengan *heartbeat* + `serverTimestamp()`.

### 1.1 Model Presence

```dart
// lib/features/chat/models/user_presence.dart
enum UserStatus { online, offline, away }

class UserPresence {
  final String uid;
  final UserStatus status;
  final DateTime? lastSeen;
  final DateTime updatedAt;

  UserPresence({
    required this.uid,
    required this.status,
    this.lastSeen,
    required this.updatedAt,
  });

  factory UserPresence.fromMap(Map<String, dynamic> map) => UserPresence(
    uid: map['uid'] ?? '',
    status: UserStatus.values.firstWhere(
      (e) => e.name == map['status'],
      orElse: () => UserStatus.offline,
    ),
    lastSeen: (map['lastSeen'] as Timestamp?)?.toDate(),
    updatedAt: (map['updatedAt'] as Timestamp).toDate(),
  );

  Map<String, dynamic> toMap() => {
    'uid': uid,
    'status': status.name,
    'lastSeen': lastSeen != null ? Timestamp.fromDate(lastSeen!) : FieldValue.delete(),
    'updatedAt': FieldValue.serverTimestamp(),
  };
}
```

### 1.2 Presence Service (Heartbeat)

```dart
// lib/features/chat/services/presence_service.dart
class PresenceService {
  final FirebaseFirestore _firestore = FirebaseFirestore.instance;
  final FirebaseAuth _auth = FirebaseAuth.instance;
  Timer? _heartbeatTimer;
  DocumentReference? _presenceRef;

  Future<void> initialize() async {
    final user = _auth.currentUser;
    if (user == null) return;

    _presenceRef = _firestore.collection('presence').doc(user.uid);

    // Set online saat start
    await _setStatus(UserStatus.online);

    // Heartbeat setiap 30 detik
    _heartbeatTimer = Timer.periodic(const Duration(seconds: 30), (_) {
      _setStatus(UserStatus.online);
    });

    // Listener app lifecycle (foreground/background)
    WidgetsBinding.instance.addObserver(_AppLifecycleHandler(this));
  }

  Future<void> _setStatus(UserStatus status) async {
    try {
      await _presenceRef?.set(
        UserPresence(
          uid: _auth.currentUser!.uid,
          status: status,
          lastSeen: status == UserStatus.offline ? DateTime.now() : null,
          updatedAt: DateTime.now(),
        ).toMap(),
        SetOptions(merge: true),
      );
    } catch (e) {
      debugPrint('Presence error: $e');
    }
  }

  Future<void> goOffline() async {
    _heartbeatTimer?.cancel();
    await _setStatus(UserStatus.offline);
  }

  void dispose() {
    _heartbeatTimer?.cancel();
    WidgetsBinding.instance.removeObserver(_AppLifecycleHandler(this));
    goOffline();
  }
}

class _AppLifecycleHandler extends WidgetsBindingObserver {
  final PresenceService _service;
  _AppLifecycleHandler(this._service);

  @override
  void didChangeAppLifecycleState(AppLifecycleState state) {
    switch (state) {
      case AppLifecycleState.resumed:
        _service._setStatus(UserStatus.online);
        break;
      case AppLifecycleState.paused:
      case AppLifecycleState.inactive:
      case AppLifecycleState.detached:
        _service._setStatus(UserStatus.away);
        break;
      default:
        break;
    }
  }
}
```

### 1.3 Stream Presence di UI

```dart
// lib/features/chat/widgets/presence_indicator.dart
class PresenceIndicator extends StatelessWidget {
  final String userId;
  final double size;

  const PresenceIndicator({super.key, required this.userId, this.size = 12});

  @override
  Widget build(BuildContext context) {
    return StreamBuilder<DocumentSnapshot>(
      stream: FirebaseFirestore.instance.collection('presence').doc(userId).snapshots(),
      builder: (context, snapshot) {
        if (!snapshot.hasData || !snapshot.data!.exists) {
          return _buildDot(Colors.grey, 'offline');
        }
        final data = snapshot.data!.data() as Map<String, dynamic>;
        final status = UserStatus.values.firstWhere(
          (e) => e.name == data['status'],
          orElse: () => UserStatus.offline,
        );
        final color = switch (status) {
          UserStatus.online => Colors.green,
          UserStatus.away => Colors.orange,
          _ => Colors.grey,
        };
        return _buildDot(color, status.name);
      },
    );
  }

  Widget _buildDot(Color color, String label) => Tooltip(
    message: label,
    child: Container(
      width: size,
      height: size,
      decoration: BoxDecoration(
        color: color,
        shape: BoxShape.circle,
        border: Border.all(color: Colors.white, width: 2),
      ),
    ),
  );
}
```

**Gunakan di ChatListTile / ChatAppBar:**

```dart
Row(
  children: [
    CircleAvatar(backgroundImage: NetworkImage(user.photoURL!)),
    const SizedBox(width: 8),
    Expanded(child: Text(user.displayName ?? '')),
    PresenceIndicator(userId: user.uid), // <-- dot online/offline
  ],
)
```

---

## 2. Push Notifications (FCM) — Background & Foreground

### 2.1 Dependencies

```yaml
# pubspec.yaml
dependencies:
  firebase_messaging: ^15.1.0
  flutter_local_notifications: ^17.2.0
  permission_handler: ^11.3.0
```

### 2.2 Notification Service

```dart
// lib/core/services/notification_service.dart
class NotificationService {
  static final NotificationService _instance = NotificationService._internal();
  factory NotificationService() => _instance;
  NotificationService._internal();

  final FirebaseMessaging _messaging = FirebaseMessaging.instance;
  final FlutterLocalNotificationsPlugin _localNotifications =
      FlutterLocalNotificationsPlugin();
  bool _initialized = false;

  Future<void> initialize() async {
    if (_initialized) return;

    // 1. Request permission (iOS + Android 13+)
    final settings = await _messaging.requestPermission(
      alert: true,
      badge: true,
      sound: true,
      provisional: false,
    );
    if (settings.authorizationStatus == AuthorizationStatus.denied) {
      debugPrint('Notification permission denied');
      return;
    }

    // 2. Local notifications setup (Android channel)
    const androidInit = AndroidInitializationSettings('@mipmap/ic_launcher');
    const iosInit = DarwinInitializationSettings();
    await _localNotifications.initialize(
      const InitializationSettings(android: androidInit, iOS: iosInit),
      onDidReceiveNotificationResponse: _onNotificationTap,
    );

    // 3. Create Android notification channel (Android 8+)
    await _createChannel();

    // 4. Foreground message handler
    FirebaseMessaging.onMessage.listen(_handleForegroundMessage);

    // 5. Background message handler (top-level function required)
    FirebaseMessaging.onBackgroundMessage(_firebaseMessagingBackgroundHandler);

    // 6. Get FCM token & save to Firestore
    await _saveTokenToFirestore();

    // 7. Token refresh listener
    _messaging.onTokenRefresh.listen(_saveTokenToFirestore);

    _initialized = true;
  }

  static Future<void> _firebaseMessagingBackgroundHandler(RemoteMessage message) async {
    await Firebase.initializeApp();
    debugPrint('BG Message: ${message.messageId}');
  }

  Future<void> _createChannel() async {
    const channel = AndroidNotificationChannel(
      'chat_messages',
      'Chat Messages',
      description: 'Notifications for new chat messages',
      importance: Importance.high,
      playSound: true,
    );
    await _localNotifications
        .resolvePlatformSpecificImplementation<AndroidFlutterLocalNotificationsPlugin>()
        ?.createNotificationChannel(channel);
  }

  void _handleForegroundMessage(RemoteMessage message) {
    final notification = message.notification;
    final data = message.data;
    if (notification != null) {
      _showLocalNotification(
        id: notification.hashCode,
        title: notification.title ?? 'New Message',
        body: notification.body ?? '',
        payload: jsonEncode(data),
      );
    }
  }

  void _onNotificationTap(NotificationResponse response) {
    final payload = response.payload;
    if (payload != null) {
      final data = jsonDecode(payload) as Map<String, dynamic>;
      final chatId = data['chatId'] as String?;
      if (chatId != null && navigatorKey.currentContext != null) {
        navigatorKey.currentState?.pushNamed('/chat/$chatId');
      }
    }
  }

  Future<void> _showLocalNotification({
    required int id,
    required String title,
    required String body,
    required String payload,
  }) async {
    await _localNotifications.show(
      id,
      title,
      body,
      const NotificationDetails(
        android: AndroidNotificationDetails(
          'chat_messages',
          'Chat Messages',
          channelDescription: 'Notifications for new chat messages',
          importance: Importance.high,
          priority: Priority.high,
          icon: '@mipmap/ic_launcher',
        ),
        iOS: DarwinNotificationDetails(presentAlert: true, presentBadge: true, presentSound: true),
      ),
      payload: payload,
    );
  }

  Future<void> _saveTokenToFirestore() async {
    final user = FirebaseAuth.instance.currentUser;
    if (user == null) return;
    final token = await _messaging.getToken();
    if (token != null) {
      await FirebaseFirestore.instance.collection('users').doc(user.uid).update({
        'fcmTokens': FieldValue.arrayUnion([token]),
        'lastTokenUpdate': FieldValue.serverTimestamp(),
      });
    }
  }
}
```

### 2.3 Kirim Notifikasi dari Cloud Function (Opsional tapi Recommended)

Buat file `functions/index.js`:

```javascript
const functions = require('firebase-functions');
const admin = require('firebase-admin');
admin.initializeApp();

exports.sendChatNotification = functions.firestore
  .document('chats/{chatId}/messages/{messageId}')
  .onCreate(async (snap, context) => {
    const message = snap.data();
    const chatId = context.params.chatId;
    const senderId = message.senderId;

    // Ambil member chat
    const chatRef = admin.firestore().collection('chats').doc(chatId);
    const chatDoc = await chatRef.get();
    if (!chatDoc.exists) return null;
    const memberIds = chatDoc.data().memberIds || [];

    // Filter penerima (bukan pengirim)
    const recipientIds = memberIds.filter(id => id !== senderId);
    if (recipientIds.length === 0) return null;

    // Ambil token FCM tiap recipient
    const tokens = [];
    for (const uid of recipientIds) {
      const userDoc = await admin.firestore().collection('users').doc(uid).get();
      const userTokens = userDoc.data()?.fcmTokens || [];
      tokens.push(...userTokens);
    }
    if (tokens.length === 0) return null;

    // Payload
    const payload = {
      notification: {
        title: message.senderName || 'New Message',
        body: message.type == 'image' ? '📷 Foto' : (message.content || ''),
      },
      data: {
        chatId: chatId,
        messageId: context.params.messageId,
        senderId: senderId,
        click_action: 'FLUTTER_NOTIFICATION_CLICK',
      },
      tokens: tokens,
    };

    return admin.messaging().sendEachForMulticast(payload);
  });
```

Deploy: `firebase deploy --only functions`.

---

## 3. Polish & UX — Typing Indicator, Read Receipts, Image Zoom, Pull-to-Refresh

### 3.1 Typing Indicator (Realtime)

Simpan status *typing* di Firestore (subcollection `typing` per chat):

```dart
// lib/features/chat/services/typing_service.dart
class TypingService {
  final FirebaseFirestore _firestore = FirebaseFirestore.instance;
  final FirebaseAuth _auth = FirebaseAuth.instance;
  Timer? _typingTimer;
  DocumentReference? _typingRef;

  void startTyping(String chatId) {
    _typingTimer?.cancel();
    final user = _auth.currentUser!;
    _typingRef = _firestore
        .collection('chats')
        .doc(chatId)
        .collection('typing')
        .doc(user.uid);

    _typingRef!.set({
      'userId': user.uid,
      'userName': user.displayName ?? 'User',
      'startedAt': FieldValue.serverTimestamp(),
    });

    // Auto-stop setelah 3 detik diam
    _typingTimer = Timer(const Duration(seconds: 3), () => stopTyping(chatId));
  }

  void stopTyping(String chatId) {
    _typingTimer?.cancel();
    final user = _auth.currentUser;
    if (user != null) {
      _firestore
          .collection('chats')
          .doc(chatId)
          .collection('typing')
          .doc(user.uid)
          .delete();
    }
  }

  Stream<List<String>> typingUsersStream(String chatId, String currentUserId) {
    return _firestore
        .collection('chats')
        .doc(chatId)
        .collection('typing')
        .where('userId', isNotEqualTo: currentUserId)
        .snapshots()
        .map((snap) => snap.docs.map((d) => d['userName'] as String).toList());
  }
}
```

**Di ChatScreen:**

```dart
// lib/features/chat/screens/chat_screen.dart
class _ChatScreenState extends State<ChatScreen> {
  final TypingService _typingService = TypingService();
  late StreamSubscription _typingSub;
  List<String> _typingUsers = [];

  @override
  void initState() {
    super.initState();
    _typingSub = _typingService
        .typingUsersStream(widget.chatId, FirebaseAuth.instance.currentUser!.uid)
        .listen((users) => setState(() => _typingUsers = users));
    _messageController.addListener(_onTextChanged);
  }

  void _onTextChanged() {
    if (_messageController.text.isNotEmpty) {
      _typingService.startTyping(widget.chatId);
    } else {
      _typingService.stopTyping(widget.chatId);
    }
  }

  @override
  Widget build(BuildContext context) {
    return Column(
      children: [
        Expanded(child: _buildMessageList()),
        if (_typingUsers.isNotEmpty)
          Padding(
            padding: const EdgeInsets.symmetric(horizontal: 16, vertical: 4),
            child: Text(
              '${_typingUsers.join(', ')} sedang mengetik...',
              style: Theme.of(context).textTheme.bodySmall?.copyWith(
                fontStyle: FontStyle.italic,
                color: Colors.grey[600],
              ),
            ),
          ),
        _buildInputBar(),
      ],
    );
  }
}
```

---

### 3.2 Read Receipts (Double Tick → Blue)

Simpan `readBy` array di message document:

```dart
// Saat message dibuka (di ChatScreen initState / onMessageBuild)
Future<void> markAsRead(String chatId, String messageId) async {
  final userId = FirebaseAuth.instance.currentUser!.uid;
  await FirebaseFirestore.instance
      .collection('chats')
      .doc(chatId)
      .collection('messages')
      .doc(messageId)
      .update({
    'readBy': FieldValue.arrayUnion([userId]),
    'readAt': FieldValue.serverTimestamp(),
  });
}
```

**Widget Status Tick:**

```dart
class MessageStatusIcon extends StatelessWidget {
  final List<String> readBy;
  final String currentUserId;
  final bool isSentByMe;

  const MessageStatusIcon({
    super.key,
    required this.readBy,
    required this.currentUserId,
    required this.isSentByMe,
  });

  @override
  Widget build(BuildContext context) {
    if (!isSentByMe) return const SizedBox.shrink(); // Hanya untuk pesan saya

    final isRead = readBy.contains(currentUserId);
    return Icon(
      isRead ? Icons.done_all : Icons.done,
      size: 16,
      color: isRead ? Colors.blue : Colors.grey,
    );
  }
}
```

---

### 3.3 Image Zoom (Interactive Viewer)

```dart
// lib/features/chat/widgets/zoomable_image.dart
class ZoomableImage extends StatelessWidget {
  final String imageUrl;
  final String? heroTag;

  const ZoomableImage({super.key, required this.imageUrl, this.heroTag});

  @override
  Widget build(BuildContext context) {
    return GestureDetector(
      onTap: () => _openFullScreen(context),
      child: Hero(
        tag: heroTag ?? imageUrl,
        child: CachedNetworkImage(
          imageUrl: imageUrl,
          fit: BoxFit.cover,
          borderRadius: BorderRadius.circular(12),
          placeholder: (_, __) => const ShimmerPlaceholder(),
          errorWidget: (_, __, ___) => const Icon(Icons.broken_image, size: 48),
        ),
      ),
    );
  }

  void _openFullScreen(BuildContext context) {
    Navigator.push(
      context,
      PageRouteBuilder(
        opaque: false,
        barrierColor: Colors.black87,
        pageBuilder: (_, __, ___) => _FullScreenImage(imageUrl: imageUrl, heroTag: heroTag),
        transitionsBuilder: (_, anim, __, child) =>
            FadeTransition(opacity: anim, child: child),
      ),
    );
  }
}

class _FullScreenImage extends StatelessWidget {
  final String imageUrl;
  final String? heroTag;

  const _FullScreenImage({required this.imageUrl, this.heroTag});

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      backgroundColor: Colors.transparent,
      body: Center(
        child: Hero(
          tag: heroTag ?? imageUrl,
          child: InteractiveViewer(
            minScale: 0.5,
            maxScale: 4.0,
            child: CachedNetworkImage(imageUrl: imageUrl),
          ),
        ),
      ),
    );
  }
}
```

---

### 3.4 Pull-to-Refresh Message List (Load More)

```dart
// lib/features/chat/widgets/message_list.dart
class MessageList extends StatefulWidget {
  final String chatId;
  const MessageList({super.key, required this.chatId});

  @override
  State<MessageList> createState() => _MessageListState();
}

class _MessageListState extends State<MessageList> {
  final ScrollController _scrollController = ScrollController();
  DocumentSnapshot? _lastDoc;
  bool _isLoadingMore = false;
  final List<Message> _messages = [];

  @override
  void initState() {
    super.initState();
    _scrollController.addListener(_onScroll);
    _loadInitial();
  }

  Future<void> _loadInitial() async {
    final query = await FirebaseFirestore.instance
        .collection('chats')
        .doc(widget.chatId)
        .collection('messages')
        .orderBy('createdAt', descending: true)
        .limit(20)
        .get();
    _lastDoc = query.docs.isNotEmpty ? query.docs.last : null;
    _messages.addAll(query.docs.map((d) => Message.fromDoc(d)).reversed);
    setState(() {});
  }

  Future<void> _loadMore() async {
    if (_isLoadingMore || _lastDoc == null) return;
    _isLoadingMore = true;

    final query = await FirebaseFirestore.instance
        .collection('chats')
        .doc(widget.chatId)
        .collection('messages')
        .orderBy('createdAt', descending: true)
        .startAfterDocument(_lastDoc!)
        .limit(20)
        .get();

    if (query.docs.isNotEmpty) {
      _lastDoc = query.docs.last;
      final newMessages = query.docs.map((d) => Message.fromDoc(d)).toList();
      // Prepend (karena descending)
      setState(() => _messages.insertAll(0, newMessages.reversed));
    }
    _isLoadingMore = false;
  }

  void _onScroll() {
    if (_scrollController.position.pixels <= 100 && !_isLoadingMore) {
      _loadMore();
    }
  }

  @override
  Widget build(BuildContext context) {
    return RefreshIndicator(
      onRefresh: _loadMore, // Pull down = load older
      child: ListView.builder(
        controller: _scrollController,
        reverse: true, // Baru di bawah
        itemCount: _messages.length + (_isLoadingMore ? 1 : 0),
        itemBuilder: (context, index) {
          if (index == _messages.length) {
            return const Center(
              child: Padding(
                padding: EdgeInsets.all(16),
                child: CircularProgressIndicator(),
              ),
            );
          }
          return MessageBubble(message: _messages[index]);
        },
      ),
    );
  }
}
```

---

## 4. Wiring Semuanya di `main.dart`

```dart
// lib/main.dart
void main() async {
  WidgetsFlutterBinding.ensureInitialized();
  await Firebase.initializeApp(options: DefaultFirebaseOptions.currentPlatform);

  // Init services
  await NotificationService().initialize();
  final presenceService = PresenceService();
  await presenceService.initialize();

  runApp(MyApp(presenceService: presenceService));
}

class MyApp extends StatelessWidget {
  final PresenceService presenceService;
  const MyApp({super.key, required this.presenceService});

  @override
  Widget build(BuildContext context) {
    return MultiProvider(
      providers: [
        ChangeNotifierProvider(create: (_) => AuthProvider()),
        Provider.value(value: presenceService),
      ],
      child: MaterialApp.router(
        routerConfig: router,
        theme: AppTheme.light,
        darkTheme: AppTheme.dark,
        themeMode: ThemeMode.system,
      ),
    );
  }
}
```

---

## 5. Checklist Sebelum Release

| Fitur | Status |
|-------|--------|
| Auth (Email/Google/Anonim) | ✅ Part 1 |
| Realtime 1-on-1 & Group Chat | ✅ Part 2 |
| Media (Image/Video/File) + Compression | ✅ Part 3 |
| Message UI (Bubble, Reply, Forward, Delete) | ✅ Part 3 |
| **Presence (Online/Offline/Last Seen)** | ✅ **Part 4** |
| **Push Notification (FCM + Local)** | ✅ **Part 4** |
| **Typing Indicator** | ✅ **Part 4** |
| **Read Receipts (Double Tick Blue)** | ✅ **Part 4** |
| **Image Zoom (Hero + InteractiveViewer)** | ✅ **Part 4** |
| **Pull-to-Refresh (Pagination)** | ✅ **Part 4** |
| Error Handling & Offline Queue | ⏳ Next series |
| Unit / Widget Test | ⏳ Next series |

---

## Penutup

Seri **Chat App 4 Part** selesai! 🎉 Kini kamu punya fondasi solid chat realtime: auth, Firestore streaming, media upload, presence, push notif, typing indicator, read receipts, image zoom, pagination.

**Next step** (kalau mau lanjut):
- **Offline-first** dengan Hive / Drift (cache message lokal)
- **End-to-End Encryption** (WebRTC / libsignal)
- **Voice/Video Call** (WebRTC / Agora / LiveKit)
- **Message Search** (Algolia / Typesense / Firestore full-text)
- **Bot / AI Assistant** integration

---

> **Coba sendiri!** Clone repo, tambah fitur, *share* ke sosial media dan tag **@ahsai001**. Happy coding! 🚀💙

---

*Artikel ini bagian dari seri 90 Hari Flutter. Baca artikel sebelumnya: [Flutter #77: Chat App Part 3](/blog/2026/11/28/flutter-77-chat-app-part-3-message-ui-media-group/)*