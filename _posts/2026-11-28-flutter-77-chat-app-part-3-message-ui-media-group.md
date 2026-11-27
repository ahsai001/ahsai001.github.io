---
layout: post
title: "Flutter #77: Chat App Part 3 - Message UI, Media Sharing & Group Chats"
date: 2026-11-28 07:00:00 +0700
categories: [flutter]
tags: [flutter, dart, tutorial, indonesia]
---
Halo semuanya! Kembali lagi di seri **Chat App** part 3. Di part 1 kita sudah setup project + Firebase Auth, part 2 kita bikin realtime messaging pakai Firestore. Nah hari ini kita level up UI pesan, tambahin fitur kirim gambar/file, dan bikin **group chat** biar bisa ngobrol bareng temen-temen sekaligus.

---

## 🎯 Apa yang Akan Dibahas Part 3?

1. **Message Bubble Custom** — UI balon chat kaya WhatsApp/Telegram (tail, warna beda sendiri/lawan, timestamp)
2. **Image & File Sharing** — Pick gambar dari gallery, upload ke Firebase Storage, tampil di chat
3. **Group Chat** — Buat grup, tambah member, realtime sync member list
4. **Read Receipt & Typing Indicator** — Double tick biru, indikator "sedang mengetik..."

---

## 1. Message Bubble Widget Reusable

Buat file `lib/widgets/message_bubble.dart`. Widget ini handle semua visual: tail, warna, alignment, timestamp, status read.

