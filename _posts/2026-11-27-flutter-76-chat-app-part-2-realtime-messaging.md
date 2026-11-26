---
layout: post
title: "Flutter #76: Chat App Part 2 - Real-time Messaging dengan Firebase"
date: 2026-11-27 07:00:00 +0700
categories: [flutter]
tags: [flutter, dart, tutorial, indonesia, firebase, chat, realtime]
---

Halo flutter developers! 👋

Masuk ke **Flutter #76**, kita lanjutkan seri *Chat App* ke bagian ke-2. Kalau Part 1 kemarin kita sudah setup project, Firebase Auth, dan UI dasar login/register, hari ini kita bakal bikin **real-time messaging** menggunakan **Cloud Firestore**.

Kita akan cover:
1. Struktur data chat di Firestore
2. StreamBuilder untuk real-time listener
3. Kirim pesan (text & gambar)
4. UI bubble chat yang rapi

---

## 📦 1. Struktur Data di Firestore

Kita butuh 2 collection utama:

```
chats (collection)
  └── {chatId} (document)
        ├── participants: array[string]  // [userId1, userId2]
        ├── lastMessage: string
        ├── lastMessageTime: timestamp
        └── messages (subcollection)
              └── {messageId} (document)
                    ├── senderId: string
                    ├── text: string
                    ├── imageUrl: string? (nullable)
                    ├── timestamp: timestamp
                    └── isRead: boolean
```

Kenapa pakai subcollection `messages`? Agar query pesan per chat lebih efisien dan tidak bikin document `chats` membengkak.

---

## 🔥 2. Setup ChatService

Buat file `lib/services/chat_service.dart`:

```dart
import 'package:cloud_firestore/cloud_firestore.dart';
import 'package:firebase_auth/firebase_auth.dart';

class ChatService {
  final FirebaseFirestore _firestore = FirebaseFirestore.instance;
  final FirebaseAuth _auth = FirebaseAuth.instance;

  // ──────────────────────────────────────────────
  // GET OR CREATE CHAT ROOM
  // ──────────────────────────────────────────────
  Future<String> getOrCreateChatRoom(String otherUserId) async {
    final currentUserId = _auth.currentUser!.uid;
    final participants = [currentUserId, otherUserId]..sort();

    // Cek apakah chat room sudah ada
    final query = await _firestore
        .collection('chats')
        .where('participants', isEqualTo: participants)
        .limit(1)
        .get();

    if (query.docs.isNotEmpty) {
      return query.docs.first.id;
    }

    // Buat baru
    final docRef = await _firestore.collection('chats').add({
      'participants': participants,
      'lastMessage': '',
      'lastMessageTime': FieldValue.serverTimestamp(),
      'createdAt': FieldValue.serverTimestamp(),
    });

    return docRef.id;
  }

  // ──────────────────────────────────────────────
  // STREAM MESSAGES (REAL-TIME)
  // ──────────────────────────────────────────────
  Stream<QuerySnapshot> getMessagesStream(String chatId) {
    return _firestore
        .collection('chats')
        .doc(chatId)
        .collection('messages')
        .orderBy('timestamp', descending: true)
        .snapshots();
  }

  // ──────────────────────────────────────────────
  // SEND TEXT MESSAGE
  // ──────────────────────────────────────────────
  Future<void> sendMessage({
    required String chatId,
    required String text,
    String? imageUrl,
  }) async {
    final currentUserId = _auth.currentUser!.uid;
    final timestamp = FieldValue.serverTimestamp();

    // 1. Tambah ke subcollection messages
    await _firestore
        .collection('chats')
        .doc(chatId)
        .collection('messages')
        .add({
      'senderId': currentUserId,
      'text': text,
      'imageUrl': imageUrl,
      'timestamp': timestamp,
      'isRead': false,
    });

    // 2. Update lastMessage di document chat (untuk list chat)
    await _firestore.collection('chats').doc(chatId).update({
      'lastMessage': imageUrl != null ? '📷 Gambar' : text,
      'lastMessageTime': timestamp,
    });
  }

  // ──────────────────────────────────────────────
  // MARK AS READ
  // ──────────────────────────────────────────────
  Future<void> markAsRead(String chatId) async {
    final currentUserId = _auth.currentUser!.uid;
    final unreadMessages = await _firestore
        .collection('chats')
        .doc(chatId)
        .collection('messages')
        .where('senderId', isNotEqualTo: currentUserId)
        .where('isRead', isEqualTo: false)
        .get();

    final batch = _firestore.batch();
    for (final doc in unreadMessages.docs) {
      batch.update(doc.reference, {'isRead': true});
    }
    await batch.commit();
  }
}
```

