---
layout: post
title: "Flutter #74: E-Commerce App Part 4 - Checkout, Payment & Order Management"
date: 2026-11-24 07:00:00 +0700
categories: [flutter]
tags: [flutter, dart, tutorial, indonesia, ecommerce, payment, checkout]
---

Halo teman-teman! Kembali lagi di seri **Flutter E-Commerce App**. Kita sudah sampai di **Part 4 (artikel #74)** — bagian terakhir dari modul E-Commerce. Sebelumnya kita sudah bikin:
- **Part 1** (#71): Setup project, struktur folder, routing, dan theme
- **Part 2** (#72): Product catalog, kategori, detail produk, dan state management pakai Provider
- **Part 3** (#73): Keranjang belanja (cart), quantity update, persist ke SharedPreferences

Hari ini kita bakal nge-handle **checkout flow, integrasi payment gateway (simulasi Midtrans), dan order management**. Kita juga bakal bikin halaman riwayat pesanan (order history) biar user bisa lihat status pesanan mereka.

> 💡 **Catatan**: Karena ini tutorial, kita gunakan **simulasi Midtrans Snap** (bukan sandbox asli) agar bisa langsung jalan tanpa perlu daftar akun Midtrans. Konsepnya sama — nanti tinggal ganti ke kredensial sandbox/produksi.

---

## 1. Setup Dependency & Model Order

Tambahkan dependency di `pubspec.yaml`:

```yaml
dependencies:
  flutter:
    sdk: flutter
  provider: ^6.1.1
  shared_preferences: ^2.2.2
  http: ^1.2.0
  uuid: ^4.3.3
  intl: ^0.19.0
```

Jalankan `flutter pub get`.

### Model Order (`lib/models/order.dart`)

```dart
import 'package:uuid/uuid.dart';
import 'cart_item.dart';

enum OrderStatus {
  pending('Menunggu Pembayaran'),
  paid('Dibayar'),
  processing('Diproses'),
  shipped('Dikirim'),
  delivered('Terkirim'),
  cancelled('Dibatalkan');

  const OrderStatus(this.label);
  final String label;
}

class Order {
  final String id;
  final List<CartItem> items;
  final double subtotal;
  final double shippingCost;
  final double tax;
  final double total;
  final String shippingAddress;
  final String paymentMethod;
  final OrderStatus status;
  final DateTime createdAt;
  final String? paymentToken; // untuk Midtrans snap token
  final String? transactionId;

  Order({
    String? id,
    required this.items,
    required this.subtotal,
    required this.shippingCost,
    required this.tax,
    required this.total,
    required this.shippingAddress,
    required this.paymentMethod,
    this.status = OrderStatus.pending,
    DateTime? createdAt,
    this.paymentToken,
    this.transactionId,
  })  : id = id ?? const Uuid().v4(),
        createdAt = createdAt ?? DateTime.now();

  // Hitung total otomatis
  factory Order.fromCart({
    required List<CartItem> cartItems,
    required String shippingAddress,
    required String paymentMethod,
    double shippingCost = 15000,
    double taxPercent = 0.11,
  }) {
    final subtotal = cartItems.fold<double>(
      0, (sum, item) => sum + (item.product.price * item.quantity));
    final tax = subtotal * taxPercent;
    final total = subtotal + shippingCost + tax;

    return Order(
      items: cartItems,
      subtotal: subtotal,
      shippingCost: shippingCost,
      tax: tax,
      total: total,
      shippingAddress: shippingAddress,
      paymentMethod: paymentMethod,
    );
  }

  Map<String, dynamic> toJson() => {
    'id': id,
    'items': items.map((e) => e.toJson()).toList(),
    'subtotal': subtotal,
    'shippingCost': shippingCost,
    'tax': tax,
    'total': total,
    'shippingAddress': shippingAddress,
    'paymentMethod': paymentMethod,
    'status': status.name,
    'createdAt': createdAt.toIso8601String(),
    'paymentToken': paymentToken,
    'transactionId': transactionId,
  };

  factory Order.fromJson(Map<String, dynamic> json) => Order(
    id: json['id'],
    items: (json['items'] as List).map((e) => CartItem.fromJson(e)).toList(),
    subtotal: (json['subtotal'] as num).toDouble(),
    shippingCost: (json['shippingCost'] as num).toDouble(),
    tax: (json['tax'] as num).toDouble(),
    total: (json['total'] as num).toDouble(),
    shippingAddress: json['shippingAddress'],
    paymentMethod: json['paymentMethod'],
    status: OrderStatus.values.firstWhere(
      (e) => e.name == json['status'], orElse: () => OrderStatus.pending),
    createdAt: DateTime.parse(json['createdAt']),
    paymentToken: json['paymentToken'],
    transactionId: json['transactionId'],
  );

  Order copyWith({
    OrderStatus? status,
    String? paymentToken,
    String? transactionId,
  }) => Order(
    id: id,
    items: items,
    subtotal: subtotal,
    shippingCost: shippingCost,
    tax: tax,
    total: total,
    shippingAddress: shippingAddress,
    paymentMethod: paymentMethod,
    status: status ?? this.status,
    createdAt: createdAt,
    paymentToken: paymentToken ?? this.paymentToken,
    transactionId: transactionId ?? this.transactionId,
  );
}
```

---

## 2. Order Provider — State Management Pesanan

`lib/providers/order_provider.dart`

```dart
import 'package:flutter/foundation.dart';
import 'package:shared_preferences/shared_preferences.dart';
import 'dart:convert';
import '../models/order.dart';

class OrderProvider with ChangeNotifier {
  static const _storageKey = 'user_orders';
  final List<Order> _orders = [];

  List<Order> get orders => List.unmodifiable(_orders);
  List<Order> get pendingOrders => _orders
      .where((o) => o.status == OrderStatus.pending)
      .toList();
  List<Order> get completedOrders => _orders
      .where((o) => o.status != OrderStatus.pending && o.status != OrderStatus.cancelled)
      .toList();

  Future<void> loadOrders() async {
    final prefs = await SharedPreferences.getInstance();
    final jsonString = prefs.getString(_storageKey);
    if (jsonString != null) {
      final List<dynamic> decoded = json.decode(jsonString);
      _orders.clear();
      _orders.addAll(decoded.map((e) => Order.fromJson(e)));
      notifyListeners();
    }
  }

  Future<void> _persist() async {
    final prefs = await SharedPreferences.getInstance();
    final jsonString = json.encode(_orders.map((e) => e.toJson()).toList());
    await prefs.setString(_storageKey, jsonString);
  }

  Future<void> addOrder(Order order) async {
    _orders.insert(0, order); // terbaru di atas
    await _persist();
    notifyListeners();
  }

  Future<void> updateOrderStatus(String orderId, OrderStatus status,
      {String? paymentToken, String? transactionId}) async {
    final index = _orders.indexWhere((o) => o.id == orderId);
    if (index != -1) {
      _orders[index] = _orders[index].copyWith(
        status: status,
        paymentToken: paymentToken,
        transactionId: transactionId,
      );
      await _persist();
      notifyListeners();
    }
  }

  Future<void> cancelOrder(String orderId) async {
    await updateOrderStatus(orderId, OrderStatus.cancelled);
  }

  Order? getOrderById(String id) {
    try {
      return _orders.firstWhere((o) => o.id == id);
    } catch (_) {
      return null;
    }
  }
}
```

Daftarkan di `main.dart`:

```dart
MultiProvider(
  providers: [
    ChangeNotifierProvider(create: (_) => CartProvider()),
    ChangeNotifierProvider(create: (_) => ProductProvider()),
    ChangeNotifierProvider(create: (_) => OrderProvider()..loadOrders()),
  ],
  child: const MyApp(),
)
```

---

## 3. Simulasi Midtrans Snap Payment

Buat service payment `lib/services/payment_service.dart`:

```dart
import 'dart:convert';
import 'package:http/http.dart' as http;
import '../models/order.dart';

class PaymentService {
  // Ganti dengan Server Key Midtrans Sandbox kamu
  static const String _serverKey = 'SB-Mid-server-YOUR_SERVER_KEY';
  static const String _snapUrl = 'https://app.sandbox.midtrans.com/snap/v1/transactions';

  /// Generate Snap Token dari backend (simulasi)
  /// Di produksi, panggil API backend kamu yang generate token via Midtrans Server SDK
  static Future<String?> generateSnapToken(Order order) async {
    // SIMULASI: Return token dummy untuk demo
    // Di nyata: POST ke backend -> backend call Midtrans API -> return snapToken
    await Future.delayed(const Duration(seconds: 1)); // simulasi network
    
    // Token format Midtrans: "midtrans-xxxxxx-xxxx"
    return 'midtrans-snap-token-${order.id.substring(0, 8)}-${DateTime.now().millisecondsSinceEpoch}';
  }

  /// Buka Snap Popup (Web) atau Redirect (Mobile)
  /// Di Flutter Web: gunakan midtrans-snap.js
  /// Di Mobile: gunakan WebView atau deeplink ke aplikasi bank/ewallet
  static String getSnapRedirectUrl(String snapToken) {
    return 'https://app.sandbox.midtrans.com/snap/v2/vtweb/$snapToken';
  }

  /// Verifikasi status transaksi (webhook/notification handler)
  /// Dipanggil dari backend saat menerima notifikasi Midtrans
  static Future<OrderStatus> checkTransactionStatus(String orderId) async {
    // Simulasi: setelah 3 detik status jadi 'paid'
    await Future.delayed(const Duration(seconds: 3));
    return OrderStatus.paid;
  }
}
```

> **Catatan Penting**: Di produksi, **jangan pernah** simpan Server Key di client (Flutter app). Generate Snap Token di **backend server** kamu, lalu kirim token ke app. App hanya menerima token dan membuka Snap UI.

---

## 4. Checkout Screen — Form Alamat & Pilih Payment

`lib/screens/checkout_screen.dart`

```dart
import 'package:flutter/material.dart';
import 'package:provider/provider.dart';
import 'package:intl/intl.dart';
import '../models/cart_item.dart';
import '../models/order.dart';
import '../providers/cart_provider.dart';
import '../providers/order_provider.dart';
import '../services/payment_service.dart';
import 'payment_webview_screen.dart';
import 'order_success_screen.dart';

class CheckoutScreen extends StatefulWidget {
  const CheckoutScreen({super.key});

  @override
  State<CheckoutScreen> createState() => _CheckoutScreenState();
}

class _CheckoutScreenState extends State<CheckoutScreen> {
  final _formKey = GlobalKey<FormState>();
  final _addressController = TextEditingController();
  String _selectedPayment = 'qris';
  bool _isProcessing = false;

  final _paymentMethods = {
    'qris': 'QRIS (Scan & Bayar)',
    'gopay': 'GoPay',
    'shopeepay': 'ShopeePay',
    'bank_transfer': 'Virtual Account (BCA/BNI/Mandiri)',
    'credit_card': 'Kartu Kredit/Debit',
  };

  @override
  void dispose() {
    _addressController.dispose();
    super.dispose();
  }

  @override
  Widget build(BuildContext context) {
    final cart = context.watch<CartProvider>();
    final items = cart.items;
    final subtotal = cart.subtotal;
    const shippingCost = 15000.0;
    final tax = subtotal * 0.11;
    final total = subtotal + shippingCost + tax;
    final fmt = NumberFormat.currency(locale: 'id_ID', symbol: 'Rp ', decimalDigits: 0);

    return Scaffold(
      appBar: AppBar(title: const Text('Checkout')),
      bottomNavigationBar: _buildBottomBar(fmt, total),
      child: SingleChildScrollView(
        padding: const EdgeInsets.all(16),
        child: Form(
          key: _formKey,
          child: Column(
            crossAxisAlignment: CrossAxisAlignment.start,
            children: [
              // Ringkasan Pesanan
              Text('Ringkasan Pesanan (${items.length} item)',
                  style: Theme.of(context).textTheme.titleLarge),
              const SizedBox(height: 12),
              ...items.map((item) => _buildOrderItem(item, fmt)),
              const Divider(height: 24),
              _buildPriceRow('Subtotal', fmt.format(subtotal)),
              _buildPriceRow('Ongkir', fmt.format(shippingCost)),
              _buildPriceRow('Pajak (11%)', fmt.format(tax)),
              const Divider(),
              _buildPriceRow('TOTAL', fmt.format(total), isTotal: true),
              const SizedBox(height: 24),

              // Alamat Pengiriman
              Text('Alamat Pengiriman',
                  style: Theme.of(context).textTheme.titleLarge),
              const SizedBox(height: 12),
              TextFormField(
                controller: _addressController,
                maxLines: 3,
                decoration: const InputDecoration(
                  hintText: 'Masukkan alamat lengkap (nama penerima, telepon, alamat detail, kode pos)',
                  border: OutlineInputBorder(),
                  alignLabelWithHint: true,
                ),
                validator: (v) => v == null || v.trim().isEmpty
                    ? 'Alamat wajib diisi'
                    : null,
              ),
              const SizedBox(height: 24),

              // Metode Pembayaran
              Text('Metode Pembayaran',
                  style: Theme.of(context).textTheme.titleLarge),
              const SizedBox(height: 12),
              ..._paymentMethods.entries.map((e) => RadioListTile<String>(
                title: Text(e.value),
                value: e.key,
                groupValue: _selectedPayment,
                onChanged: (v) => setState(() => _selectedPayment = v!),
                contentPadding: EdgeInsets.zero,
              )),
            ],
          ),
        ),
      ),
    );
  }

  Widget _buildOrderItem(CartItem item, NumberFormat fmt) => Padding(
    padding: const EdgeInsets.only(bottom: 8),
    child: Row(
      children: [
        ClipRRect(
          borderRadius: BorderRadius.circular(8),
          child: Image.network(item.product.imageUrl, width: 60, height: 60, fit: BoxFit.cover),
        ),
        const SizedBox(width: 12),
        Expanded(
          child: Column(
            crossAxisAlignment: CrossAxisAlignment.start,
            children: [
              Text(item.product.name, style: const TextStyle(fontWeight: FontWeight.w500)),
              Text('${fmt.format(item.product.price)} x ${item.quantity}',
                  style: Theme.of(context).textTheme.bodySmall),
            ],
          ),
        ),
        Text(fmt.format(item.product.price * item.quantity),
            style: const TextStyle(fontWeight: FontWeight.bold)),
      ],
    ),
  );

  Widget _buildPriceRow(String label, String value, {bool isTotal = false}) => Padding(
    padding: const EdgeInsets.symmetric(vertical: 4),
    child: Row(
      mainAxisAlignment: MainAxisAlignment.spaceBetween,
      children: [
        Text(label, style: TextStyle(fontSize: isTotal ? 16 : 14, fontWeight: isTotal ? FontWeight.bold : FontWeight.normal)),
        Text(value, style: TextStyle(fontSize: isTotal ? 16 : 14, fontWeight: FontWeight.bold)),
      ],
    ),
  );

  Widget _buildBottomBar(NumberFormat fmt, double total) => SafeArea(
    child: Padding(
      padding: const EdgeInsets.all(16),
      child: SizedBox(
        width: double.infinity,
        height: 56,
        child: FilledButton(
          onPressed: _isProcessing ? null : _processCheckout,
          style: FilledButton.styleFrom(
            backgroundColor: Theme.of(context).colorScheme.primary,
          ),
          child: _isProcessing
              ? const SizedBox(width: 24, height: 24, child: CircularProgressIndicator(strokeWidth: 2, color: Colors.white))
              : Text('Bayar ${fmt.format(total)}', style: const TextStyle(fontSize: 16, fontWeight: FontWeight.bold)),
        ),
      ),
    ),
  );

  Future<void> _processCheckout() async {
    if (!_formKey.currentState!.validate()) return;
    if (context.read<CartProvider>().items.isEmpty) return;

    setState(() => _isProcessing = true);

    try {
      final cart = context.read<CartProvider>();
      final order = Order.fromCart(
        cartItems: cart.items,
        shippingAddress: _addressController.text.trim(),
        paymentMethod: _selectedPayment,
      );

      // 1. Simpan order ke local (status pending)
      await context.read<OrderProvider>().addOrder(order);

      // 2. Generate Snap Token (simulasi)
      final snapToken = await PaymentService.generateSnapToken(order);
      
      // 3. Update order dengan token
      await context.read<OrderProvider>().updateOrderStatus(
        order.id, OrderStatus.pending, paymentToken: snapToken);

      // 4. Clear cart
      cart.clearCart();

      // 5. Buka payment (WebView / redirect)
      if (mounted) {
        final result = await Navigator.push<bool>(
          context,
          MaterialPageRoute(
            builder: (_) => PaymentWebViewScreen(
              snapToken: snapToken!,
              orderId: order.id,
              redirectUrl: PaymentService.getSnapRedirectUrl(snapToken),
            ),
          ),
        );

        // 6. Handle callback dari payment
        if (result == true && mounted) {
          await context.read<OrderProvider>().updateOrderStatus(
            order.id, OrderStatus.paid, transactionId: 'TRX-${order.id.substring(0, 8).toUpperCase()}');
          
          Navigator.pushReplacement(
            context,
            MaterialPageRoute(builder: (_) => OrderSuccessScreen(orderId: order.id)),
          );
        }
      }
    } catch (e) {
      if (mounted) {
        ScaffoldMessenger.of(context).showSnackBar(
          SnackBar(content: Text('Error: $e'), backgroundColor: Colors.red),
        );
      }
    } finally {
      if (mounted) setState(() => _isProcessing = false);
    }
  }
}
```

---

## 5. Payment WebView Screen

`lib/screens/payment_webview_screen.dart`

```dart
import 'package:flutter/material.dart';
import 'package:webview_flutter/webview_flutter.dart';

class PaymentWebViewScreen extends StatefulWidget {
  final String snapToken;
  final String orderId;
  final String redirectUrl;

  const PaymentWebViewScreen({
    super.key,
    required this.snapToken,
    required this.orderId,
    required this.redirectUrl,
  });

  @override
  State<PaymentWebViewScreen> createState() => _PaymentWebViewScreenState();
}

class _PaymentWebViewScreenState extends State<PaymentWebViewScreen> {
  late final WebViewController _controller;
  bool _isLoading = true;
  bool _paymentCompleted = false;

  @override
  void initState() {
    super.initState();
    _controller = WebViewController()
      ..setJavaScriptMode(JavaScriptMode.unrestricted)
      ..setNavigationDelegate(NavigationDelegate(
        onPageStarted: (_) => setState(() => _isLoading = true),
        onPageFinished: (_) => setState(() => _isLoading = false),
        onNavigationRequest: (request) {
          final url = request.url;
          // Deteksi redirect ke success/finish page
          if (url.contains('finish') || url.contains('success') || url.contains('status=success')) {
            _paymentCompleted = true;
            Navigator.pop(context, true);
            return NavigationDecision.prevent;
          }
          // Deteksi cancel/failed
          if (url.contains('cancel') || url.contains('failed') || url.contains('status=failure')) {
            Navigator.pop(context, false);
            return NavigationDecision.prevent;
          }
          return NavigationDecision.navigate;
        },
      ))
      ..loadRequest(Uri.parse(widget.redirectUrl));
  }

  @override
  Widget build(BuildContext context) {
    return WillPopScope(
      onWillPop: () async {
        if (_paymentCompleted) return true;
        final confirm = await showDialog<bool>(
          context: context,
          builder: (_) => AlertDialog(
            title: const Text('Batalkan Pembayaran?'),
            content: const Text('Pembayaran belum selesai. Yakin ingin keluar?'),
            actions: [
              TextButton(onPressed: () => Navigator.pop(context, false), child: const Text('Tetap Bayar')),
              FilledButton(onPressed: () => Navigator.pop(context, true), child: const Text('Keluar')),
            ],
          ),
        );
        return confirm ?? false;
      },
      child: Scaffold(
        appBar: AppBar(
          title: const Text('Pembayaran'),
          actions: [
            if (_isLoading)
              const Padding(
                padding: EdgeInsets.only(right: 16),
                child: SizedBox(width: 20, height: 20, child: CircularProgressIndicator(strokeWidth: 2)),
              ),
          ],
        ),
        body: WebViewWidget(controller: _controller),
      ),
    );
  }
}
```

Tambahkan dependency `webview_flutter: ^4.4.2` di `pubspec.yaml`.

---

## 6. Order Success & Order History Screen

### Success Screen (`lib/screens/order_success_screen.dart`)

```dart
import 'package:flutter/material.dart';
import 'package:provider/provider.dart';
import '../models/order.dart';
import '../providers/order_provider.dart';
import 'order_detail_screen.dart';

class OrderSuccessScreen extends StatelessWidget {
  final String orderId;
  const OrderSuccessScreen({super.key, required this.orderId});

  @override
  Widget build(BuildContext context) {
    final order = context.watch<OrderProvider>().getOrderById(orderId);
    
    return Scaffold(
      body: Center(
        child: Padding(
          padding: const EdgeInsets.all(24),
          child: Column(
            mainAxisAlignment: MainAxisAlignment.center,
            children: [
              const Icon(Icons.check_circle_rounded, size: 100, color: Colors.green),
              const SizedBox(height: 24),
              Text('Pesanan Berhasil!', style: Theme.of(context).textTheme.headlineMedium?.copyWith(fontWeight: FontWeight.bold)),
              const SizedBox(height: 8),
              Text('Terima kasih telah berbelanja', style: Theme.of(context).textTheme.bodyLarge?.copyWith(color: Colors.grey[600])),
              const SizedBox(height: 8),
              if (order != null) ...[
                Text('No. Pesanan: ${order.id.substring(0, 8).toUpperCase()}', style: const TextStyle(fontFamily: 'monospace')),
                Text('Total: ${NumberFormat.currency(locale: 'id_ID', symbol: 'Rp ').format(order.total)}'),
              ],
              const SizedBox(height: 32),
              FilledButton.icon(
                icon: const Icon(Icons.receipt_long),
                label: const Text('Lihat Detail Pesanan'),
                onPressed: () => Navigator.pushReplacement(
                  context,
                  MaterialPageRoute(builder: (_) => OrderDetailScreen(orderId: orderId)),
                ),
              ),
              const SizedBox(height: 12),
              TextButton(
                onPressed: () => Navigator.popUntil(context, (route) => route.isFirst),
                child: const Text('Kembali ke Beranda'),
              ),
            ],
          ),
        ),
      ),
    );
  }
}
```

### Order History Screen (`lib/screens/order_history_screen.dart`)

```dart
import 'package:flutter/material.dart';
import 'package:provider/provider.dart';
import 'package:intl/intl.dart';
import '../models/order.dart';
import '../providers/order_provider.dart';
import 'order_detail_screen.dart';

class OrderHistoryScreen extends StatefulWidget {
  const OrderHistoryScreen({super.key});

  @override
  State<OrderHistoryScreen> createState() => _OrderHistoryScreenState();
}

class _OrderHistoryScreenState extends State<OrderHistoryScreen>
    with SingleTickerProviderStateMixin {
  late TabController _tabController;

  @override
  void initState() {
    super.initState();
    _tabController = TabController(length: 3, vsync: this);
  }

  @override
  void dispose() {
    _tabController.dispose();
    super.dispose();
  }

  @override
  Widget build(BuildContext context) {
    return DefaultTabController(
      length: 3,
      child: Scaffold(
        appBar: AppBar(
          title: const Text('Riwayat Pesanan'),
          bottom: TabBar(
            controller: _tabController,
            tabs: const [
              Tab(text: 'Semua'),
              Tab(text: 'Aktif'),
              Tab(text: 'Selesai'),
            ],
          ),
        ),
        body: Consumer<OrderProvider>(
          builder: (context, provider, _) {
            final allOrders = provider.orders;
            final activeOrders = provider.pendingOrders
              ..addAll(provider.orders.where((o) => 
                o.status == OrderStatus.processing || o.status == OrderStatus.shipped));
            final completedOrders = provider.completedOrders;

            final lists = [allOrders, activeOrders, completedOrders];

            return TabBarView(
              controller: _tabController,
              children: lists.map((orders) => _buildOrderList(orders)).toList(),
            );
          },
        ),
      ),
    );
  }

  Widget _buildOrderList(List<Order> orders) {
    if (orders.isEmpty) {
      return const Center(child: Text('Belum ada pesanan'));
    }
    return ListView.builder(
      padding: const EdgeInsets.all(16),
      itemCount: orders.length,
      itemBuilder: (context, index) {
        final order = orders[index];
        return _OrderCard(order: order);
      },
    );
  }
}

class _OrderCard extends StatelessWidget {
  final Order order;
  const _OrderCard({required this.order});

  @override
  Widget build(BuildContext context) {
    final fmt = NumberFormat.currency(locale: 'id_ID', symbol: 'Rp ', decimalDigits: 0);
    final dateFmt = DateFormat('dd MMM yyyy, HH:mm', 'id_ID');

    Color statusColor;
    switch (order.status) {
      case OrderStatus.pending: statusColor = Colors.orange; break;
      case OrderStatus.paid: statusColor = Colors.blue; break;
      case OrderStatus.processing: statusColor = Colors.purple; break;
      case OrderStatus.shipped: statusColor = Colors.teal; break;
      case OrderStatus.delivered: statusColor = Colors.green; break;
      case OrderStatus.cancelled: statusColor = Colors.red; break;
    }

    return Card(
      margin: const EdgeInsets.only(bottom: 12),
      child: InkWell(
        onTap: () => Navigator.push(
          context,
          MaterialPageRoute(builder: (_) => OrderDetailScreen(orderId: order.id)),
        ),
        borderRadius: BorderRadius.circular(12),
        child: Padding(
          padding: const EdgeInsets.all(16),
          child: Column(
            crossAxisAlignment: CrossAxisAlignment.start,
            children: [
              Row(
                mainAxisAlignment: MainAxisAlignment.spaceBetween,
                children: [
                  Text('No. ${order.id.substring(0, 8).toUpperCase()}',
                      style: const TextStyle(fontWeight: FontWeight.bold, fontFamily: 'monospace')),
                  Container(
                    padding: const EdgeInsets.symmetric(horizontal: 10, vertical: 4),
                    decoration: BoxDecoration(
                      color: statusColor.withOpacity(0.1),
                      borderRadius: BorderRadius.circular(20),
                    ),
                    child: Text(order.status.label,
                        style: TextStyle(color: statusColor, fontWeight: FontWeight.w600, fontSize: 12)),
                  ),
                ],
              ),
              const SizedBox(height: 8),
              Text(dateFmt.format(order.createdAt), style: TextStyle(color: Colors.grey[600], fontSize: 12)),
              const SizedBox(height: 8),
              Row(
                mainAxisAlignment: MainAxisAlignment.spaceBetween,
                children: [
                  Text('${order.items.length} item${order.items.length > 1 ? 's' : ''}',
                      style: TextStyle(color: Colors.grey[700])),
                  Text(fmt.format(order.total),
                      style: const TextStyle(fontWeight: FontWeight.bold, fontSize: 16)),
                ],
              ),
            ],
          ),
        ),
      ),
    );
  }
}
```

### Order Detail Screen (`lib/screens/order_detail_screen.dart`)

```dart
import 'package:flutter/material.dart';
import 'package:provider/provider.dart';
import 'package:intl/intl.dart';
import '../models/order.dart';
import '../providers/order_provider.dart';

class OrderDetailScreen extends StatelessWidget {
  final String orderId;
  const OrderDetailScreen({super.key, required this.orderId});

  @override
  Widget build(BuildContext context) {
    final order = context.watch<OrderProvider>().getOrderById(orderId);
    
    if (order == null) {
      return Scaffold(
        appBar: AppBar(title: const Text('Detail Pesanan')),
        body: const Center(child: Text('Pesanan tidak ditemukan')),
      );
    }

    final fmt = NumberFormat.currency(locale: 'id_ID', symbol: 'Rp ', decimalDigits: 0);
    final dateFmt = DateFormat('dd MMMM yyyy, HH:mm', 'id_ID');

    return Scaffold(
      appBar: AppBar(title: Text('Pesanan #${order.id.substring(0, 8).toUpperCase()}')),
      child: SingleChildScrollView(
        padding: const EdgeInsets.all(16),
        child: Column(
          crossAxisAlignment: CrossAxisAlignment.start,
          children: [
            // Status Timeline
            _buildStatusTimeline(order),
            const SizedBox(height: 24),

            // Info Pesanan
            _buildSectionTitle('Informasi Pesanan'),
            _buildInfoRow('Tanggal', dateFmt.format(order.createdAt)),
            _buildInfoRow('Metode Bayar', _paymentMethodLabel(order.paymentMethod)),
            if (order.transactionId != null) _buildInfoRow('Transaction ID', order.transactionId!),
            const SizedBox(height: 16),

            // Alamat
            _buildSectionTitle('Alamat Pengiriman'),
            Text(order.shippingAddress, style: Theme.of(context).textTheme.bodyMedium),
            const SizedBox(height: 16),

            // Items
            _buildSectionTitle('Item Pesanan'),
            ...order.items.map((item) => _buildOrderItem(item, fmt)),
            const Divider(height: 24),

            // Ringkasan Biaya
            _buildSectionTitle('Ringkasan Biaya'),
            _buildPriceRow('Subtotal (${order.items.length} item)', fmt.format(order.subtotal)),
            _buildPriceRow('Ongkir', fmt.format(order.shippingCost)),
            _buildPriceRow('Pajak (11%)', fmt.format(order.tax)),
            const Divider(),
            _buildPriceRow('Total Bayar', fmt.format(order.total), isTotal: true),
            
            // Action Buttons
            if (order.status == OrderStatus.pending) ...[
              const SizedBox(height: 24),
              Row(
                children: [
                  Expanded(
                    child: OutlinedButton(
                      onPressed: () => _showCancelDialog(context, order),
                      child: const Text('Batalkan Pesanan'),
                    ),
                  ),
                  const SizedBox(width: 12),
                  Expanded(
                    child: FilledButton(
                      onPressed: () {
                        // TODO: Trigger pembayaran ulang
                      },
                      child: const Text('Bayar Sekarang'),
                    ),
                  ),
                ],
              ),
            ],
          ],
        ),
      ),
    );
  }

  Widget _buildStatusTimeline(Order order) {
    final statuses = [
      OrderStatus.pending,
      OrderStatus.paid,
      OrderStatus.processing,
      OrderStatus.shipped,
      OrderStatus.delivered,
    ];
    final currentIndex = statuses.indexOf(order.status);

    return Column(
      children: statuses.asMap().entries.map((entry) {
        final idx = entry.key;
        final status = entry.value;
        final isActive = idx <= currentIndex;
        final isLast = idx == statuses.length - 1;

        return Row(
          crossAxisAlignment: CrossAxisAlignment.start,
          children: [
            Column(
              children: [
                Container(
                  width: 24,
                  height: 24,
                  decoration: BoxDecoration(
                    shape: BoxShape.circle,
                    color: isActive ? Theme.of(context).colorScheme.primary : Colors.grey[300],
                    border: Border.all(color: isActive ? Theme.of(context).colorScheme.primary : Colors.grey[300]!, width: 2),
                  ),
                  child: isActive
                      ? const Icon(Icons.check, size: 16, color: Colors.white)
                      : null,
                ),
                if (!isLast)
                  Container(width: 2, height: 40, color: idx < currentIndex ? Theme.of(context).colorScheme.primary : Colors.grey[300]),
              ],
            ),
            const SizedBox(width: 16),
            Expanded(
              child: Padding(
                padding: const EdgeInsets.only(bottom: 24),
                child: Column(
                  crossAxisAlignment: CrossAxisAlignment.start,
                  children: [
                    Text(status.label, style: TextStyle(
                      fontWeight: isActive ? FontWeight.bold : FontWeight.normal,
                      color: isActive ? null : Colors.grey,
                    )),
                    if (isActive && idx > 0)
                      Text('Selesai pada ${_getStatusDate(order, status)}',
                          style: Theme.of(context).textTheme.bodySmall?.copyWith(color: Colors.grey)),
                  ],
                ),
              ),
            ),
          ],
        );
      }).toList(),
    );
  }

  String _getStatusDate(Order order, OrderStatus status) {
    // Di nyata, simpan timestamp tiap status change
    return 'Barabai';
  }

  String _paymentMethodLabel(String method) {
    const labels = {
      'qris': 'QRIS',
      'gopay': 'GoPay',
      'shopeepay': 'ShopeePay',
      'bank_transfer': 'Virtual Account',
      'credit_card': 'Kartu Kredit/Debit',
    };
    return labels[method] ?? method;
  }

  Widget _buildSectionTitle(String title) => Padding(
    padding: const EdgeInsets.only(bottom: 8),
    child: Text(title, style: Theme.of(context).textTheme.titleMedium?.copyWith(fontWeight: FontWeight.bold)),
  );

  Widget _buildInfoRow(String label, String value) => Padding(
    padding: const EdgeInsets.only(bottom: 8),
    child: Row(
      crossAxisAlignment: CrossAxisAlignment.start,
      children: [
        SizedBox(width: 120, child: Text(label, style: TextStyle(color: Colors.grey[600]))),
        Expanded(child: Text(value, style: const TextStyle(fontWeight: FontWeight.w500))),
      ],
    ),
  );

  Widget _buildOrderItem(CartItem item, NumberFormat fmt) => Padding(
    padding: const EdgeInsets.symmetric(vertical: 8),
    child: Row(
      children: [
        ClipRRect(
          borderRadius: BorderRadius.circular(8),
          child: Image.network(item.product.imageUrl, width: 56, height: 56, fit: BoxFit.cover),
        ),
        const SizedBox(width: 12),
        Expanded(
          child: Column(
            crossAxisAlignment: CrossAxisAlignment.start,
            children: [
              Text(item.product.name, style: const TextStyle(fontWeight: FontWeight.w500)),
              Text('${fmt.format(item.product.price)} x ${item.quantity}',
                  style: Theme.of(context).textTheme.bodySmall),
            ],
          ),
        ),
        Text(fmt.format(item.product.price * item.quantity),
            style: const TextStyle(fontWeight: FontWeight.bold)),
      ],
    ),
  );

  Widget _buildPriceRow(String label, String value, {bool isTotal = false}) => Padding(
    padding: const EdgeInsets.symmetric(vertical: 4),
    child: Row(
      mainAxisAlignment: MainAxisAlignment.spaceBetween,
      children: [
        Text(label, style: TextStyle(fontWeight: isTotal ? FontWeight.bold : FontWeight.normal)),
        Text(value, style: TextStyle(fontWeight: isTotal ? FontWeight.bold : FontWeight.normal)),
      ],
    ),
  );

  void _showCancelDialog(BuildContext context, Order order) {
    showDialog(
      context: context,
      builder: (_) => AlertDialog(
        title: const Text('Batalkan Pesanan?'),
        content: const Text('Pesanan yang dibatalkan tidak bisa dikembalikan. Lanjutkan?'),
        actions: [
          TextButton(onPressed: () => Navigator.pop(context), child: const Text('Tidak')),
          FilledButton(
            onPressed: () {
              context.read<OrderProvider>().cancelOrder(order.id);
              Navigator.pop(context);
              Navigator.pop(context); // back to history
            },
            style: FilledButton.styleFrom(backgroundColor: Colors.red),
            child: const Text('Ya, Batalkan'),
          ),
        ],
      ),
    );
  }
}
```

---

## 7. Integrasi ke Navigation & Home

Tambahkan tab "Pesanan" di `BottomNavigationBar` (biar ada di `main.dart` atau `home_screen.dart`):

```dart
BottomNavigationBar(
  currentIndex: _selectedIndex,
  onTap: (i) => setState(() => _selectedIndex = i),
  items: const [
    BottomNavigationBarItem(icon: Icon(Icons.home), label: 'Beranda'),
    BottomNavigationBarItem(icon: Icon(Icons.category), label: 'Kategori'),
    BottomNavigationBarItem(icon: Icon(Icons.shopping_cart), label: 'Keranjang'),
    BottomNavigationBarItem(icon: Icon(Icons.receipt_long), label: 'Pesanan'),
    BottomNavigationBarItem(icon: Icon(Icons.person), label: 'Profil'),
  ],
)
```

Dan body screen ke-3 (index 3) arahkan ke `OrderHistoryScreen()`.

---

## 8. Flow Lengkap: Dari Cart → Checkout → Payment → Order History

```mermaid
graph TD
  A[Cart Screen] -->|Tekan Checkout| B[Checkout Screen]
  B -->|Isi Alamat & Pilih Payment| C[OrderProvider.addOrder status=pending]
  C -->|Generate Snap Token| D[PaymentService.generateSnapToken]
  D -->|Buka WebView| E[PaymentWebViewScreen]
  E -->|User bayar di Midtrans| F[Redirect ke finish URL]
  F -->|Deteksi success| G[OrderProvider.updateOrderStatus paid]
  G -->|Navigasi| H[OrderSuccessScreen]
  H -->|Lihat Detail| I[OrderDetailScreen]
  I -->|Kembali| J[OrderHistoryScreen]
```

---

## 9. Tips Production-Ready

| Aspek | Rekomendasi |
|-------|-------------|
| **Security** | JANGAN simpan Server Key di app. Generate token di backend (Node.js/Go/Python/Laravel) via Midtrans Server SDK. |
| **Webhook** | Buat endpoint `/midtrans/notification` di backend untuk terima callback status transaksi (settlement, cancel, expire). Update DB dari sana. |
| **Idempotency** | Simpan `order_id` unik di Midtrans (`transaction_details.order_id`) supaya tidak double-charge. |
| **Testing** | Gunakan Midtrans Sandbox + kartu uji coba (4811 1111 1111 1114 untuk sukses). |
| **Offline** | Queue order lokal kalau offline, sync ke server pas online. |
| **Analytics** | Track event `checkout_started`, `payment_success`, `payment_failed` ke Firebase Analytics/Mixpanel. |

---

## Penutup

Selamat! 🎉 Modul **E-Commerce App (4 bagian)** sudah selesai:
1. **#71** — Setup & Struktur Project
2. **#72** — Product Catalog & State Management
3. **#73** — Keranjang Belanja & Persistensi
4. **#74** — **Checkout, Payment (Midtrans), & Order Management**

Kamu sudah punya fondasi solid untuk bangun aplikasi e-commerce lengkap: katalog, keranjang, checkout, payment gateway, hingga riwayat pesanan. 

**Berikutnya (Artikel #75)**: Kita masuk **FASE 6 Project — Chat App Part 1**. Kita bakal bikin real-time chat pakai **Firebase Firestore + WebSocket** — stay tuned!

> **Coba sendiri!** Share ke sosial media dan tag **@ahsai001** biar aku bisa lihat hasilnya. Happy coding! 🚀