```dart
// lib/widgets/message_bubble.dart
import 'package:flutter/material.dart';
import 'package:intl/intl.dart';
import '../models/chat_message.dart';

class MessageBubble extends StatelessWidget {
  final ChatMessage message;
  final bool isMe;
  final bool showTail;
  final VoidCallback? onLongPress;
  final VoidCallback? onImageTap;

  const MessageBubble({
    super.key,
    required this.message,
    required this.isMe,
    this.showTail = true,
    this.onLongPress,
    this.onImageTap,
  });

  @override
  Widget build(BuildContext context) {
    final theme = Theme.of(context);
    final timeStr = DateFormat.Hm().format(message.timestamp.toDate());

    final bubbleColor = isMe
        ? theme.colorScheme.primaryContainer
        : theme.colorScheme.surfaceContainerHighest;
    final textColor = isMe
        ? theme.colorScheme.onPrimaryContainer
        : theme.colorScheme.onSurface;

    final radius = BorderRadius.only(
      topLeft: const Radius.circular(16),
      topRight: const Radius.circular(16),
      bottomLeft: Radius.circular(isMe ? 16 : (showTail ? 4 : 16)),
      bottomRight: Radius.circular(isMe ? (showTail ? 4 : 16) : 16),
    );

    return Align(
      alignment: isMe ? Alignment.centerRight : Alignment.centerLeft,
      child: Container(
        margin: const EdgeInsets.symmetric(vertical: 2, horizontal: 8),
        constraints: BoxConstraints(
          maxWidth: MediaQuery.of(context).size.width * 0.75,
        ),
        child: Column(
          crossAxisAlignment:
              isMe ? CrossAxisAlignment.end : CrossAxisAlignment.start,
          children: [
            // Bubble content
            GestureDetector(
              onLongPress: onLongPress,
              onTap: message.type == MessageType.image ? onImageTap : null,
              child: Container(
                padding: const EdgeInsets.symmetric(horizontal: 14, vertical: 10),
                decoration: BoxDecoration(
                  color: bubbleColor,
                  borderRadius: radius,
                  boxShadow: [
                    BoxShadow(
                      color: Colors.black.withOpacity(0.05),
                      blurRadius: 4,
                      offset: const Offset(0, 2),
                    ),
                  ],
                ),
                child: _buildContent(context, textColor),
              ),
            ),
            // Timestamp + read receipt
            Padding(
              padding: EdgeInsets.only(
                left: isMe ? 0 : 48,
                right: isMe ? 48 : 0,
                top: 4,
              ),
              child: Row(
                mainAxisSize: MainAxisSize.min,
                children: [
                  Text(
                    timeStr,
                    style: theme.textTheme.labelSmall?.copyWith(
                      color: theme.colorScheme.onSurfaceVariant,
                    ),
                  ),
                  if (isMe) ...[
                    const SizedBox(width: 4),
                    _buildReadReceipt(theme),
                  ],
                ],
              ),
            ),
          ],
        ),
      ),
    );
  }

  Widget _buildContent(BuildContext context, Color textColor) {
    switch (message.type) {
      case MessageType.text:
        return Text(message.content, style: TextStyle(color: textColor, fontSize: 16));
      case MessageType.image:
        return ClipRRect(
          borderRadius: BorderRadius.circular(12),
          child: Image.network(
            message.content,
            width: 220,
            fit: BoxFit.cover,
            loadingBuilder: (context, child, progress) {
              if (progress == null) return child;
              return SizedBox(
                width: 220,
                height: 150,
                child: Center(
                  child: CircularProgressIndicator(
                    value: progress.expectedTotalBytes != null
                        ? progress.cumulativeBytesLoaded / progress.expectedTotalBytes!
                        : null,
                    strokeWidth: 2,
                  ),
                ),
              );
            },
            errorBuilder: (_, __, ___) => Container(
              width: 220,
              height: 150,
              color: Colors.grey[300],
              child: const Icon(Icons.broken_image, size: 48),
            ),
          ),
        );
      case MessageType.file:
        return Row(
          mainAxisSize: MainAxisSize.min,
          children: [
            Icon(Icons.insert_drive_file, color: textColor, size: 28),
            const SizedBox(width: 8),
            Flexible(
              child: Text(
                message.metadata?['fileName'] ?? 'File',
                style: TextStyle(color: textColor),
                overflow: TextOverflow.ellipsis,
              ),
            ),
          ],
        );
      default:
        return Text(message.content, style: TextStyle(color: textColor));
    }
  }

  Widget _buildReadReceipt(ThemeData theme) {
    IconData icon;
    Color color;
    switch (message.status) {
      case MessageStatus.sending:
        icon = Icons.schedule;
        color = theme.colorScheme.onSurfaceVariant;
        break;
      case MessageStatus.sent:
        icon = Icons.check;
        color = theme.colorScheme.onSurfaceVariant;
        break;
      case MessageStatus.delivered:
        icon = Icons.done_all;
        color = theme.colorScheme.onSurfaceVariant;
        break;
      case MessageStatus.read:
        icon = Icons.done_all;
        color: Colors.blue;
        break;
      case MessageStatus.failed:
        icon = Icons.error_outline;
        color = theme.colorScheme.error;
        break;
    }
    return Icon(icon, size: 16, color: color);
  }
}
```

Model `ChatMessage` (sudah ada dari part 2, tapi diperluin enum type & status):

```dart
// lib/models/chat_message.dart
import 'package:cloud_firestore/cloud_firestore.dart';

enum MessageType { text, image, file }
enum MessageStatus { sending, sent, delivered, read, failed }

class ChatMessage {
  final String id;
  final String chatId;
  final String senderId;
  final String senderName;
  final String senderAvatar;
  final String content;
  final MessageType type;
  final MessageStatus status;
  final Timestamp timestamp;
  final Map<String, dynamic>? metadata; // untuk fileName, fileSize, dll
  final Map<String, dynamic>? readBy; // userId -> timestamp

  ChatMessage({
    required this.id,
    required this.chatId,
    required this.senderId,
    required this.senderName,
    required this.senderAvatar,
    required this.content,
    this.type = MessageType.text,
    this.status = MessageStatus.sending,
    required this.timestamp,
    this.metadata,
    this.readBy,
  });

  factory ChatMessage.fromMap(String id, Map<String, dynamic> map) {
    return ChatMessage(
      id: id,
      chatId: map['chatId'] ?? '',
      senderId: map['senderId'] ?? '',
      senderName: map['senderName'] ?? '',
      senderAvatar: map['senderAvatar'] ?? '',
      content: map['content'] ?? '',
      type: MessageType.values.byName(map['type'] ?? 'text'),
      status: MessageStatus.values.byName(map['status'] ?? 'sending'),
      timestamp: map['timestamp'] ?? Timestamp.now(),
      metadata: map['metadata'],
      readBy: Map<String, dynamic>.from(map['readBy'] ?? {}),
    );
  }

  Map<String, dynamic> toMap() {
    return {
      'chatId': chatId,
      'senderId': senderId,
      'senderName': senderName,
      'senderAvatar': senderAvatar,
      'content': content,
      'type': type.name,
      'status': status.name,
      'timestamp': timestamp,
      'metadata': metadata,
      'readBy': readBy,
    };
  }

  ChatMessage copyWith({
    String? id,
    MessageStatus? status,
    Map<String, dynamic>? readBy,
  }) {
    return ChatMessage(
      id: id ?? this.id,
      chatId: chatId,
      senderId: senderId,
      senderName: senderName,
      senderAvatar: senderAvatar,
      content: content,
      type: type,
      status: status ?? this.status,
      timestamp: timestamp,
      metadata: metadata,
      readBy: readBy ?? this.readBy,
    );
  }
}
```