> **Catatan:** `FieldValue.serverTimestamp()` memastikan timestamp konsisten di server, bukan bergantung jam device user.

---

## 💬 3. Chat Screen dengan StreamBuilder

Buat `lib/screens/chat_screen.dart`:

```dart
import 'package:flutter/material.dart';
import 'package:cloud_firestore/cloud_firestore.dart';
import 'package:firebase_auth/firebase_auth.dart';
import '../services/chat_service.dart';

class ChatScreen extends StatefulWidget {
  final String chatId;
  final String otherUserName;
  final String otherUserId;

  const ChatScreen({
    super.key,
    required this.chatId,
    required this.otherUserName,
    required this.otherUserId,
  });

  @override
  State<ChatScreen> createState() => _ChatScreenState();
}

class _ChatScreenState extends State<ChatScreen> {
  final ChatService _chatService = ChatService();
  final TextEditingController _messageController = TextEditingController();
  final ScrollController _scrollController = ScrollController();
  final String _currentUserId = FirebaseAuth.instance.currentUser!.uid;

  @override
  void initState() {
    super.initState();
    _chatService.markAsRead(widget.chatId);
  }

  @override
  void dispose() {
    _messageController.dispose();
    _scrollController.dispose();
    super.dispose();
  }

  void _sendMessage() {
    final text = _messageController.text.trim();
    if (text.isEmpty) return;

    _chatService.sendMessage(chatId: widget.chatId, text: text);
    _messageController.clear();
    _scrollToBottom();
  }

  void _scrollToBottom() {
    WidgetsBinding.instance.addPostFrameCallback((_) {
      if (_scrollController.hasClients) {
        _scrollController.animateTo(
          0,
          duration: const Duration(milliseconds: 300),
          curve: Curves.easeOut,
        );
      }
    });
  }

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(
        title: Text(widget.otherUserName),
        centerTitle: true,
      ),
      body: Column(
        children: [
          // ── LIST PESAN (REAL-TIME) ─────────────────────
          Expanded(
            child: StreamBuilder<QuerySnapshot>(
              stream: _chatService.getMessagesStream(widget.chatId),
              builder: (context, snapshot) {
                if (snapshot.connectionState == ConnectionState.waiting) {
                  return const Center(child: CircularProgressIndicator());
                }
                if (!snapshot.hasData || snapshot.data!.docs.isEmpty) {
                  return const Center(child: Text('Belum ada pesan. Mulai ngobrol!'));
                }

                final messages = snapshot.data!.docs;

                return ListView.builder(
                  controller: _scrollController,
                  reverse: true, // Pesan terbaru di bawah
                  padding: const EdgeInsets.all(16),
                  itemCount: messages.length,
                  itemBuilder: (context, index) {
                    final doc = messages[index];
                    final data = doc.data() as Map<String, dynamic>;
                    final isMe = data['senderId'] == _currentUserId;

                    return _buildMessageBubble(data, isMe);
                  },
                );
              },
            ),
          ),

          // ── INPUT PESAN ────────────────────────────────
          _buildMessageInput(),
        ],
      ),
    );
  }

  Widget _buildMessageBubble(Map<String, dynamic> data, bool isMe) {
    final text = data['text'] ?? '';
    final imageUrl = data['imageUrl'] as String?;
    final timestamp = data['timestamp'] as Timestamp?;
    final timeString = timestamp != null
        ? _formatTime(timestamp.toDate())
        : '';

    return Align(
      alignment: isMe ? Alignment.centerRight : Alignment.centerLeft,
      child: Container(
        margin: const EdgeInsets.symmetric(vertical: 4),
        padding: const EdgeInsets.symmetric(horizontal: 16, vertical: 10),
        constraints: BoxConstraints(
          maxWidth: MediaQuery.of(context).size.width * 0.75,
        ),
        decoration: BoxDecoration(
          color: isMe ? Theme.of(context).primaryColor : Colors.grey[300],
          borderRadius: BorderRadius.only(
            topLeft: const Radius.circular(16),
            topRight: const Radius.circular(16),
            bottomLeft: Radius.circular(isMe ? 16 : 4),
            bottomRight: Radius.circular(isMe ? 4 : 16),
          ),
        ),
        child: Column(
          crossAxisAlignment:
              isMe ? CrossAxisAlignment.end : CrossAxisAlignment.start,
          children: [
            if (imageUrl != null && imageUrl.isNotEmpty)
              ClipRRect(
                borderRadius: BorderRadius.circular(8),
                child: Image.network(
                  imageUrl,
                  width: 200,
                  height: 200,
                  fit: BoxFit.cover,
                  loadingBuilder: (context, child, progress) {
                    if (progress == null) return child;
                    return Container(
                      width: 200,
                      height: 200,
                      color: Colors.grey[200],
                      child: const Center(child: CircularProgressIndicator()),
                    );
                  },
                ),
              ),
            if (text.isNotEmpty)
              Text(
                text,
                style: TextStyle(
                  color: isMe ? Colors.white : Colors.black87,
                  fontSize: 16,
                ),
              ),
            const SizedBox(height: 4),
            Row(
              mainAxisSize: MainAxisSize.min,
              children: [
                Text(
                  timeString,
                  style: TextStyle(
                    color: isMe ? Colors.white70 : Colors.black54,
                    fontSize: 11,
                  ),
                ),
                if (isMe) ...[
                  const SizedBox(width: 4),
                  Icon(
                    data['isRead'] == true
                        ? Icons.done_all
                        : Icons.done,
                    size: 14,
                    color: data['isRead'] == true ? Colors.blue : Colors.white70,
                  ),
                ],
              ],
            ),
          ],
        ),
      ),
    );
  }

  Widget _buildMessageInput() {
    return Container(
      padding: const EdgeInsets.symmetric(horizontal: 12, vertical: 8),
      decoration: BoxDecoration(
        color: Theme.of(context).cardColor,
        boxShadow: [
          BoxShadow(
            color: Colors.black.withOpacity(0.05),
            blurRadius: 4,
            offset: const Offset(0, -2),
          ),
        ],
      ),
      child: Row(
        children: [
          // Tombol kirim gambar (optional)
          IconButton(
            icon: const Icon(Icons.image_outlined),
            onPressed: _pickAndSendImage,
            tooltip: 'Kirim Gambar',
          ),
          Expanded(
            child: TextField(
              controller: _messageController,
              decoration: const InputDecoration(
                hintText: 'Ketik pesan...',
                border: InputBorder.none,
                contentPadding: EdgeInsets.symmetric(horizontal: 16, vertical: 12),
                filled: true,
                fillColor: Colors.transparent,
              ),
              maxLines: null,
              textInputAction: TextInputAction.send,
              onSubmitted: (_) => _sendMessage(),
            ),
          ),
          IconButton(
            icon: const Icon(Icons.send),
            onPressed: _sendMessage,
            color: Theme.of(context).primaryColor,
          ),
        ],
      ),
    );
  }

  Future<void> _pickAndSendImage() async {
    // TODO: Implement image picker (image_picker package)
    // Upload ke Firebase Storage, lalu kirim URL via sendMessage(imageUrl: url)
    ScaffoldMessenger.of(context).showSnackBar(
      const SnackBar(content: Text('Fitur kirim gambar coming soon!')),
    );
  }

  String _formatTime(DateTime dateTime) {
    final now = DateTime.now();
    if (dateTime.day == now.day &&
        dateTime.month == now.month &&
        dateTime.year == now.year) {
      return '${dateTime.hour.toString().padLeft(2, '0')}:${dateTime.minute.toString().padLeft(2, '0')}';
    }
    return '${dateTime.day}/${dateTime.month} ${dateTime.hour.toString().padLeft(2, '0')}:${dateTime.minute.toString().padLeft(2, '0')}';
  }
}
```