---

## 2. Image Picker & Upload ke Firebase Storage

Tambah dependency di `pubspec.yaml`:

```yaml
dependencies:
  image_picker: ^1.0.7
  firebase_storage: ^11.6.0
  path_provider: ^2.1.2
  mime: ^1.0.4
```

Service upload (`lib/services/storage_service.dart`):

```dart
// lib/services/storage_service.dart
import 'dart:io';
import 'package:firebase_storage/firebase_storage.dart';
import 'package:mime/mime.dart';

class StorageService {
  final FirebaseStorage _storage = FirebaseStorage.instance;

  Future<String> uploadChatFile({
    required File file,
    required String chatId,
    required String senderId,
    Function(double progress)? onProgress,
  }) async {
    final mimeType = lookupMimeType(file.path) ?? 'application/octet-stream';
    final extension = mimeType.split('/').last;
    final fileName = '${DateTime.now().millisecondsSinceEpoch}.$extension';
    final path = 'chats/$chatId/$senderId/$fileName';

    final ref = _storage.ref().child(path);
    final uploadTask = ref.putFile(file);

    uploadTask.snapshotEvents.listen((event) {
      final progress = event.bytesTransferred / event.totalBytes;
      onProgress?.call(progress);
    });

    final snapshot = await uploadTask;
    return await snapshot.ref.getDownloadURL();
  }

  Future<void> deleteFile(String downloadUrl) async {
    try {
      await _storage.refFromURL(downloadUrl).delete();
    } catch (_) {}
  }
}
```

---

## 3. Chat Input Field dengan Attachment

Widget input chat lengkap (`lib/widgets/chat_input_field.dart`):

```dart
// lib/widgets/chat_input_field.dart
import 'dart:io';
import 'package:flutter/material.dart';
import 'package:image_picker/image_picker.dart';
import '../services/storage_service.dart';
import '../services/chat_service.dart';
import '../models/chat_message.dart';

class ChatInputField extends StatefulWidget {
  final String chatId;
  final String currentUserId;
  final String currentUserName;
  final String currentUserAvatar;
  final ChatService chatService;
  final StorageService storageService;
  final VoidCallback? onTypingStart;
  final VoidCallback? onTypingStop;

  const ChatInputField({
    super.key,
    required this.chatId,
    required this.currentUserId,
    required this.currentUserName,
    required this.currentUserAvatar,
    required this.chatService,
    required this.storageService,
    this.onTypingStart,
    this.onTypingStop,
  });

  @override
  State<ChatInputField> createState() => _ChatInputFieldState();
}

class _ChatInputFieldState extends State<ChatInputField> {
  final _controller = TextEditingController();
  final _focusNode = FocusNode();
  final _picker = ImagePicker();
  bool _showAttachments = false;
  bool _isUploading = false;
  double _uploadProgress = 0;

  @override
  void initState() {
    super.initState();
    _controller.addListener(_onTextChanged);
    _focusNode.addListener(_onFocusChanged);
  }

  void _onTextChanged() {
    if (_controller.text.isNotEmpty) {
      widget.onTypingStart?.call();
    } else {
      widget.onTypingStop?.call();
    }
  }

  void _onFocusChanged() {
    if (!_focusNode.hasFocus) {
      widget.onTypingStop?.call();
    }
  }

  Future<void> _pickAndSendImage() async {
    final picked = await _picker.pickImage(
      source: ImageSource.gallery,
      maxWidth: 1920,
      imageQuality: 80,
    );
    if (picked == null) return;

    await _sendFile(File(picked.path), MessageType.image);
  }

  Future<void> _pickAndSendFile() async {
    final picked = await _picker.pickMedia();
    if (picked == null) return;

    await _sendFile(File(picked.path), MessageType.file);
  }

  Future<void> _sendFile(File file, MessageType type) async {
    setState(() {
      _isUploading = true;
      _uploadProgress = 0;
    });

    try {
      final url = await widget.storageService.uploadChatFile(
        file: file,
        chatId: widget.chatId,
        senderId: widget.currentUserId,
        onProgress: (p) => setState(() => _uploadProgress = p),
      );

      final message = ChatMessage(
        id: '', // akan di-generate Firestore
        chatId: widget.chatId,
        senderId: widget.currentUserId,
        senderName: widget.currentUserName,
        senderAvatar: widget.currentUserAvatar,
        content: url,
        type: type,
        status: MessageStatus.sending,
        timestamp: Timestamp.now(),
        metadata: {
          'fileName': file.path.split('/').last,
          'fileSize': await file.length(),
        },
      );

      await widget.chatService.sendMessage(message);
    } catch (e) {
      if (mounted) {
        ScaffoldMessenger.of(context).showSnackBar(
          SnackBar(content: Text('Gagal kirim file: $e')),
        );
      }
    } finally {
      if (mounted) {
        setState(() {
          _isUploading = false;
          _uploadProgress = 0;
        });
      }
    }
  }

  void _sendTextMessage() {
    final text = _controller.text.trim();
    if (text.isEmpty) return;

    final message = ChatMessage(
      id: '',
      chatId: widget.chatId,
      senderId: widget.currentUserId,
      senderName: widget.currentUserName,
      senderAvatar: widget.currentUserAvatar,
      content: text,
      type: MessageType.text,
      status: MessageStatus.sending,
      timestamp: Timestamp.now(),
    );

    widget.chatService.sendMessage(message);
    _controller.clear();
    widget.onTypingStop?.call();
  }

  @override
  Widget build(BuildContext context) {
    final theme = Theme.of(context);

    return Column(
      mainAxisSize: MainAxisSize.min,
      children: [
        if (_showAttachments)
          _buildAttachmentSheet(theme),
        Container(
          padding: const EdgeInsets.symmetric(horizontal: 8, vertical: 8),
          decoration: BoxDecoration(
            color: theme.colorScheme.surface,
            border: Border(
              top: BorderSide(
                color: theme.colorScheme.outlineVariant,
                width: 0.5,
              ),
            ),
          ),
          child: SafeArea(
            top: false,
            child: Row(
              children: [
                IconButton(
                  icon: Icon(
                    _showAttachments ? Icons.close : Icons.add,
                    color: theme.colorScheme.primary,
                  ),
                  onPressed: () => setState(() => _showAttachments = !_showAttachments),
                ),
                Expanded(
                  child: TextField(
                    controller: _controller,
                    focusNode: _focusNode,
                    decoration: InputDecoration(
                      hintText: 'Ketik pesan...',
                      border: OutlineInputBorder(
                        borderRadius: BorderRadius.circular(24),
                        borderSide: BorderSide.none,
                      ),
                      filled: true,
                      fillColor: theme.colorScheme.surfaceContainerHighest,
                      contentPadding: const EdgeInsets.symmetric(horizontal: 16, vertical: 10),
                    ),
                    maxLines: null,
                    keyboardType: TextInputType.multiline,
                    textCapitalization: TextCapitalization.sentences,
                    onSubmitted: (_) => _sendTextMessage(),
                  ),
                ),
                const SizedBox(width: 8),
                _isUploading
                    ? SizedBox(
                        width: 40,
                        height: 40,
                        child: CircularProgressIndicator(
                          value: _uploadProgress > 0 ? _uploadProgress : null,
                          strokeWidth: 2,
                        ),
                      )
                    : IconButton(
                        icon: Icon(Icons.send, color: theme.colorScheme.primary),
                        onPressed: _sendTextMessage,
                      ),
              ],
            ),
          ),
        ),
      ],
    );
  }

  Widget _buildAttachmentSheet(ThemeData theme) {
    return Container(
      padding: const EdgeInsets.all(16),
      decoration: BoxDecoration(
        color: theme.colorScheme.surface,
        border: Border(
          top: BorderSide(color: theme.colorScheme.outlineVariant, width: 0.5),
        ),
      ),
      child: Row(
        mainAxisAlignment: MainAxisAlignment.spaceEvenly,
        children: [
          _AttachmentOption(
            icon: Icons.photo_library,
            label: 'Galeri',
            color: Colors.purple,
            onTap: _pickAndSendImage,
          ),
          _AttachmentOption(
            icon: Icons.camera_alt,
            label: 'Kamera',
            color: Colors.blue,
            onTap: () async {
              final picked = await _picker.pickImage(source: ImageSource.camera);
              if (picked != null) await _sendFile(File(picked.path), MessageType.image);
            },
          ),
          _AttachmentOption(
            icon: Icons.insert_drive_file,
            label: 'File',
            color: Colors.orange,
            onTap: _pickAndSendFile,
          ),
          _AttachmentOption(
            icon: Icons.location_on,
            label: 'Lokasi',
            color: Colors.green,
            onTap: () {
              // TODO: implement location sharing
            },
          ),
        ],
      ),
    );
  }
}

class _AttachmentOption extends StatelessWidget {
  final IconData icon;
  final String label;
  final Color color;
  final VoidCallback onTap;

  const _AttachmentOption({
    required this.icon,
    required this.label,
    required this.color,
    required this.onTap,
  });

  @override
  Widget build(BuildContext context) {
    return InkWell(
      onTap: onTap,
      borderRadius: BorderRadius.circular(16),
      child: Padding(
        padding: const EdgeInsets.all(12),
        child: Column(
          mainAxisSize: MainAxisSize.min,
          children: [
            Container(
              padding: const EdgeInsets.all(16),
              decoration: BoxDecoration(
                color: color.withOpacity(0.15),
                shape: BoxShape.circle,
              ),
              child: Icon(icon, color: color, size: 28),
            ),
            const SizedBox(height: 8),
            Text(label, style: const TextStyle(fontSize: 12)),
          ],
        ),
      ),
    );
  }
}
```