---

## 🎯 4. Penjelasan Kunci

### `StreamBuilder` + `snapshots()`
```dart
Stream<QuerySnapshot> getMessagesStream(String chatId) {
  return _firestore
      .collection('chats')
      .doc(chatId)
      .collection('messages')
      .orderBy('timestamp', descending: true)
      .snapshots(); // <-- REAL-TIME LISTENER
}
```
- `snapshots()` mengembalikan `Stream` yang **auto-update** setiap kali ada data berubah di Firestore.
- `descending: true` + `ListView.builder(reverse: true)` biar pesan terbaru selalu di bawah (mirip WhatsApp).

### Bubble Chat Responsif
- `Align` + `alignment: isMe ? centerRight : centerLeft` untuk posisikan bubble kanan/kiri.
- `BorderRadius` asymetris (4px di sisi dalam, 16px di sisi luar) bikin tampilan "bubble" yang natural.
- `Constraints maxWidth: 75% layar` biar pesan panjang tidak melebar penuh.

### Timestamp & Read Receipt
- `FieldValue.serverTimestamp()` untuk konsistensi waktu server.
- Field `isRead` diupdate via batch write saat user buka chat (`markAsRead`).
- Icon `done_all` (biru) = sudah dibaca, `done` (abu) = terkirim.