---

## 4. Group Chat: Model & Service

Model `ChatRoom` diperluin untuk grup:

```dart
// lib/models/chat_room.dart
import 'package:cloud_firestore/cloud_firestore.dart';

enum ChatType { direct, group }

class ChatRoom {
  final String id;
  final ChatType type;
  final String name; // untuk grup
  final String? avatar; // untuk grup
  final List<String> memberIds;
  final Map<String, dynamic> memberInfo; // userId -> {name, avatar}
  final String? lastMessage;
  final Timestamp? lastMessageTime;
  final String? lastMessageSenderId;
  final Map<String, int> unreadCount; // userId -> count
  final Map<String, Timestamp> lastRead; // userId -> timestamp
  final Timestamp createdAt;
  final String createdBy;

  ChatRoom({
    required this.id,
    required this.type,
    required this.name,
    this.avatar,
    required this.memberIds,
    required this.memberInfo,
    this.lastMessage,
    this.lastMessageTime,
    this.lastMessageSenderId,
    required this.unreadCount,
    required this.lastRead,
    required this.createdAt,
    required this.createdBy,
  });

  factory ChatRoom.fromMap(String id, Map<String, dynamic> map) {
    return ChatRoom(
      id: id,
      type: ChatType.values.byName(map['type'] ?? 'direct'),
      name: map['name'] ?? '',
      avatar: map['avatar'],
      memberIds: List<String>.from(map['memberIds'] ?? []),
      memberInfo: Map<String, dynamic>.from(map['memberInfo'] ?? {}),
      lastMessage: map['lastMessage'],
      lastMessageTime: map['lastMessageTime'],
      lastMessageSenderId: map['lastMessageSenderId'],
      unreadCount: Map<String, int>.from(map['unreadCount'] ?? {}),
      lastRead: (map['lastRead'] as Map<String, dynamic>?)
              ?.map((k, v) => MapEntry(k, v as Timestamp)) ?? {},
      createdAt: map['createdAt'] ?? Timestamp.now(),
      createdBy: map['createdBy'] ?? '',
    );
  }

  Map<String, dynamic> toMap() {
    return {
      'type': type.name,
      'name': name,
      'avatar': avatar,
      'memberIds': memberIds,
      'memberInfo': memberInfo,
      'lastMessage': lastMessage,
      'lastMessageTime': lastMessageTime,
      'lastMessageSenderId': lastMessageSenderId,
      'unreadCount': unreadCount,
      'lastRead': lastRead,
      'createdAt': createdAt,
      'createdBy': createdBy,
    };
  }

  // Helper: nama tampilan untuk user tertentu
  String getDisplayName(String currentUserId) {
    if (type == ChatType.direct) {
      final otherId = memberIds.firstWhere((id) => id != currentUserId, orElse: () => '');
      return memberInfo[otherId]?['name'] ?? 'Unknown';
    }
    return name;
  }

  // Helper: avatar tampilan
  String? getDisplayAvatar(String currentUserId) {
    if (type == ChatType.direct) {
      final otherId = memberIds.firstWhere((id) => id != currentUserId, orElse: () => '');
      return memberInfo[otherId]?['avatar'];
    }
    return avatar;
  }

  int getUnreadCount(String userId) => unreadCount[userId] ?? 0;
}
```

Service buat grup (`lib/services/chat_service.dart` - tambahan method):

```dart
// Di ChatService class
Future<String> createGroupChat({
  required String name,
  required List<String> memberIds,
  required String currentUserId,
  required String currentUserName,
  required String currentUserAvatar,
  String? avatarUrl,
}) async {
  final allMembers = [...memberIds, currentUserId].toSet().toList();
  
  final memberInfo = <String, dynamic>{};
  for (final id in allMembers) {
    if (id == currentUserId) {
      memberInfo[id] = {'name': currentUserName, 'avatar': currentUserAvatar};
    } else {
      final userDoc = await _firestore.collection('users').doc(id).get();
      memberInfo[id] = userDoc.data() ?? {'name': 'User', 'avatar': ''};
    }
  }

  final roomRef = _firestore.collection('chatRooms').doc();
  final unreadCount = <String, int>{};
  for (final id in allMembers) {
    unreadCount[id] = 0;
  }

  final room = ChatRoom(
    id: roomRef.id,
    type: ChatType.group,
    name: name,
    avatar: avatarUrl,
    memberIds: allMembers,
    memberInfo: memberInfo,
    unreadCount: unreadCount,
    lastRead: {},
    createdAt: Timestamp.now(),
    createdBy: currentUserId,
  );

  await roomRef.set(room.toMap());
  return roomRef.id;
}

Future<void> addMembersToGroup({
  required String chatId,
  required List<String> newMemberIds,
}) async {
  final roomRef = _firestore.collection('chatRooms').doc(chatId);
  
  await _firestore.runTransaction((transaction) async {
    final snap = await transaction.get(roomRef);
    if (!snap.exists) throw Exception('Group tidak ditemukan');
    
    final data = snap.data()!;
    final currentMembers = List<String>.from(data['memberIds']);
    final memberInfo = Map<String, dynamic>.from(data['memberInfo']);
    final unreadCount = Map<String, int>.from(data['unreadCount']);
    
    for (final id in newMemberIds) {
      if (!currentMembers.contains(id)) {
        currentMembers.add(id);
        final userDoc = await _firestore.collection('users').doc(id).get();
        memberInfo[id] = userDoc.data() ?? {'name': 'User', 'avatar': ''};
        unreadCount[id] = 0;
      }
    }
    
    transaction.update(roomRef, {
      'memberIds': currentMembers,
      'memberInfo': memberInfo,
      'unreadCount': unreadCount,
    });
  });
}

Future<void> leaveGroup(String chatId, String userId) async {
  final roomRef = _firestore.collection('chatRooms').doc(chatId);
  
  await _firestore.runTransaction((transaction) async {
    final snap = await transaction.get(roomRef);
    if (!snap.exists) return;
    
    final data = snap.data()!;
    final currentMembers = List<String>.from(data['memberIds']);
    final memberInfo = Map<String, dynamic>.from(data['memberInfo']);
    final unreadCount = Map<String, int>.from(data['unreadCount']);
    
    currentMembers.remove(userId);
    memberInfo.remove(userId);
    unreadCount.remove(userId);
    
    // Kalau member tinggal 1, hapus grup
    if (currentMembers.length <= 1) {
      transaction.delete(roomRef);
      // TODO: hapus subcollection messages
    } else {
      transaction.update(roomRef, {
        'memberIds': currentMembers,
        'memberInfo': memberInfo,
        'unreadCount': unreadCount,
      });
    }
  });
}
```