---

## 🧪 5. Cara Test Cepat

1. **Buat 2 user** (register di app atau Firebase Console).
2. **Login user A**, buka chat ke user B (navigasi ke `ChatScreen` dengan `chatId` dari `getOrCreateChatRoom`).
3. **Login user B** di device/emulator kedua (atau Chrome + Incognito).
4. **Kirim pesan** dari salah satu sisi → harus **instan muncul** di sisi lawan tanpa reload.

---

## ⚡ 6. Tips Performa & Best Practice

| Tips | Alasan |
|------|--------|
| `limit(50)` di query awal | Hindari load ribuan pesan sekaligus; load more via pagination nanti |
| `reverse: true` + `descending` | Scroll natural ke bawah, performa ListView optimal |
| `batch.write` untuk `markAsRead` | Hemat quota write, atomic update |
| `image_picker` + `Firebase Storage` | Gambar tidak disimpan di Firestore (mahal & limit 1MB/doc) |
| Index composite `participants + lastMessageTime` | Wajib untuk query list chat efisien |

> **Index Firestore:** Buka Firebase Console → Firestore → Indexes → Create Index untuk `chats` collection dengan fields `participants (Array)` + `lastMessageTime (Descending)`.

---

## 📌 7. What's Next?

**Flutter #77: Chat App Part 3** — Kita akan bikin:
- **List Chat Screen** (daftar semua percakapan user)
- **Real-time badge unread count**
- **Pull-to-refresh & pagination**
- **Delete/Archive chat**

---

## 🏁 Penutup

Real-time messaging dengan Firestore + StreamBuilder itu **surprisingly simple** tapi powerful. Kombinasi `snapshots()` + `ListView.builder(reverse: true)` sudah handle 90% kebutuhan chat modern.

Coba sendiri! Share ke sosial media dan tag **@ahsai001** 🚀

---

*Artikel ini bagian dari seri 90 Hari Flutter. Baca artikel sebelumnya: [Flutter #75: Chat App Part 1 - Setup & Auth](/blog/2026/11/25/flutter-75-chat-app-part-1-setup/)*