---

## 5. Typing Indicator Realtime

Pakai Firestore `presence` collection atau field di `chatRooms`:

```dart
// Di ChatService
Stream<List<String>> getTypingUsersStream(String chatId, String currentUserId) {
  return _firestore
      .collection('chatRooms')
      .doc(chatId)
      .collection('typing')
      .where('userId', isNotEqualTo: currentUserId)
      .where('isTyping', isEqualTo: true)
      .snapshots()
      .map((snap) => snap.docs.map((d) => d.data()['userId'] as String).toList());
}

Future<void> setTyping(String chatId, String userId, bool isTyping) async {
  await _firestore
      .collection('chatRooms')
      .doc(chatId)
      .collection('typing')
      .doc(userId)
      .set({'userId': userId, 'isTyping': isTyping, 'updatedAt': FieldValue.serverTimestamp()});
}
```

Di UI chat screen, listen stream & tampilkan:

```dart
// Di ChatScreen build method
StreamBuilder<List<String>>(
  stream: chatService.getTypingUsersStream(widget.chatId, currentUserId),
  builder: (context, snapshot) {
    final typingUsers = snapshot.data ?? [];
    if (typingUsers.isEmpty) return const SizedBox.shrink();
    
    final names = typingUsers.map((id) => 
      widget.chatRoom.memberInfo[id]?['name'] ?? 'Someone'
    ).join(', ');
    
    return Padding(
      padding: const EdgeInsets.symmetric(horizontal: 16, vertical: 4),
      child: Row(
        children: [
          SizedBox(
            width: 16, height: 16,
            child: CircularProgressIndicator(strokeWidth: 2),
          ),
          const SizedBox(width: 8),
          Text('$names sedang mengetik...', style: theme.textTheme.bodySmall),
        ],
      ),
    );
  },
)
```

---

## 6. Read Receipt Logic

Update `lastRead` tiap user buka chat, dan update status pesan jadi `read`:

```dart
// Di ChatService
Future<void> markAsRead(String chatId, String userId) async {
  final roomRef = _firestore.collection('chatRooms').doc(chatId);
  
  await _firestore.runTransaction((transaction) async {
    final roomSnap = await transaction.get(roomRef);
    if (!roomSnap.exists) return;
    
    final data = roomSnap.data()!;
    final lastRead = Map<String, Timestamp>.from(data['lastRead'] ?? {});
    lastRead[userId] = Timestamp.now();
    
    final unreadCount = Map<String, int>.from(data['unreadCount'] ?? {});
    unreadCount[userId] = 0;
    
    transaction.update(roomRef, {
      'lastRead': lastRead,
      'unreadCount': unreadCount,
    });
  });

  // Update status pesan jadi read
  final messagesQuery = await _firestore
      .collection('chatRooms')
      .doc(chatId)
      .collection('messages')
      .where('senderId', isNotEqualTo: userId)
      .where('status', whereIn: ['sent', 'delivered'])
      .get();
  
  final batch = _firestore.batch();
  for (final doc in messagesQuery.docs) {
    batch.update(doc.reference, {'status': 'read', 'readBy.$userId': Timestamp.now()});
  }
  await batch.commit();
}
```

Di `ChatScreen.initState()` panggil `markAsRead` dan listen perubahan status pesan untuk update UI bubble.

---

## 7. Group Info & Manage Members Screen

Buat screen sederhana untuk lihat member, keluar grup, atau tambah member (admin):

```dart
// lib/screens/group_info_screen.dart
class GroupInfoScreen extends ConsumerWidget {
  final ChatRoom chatRoom;
  final String currentUserId;

  const GroupInfoScreen({super.key, required this.chatRoom, required this.currentUserId});

  @override
  Widget build(BuildContext context, WidgetRef ref) {
    final isAdmin = chatRoom.createdBy == currentUserId;
    final members = chatRoom.memberIds;

    return Scaffold(
      appBar: AppBar(title: Text(chatRoom.name)),
      body: ListView(
        children: [
          if (chatRoom.avatar != null)
            Center(
              child: CircleAvatar(
                radius: 50,
                backgroundImage: NetworkImage(chatRoom.avatar!),
              ),
            ),
          const SizedBox(height: 16),
          Center(child: Text(chatRoom.name, style: Theme.of(context).textTheme.headlineSmall)),
          const Divider(),
          ListTile(
            leading: const Icon(Icons.people),
            title: Text('Anggota (${members.length})'),
            trailing: isAdmin
                ? IconButton(
                    icon: const Icon(Icons.person_add),
                    onPressed: () => _showAddMemberDialog(context),
                  )
                : null,
          ),
          ...members.map((id) {
            final info = chatRoom.memberInfo[id] ?? {};
            final isCurrentUser = id == currentUserId;
            final isCreator = id == chatRoom.createdBy;
            
            return ListTile(
              leading: CircleAvatar(
                backgroundImage: info['avatar'] != null 
                    ? NetworkImage(info['avatar']) 
                    : null,
                child: info['avatar'] == null ? Text(info['name']?[0]?.toUpperCase() ?? '?') : null,
              ),
              title: Text(info['name'] ?? 'Unknown'),
              subtitle: Text(isCreator ? 'Admin' : (isCurrentUser ? 'Anda' : 'Anggota')),
              trailing: isAdmin && !isCurrentUser && !isCreator
                  ? IconButton(
                      icon: const Icon(Icons.remove_circle, color: Colors.red),
                      onPressed: () => _removeMember(id),
                    )
                  : null,
            );
          }),
          if (!isAdmin)
            ListTile(
              leading: const Icon(Icons.exit_to_app, color: Colors.red),
              title: const Text('Keluar Grup', style: TextStyle(color: Colors.red)),
              onTap: () => _confirmLeave(context),
            ),
        ],
      ),
    );
  }
}
```

---

## 🎯 Kesimpulan

Part 3 ini bikin chat app kita **sekali pakai**:
- ✅ **Message Bubble** custom kaya aplikasi chat beneran
- ✅ **Image & File Sharing** via Firebase Storage
- ✅ **Group Chat** dengan manajemen member
- ✅ **Typing Indicator** realtime
- ✅ **Read Receipt** (double tick biru)

Part 4 (final) kita bakal bahas:
- Push Notification (FCM) kalau app di background/kill
- Offline support & local cache (Hive/Isar)
- Message reactions, reply, forward
- Search message & media gallery
- Backup & export chat

---

## 💻 Source Code Lengkap

Semua kode ada di repo GitHub: [github.com/ahsai001/flutter-chat-app](https://github.com/ahsai001/flutter-chat-app) (branch `part-3-media-group`).

---

**Coba sendiri!** Share ke sosial media dan tag **@ahsai001** biar aku lihat hasilnya 🚀