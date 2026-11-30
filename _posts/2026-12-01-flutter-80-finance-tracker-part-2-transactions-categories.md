---
layout: post
title: "Flutter #80: Finance Tracker Part 2 - Transaksi & Kategori"
date: 2026-12-01 07:00:00 +0700
categories: [flutter]
tags: [flutter, dart, tutorial, indonesia]
---

Selamat datang di bagian kedua seri **Finance Tracker**! Di artikel sebelumnya kita sudah setup project, database Drift, dan struktur MVVM. Kali ini kita bakal implementasikan fitur inti: **manajemen transaksi (pemasukan/pengeluaran) dan kategori**.

Kita bakal cover:
1. Model & Repository untuk Transaksi dan Kategori
2. ViewModel dengan logic bisnis
3. UI untuk menambah/edit/hapus transaksi
4. UI untuk kelola kategori dengan icon & warna

---

## 1. Model Transaksi & Kategori

Buka `lib/features/finance/data/models/transaction_model.dart` (buat file baru):

```dart
import 'package:drift/drift.dart';
import 'package:finance_tracker/core/database/app_database.dart';

class TransactionModel {
  final int? id;
  final String title;
  final double amount;
  final TransactionType type; // income / expense
  final int categoryId;
  final DateTime date;
  final String? note;
  final DateTime createdAt;

  TransactionModel({
    this.id,
    required this.title,
    required this.amount,
    required this.type,
    required this.categoryId,
    required this.date,
    this.note,
    required this.createdAt,
  });

  // Convert ke Drift Companion untuk insert/update
  TransactionsCompanion toCompanion() {
    return TransactionsCompanion(
      id: id != null ? Value(id!) : const Value.absent(),
      title: Value(title),
      amount: Value(amount),
      type: Value(type.name),
      categoryId: Value(categoryId),
      date: Value(date),
      note: Value(note),
      createdAt: Value(createdAt),
    );
  }

  // Factory dari Drift entity
  factory TransactionModel.fromEntity(Transaction entity) {
    return TransactionModel(
      id: entity.id,
      title: entity.title,
      amount: entity.amount,
      type: TransactionType.values.byName(entity.type),
      categoryId: entity.categoryId,
      date: entity.date,
      note: entity.note,
      createdAt: entity.createdAt,
    );
  }

  // Copy with untuk update field tertentu
  TransactionModel copyWith({
    int? id,
    String? title,
    double? amount,
    TransactionType? type,
    int? categoryId,
    DateTime? date,
    String? note,
    DateTime? createdAt,
  }) {
    return TransactionModel(
      id: id ?? this.id,
      title: title ?? this.title,
      amount: amount ?? this.amount,
      type: type ?? this.type,
      categoryId: categoryId ?? this.categoryId,
      date: date ?? this.date,
      note: note ?? this.note,
      createdAt: createdAt ?? this.createdAt,
    );
  }
}

enum TransactionType { income, expense }

extension TransactionTypeExt on TransactionType {
  String get label => name == 'income' ? 'Pemasukan' : 'Pengeluaran';
  Color get color => name == 'income' ? Colors.green : Colors.red;
  IconData get icon => name == 'income' ? Icons.arrow_downward : Icons.arrow_upward;
}
```

Sekarang buat `lib/features/finance/data/models/category_model.dart`:

```dart
import 'package:drift/drift.dart';
import 'package:finance_tracker/core/database/app_database.dart';

class CategoryModel {
  final int? id;
  final String name;
  final String iconCodePoint; // IconData codePoint sebagai string
  final String fontFamily; // MaterialIcons, CupertinoIcons, dll
  final int colorValue; // Color sebagai int (ARGB)
  final TransactionType type; // income / expense
  final bool isDefault;
  final DateTime createdAt;

  CategoryModel({
    this.id,
    required this.name,
    required this.iconCodePoint,
    required this.fontFamily,
    required this.colorValue,
    required this.type,
    this.isDefault = false,
    required this.createdAt,
  });

  // Convert ke Drift Companion
  CategoriesCompanion toCompanion() {
    return CategoriesCompanion(
      id: id != null ? Value(id!) : const Value.absent(),
      name: Value(name),
      iconCodePoint: Value(iconCodePoint),
      fontFamily: Value(fontFamily),
      colorValue: Value(colorValue),
      type: Value(type.name),
      isDefault: Value(isDefault),
      createdAt: Value(createdAt),
    );
  }

  factory CategoryModel.fromEntity(Category entity) {
    return CategoryModel(
      id: entity.id,
      name: entity.name,
      iconCodePoint: entity.iconCodePoint,
      fontFamily: entity.fontFamily,
      colorValue: entity.colorValue,
      type: TransactionType.values.byName(entity.type),
      isDefault: entity.isDefault,
      createdAt: entity.createdAt,
    );
  }

  // Helper untuk dapatkan IconData
  IconData get iconData {
    return IconData(
      int.parse(iconCodePoint),
      fontFamily: fontFamily,
    );
  }

  Color get color => Color(colorValue);

  CategoryModel copyWith({
    int? id,
    String? name,
    String? iconCodePoint,
    String? fontFamily,
    int? colorValue,
    TransactionType? type,
    bool? isDefault,
    DateTime? createdAt,
  }) {
    return CategoryModel(
      id: id ?? this.id,
      name: name ?? this.name,
      iconCodePoint: iconCodePoint ?? this.iconCodePoint,
      fontFamily: fontFamily ?? this.fontFamily,
      colorValue: colorValue ?? this.colorValue,
      type: type ?? this.type,
      isDefault: isDefault ?? this.isDefault,
      createdAt: createdAt ?? this.createdAt,
    );
  }
}
```

---

## 2. Repository Layer

Buat `lib/features/finance/data/repositories/transaction_repository.dart`:

```dart
import 'package:finance_tracker/core/database/app_database.dart';
import 'package:finance_tracker/features/finance/data/models/transaction_model.dart';

abstract class TransactionRepository {
  Stream<List<TransactionModel>> watchAllTransactions();
  Stream<List<TransactionModel>> watchTransactionsByDateRange(DateTime start, DateTime end);
  Stream<List<TransactionModel>> watchTransactionsByCategory(int categoryId);
  Future<TransactionModel?> getTransactionById(int id);
  Future<int> insertTransaction(TransactionModel transaction);
  Future<bool> updateTransaction(TransactionModel transaction);
  Future<int> deleteTransaction(int id);
  Future<double> getTotalIncome(DateTime start, DateTime end);
  Future<double> getTotalExpense(DateTime start, DateTime end);
}

class TransactionRepositoryImpl implements TransactionRepository {
  final AppDatabase _db;

  TransactionRepositoryImpl(this._db);

  @override
  Stream<List<TransactionModel>> watchAllTransactions() {
    return (_db.select(_db.transactions)
          ..orderBy([(t) => OrderingTerm.desc(t.date)]))
        .watch()
        .map((list) => list.map(TransactionModel.fromEntity).toList());
  }

  @override
  Stream<List<TransactionModel>> watchTransactionsByDateRange(
    DateTime start,
    DateTime end,
  ) {
    return (_db.select(_db.transactions)
          ..where((t) => t.date.isBetweenValues(start, end))
          ..orderBy([(t) => OrderingTerm.desc(t.date)]))
        .watch()
        .map((list) => list.map(TransactionModel.fromEntity).toList());
  }

  @override
  Stream<List<TransactionModel>> watchTransactionsByCategory(int categoryId) {
    return (_db.select(_db.transactions)
          ..where((t) => t.categoryId.equals(categoryId))
          ..orderBy([(t) => OrderingTerm.desc(t.date)]))
        .watch()
        .map((list) => list.map(TransactionModel.fromEntity).toList());
  }

  @override
  Future<TransactionModel?> getTransactionById(int id) async {
    final query = _db.select(_db.transactions)..where((t) => t.id.equals(id));
    final result = await query.getSingleOrNull();
    return result != null ? TransactionModel.fromEntity(result) : null;
  }

  @override
  Future<int> insertTransaction(TransactionModel transaction) async {
    return await _db.into(_db.transactions).insert(transaction.toCompanion());
  }

  @override
  Future<bool> updateTransaction(TransactionModel transaction) async {
    if (transaction.id == null) return false;
    return await _db.update(_db.transactions).replace(transaction.toCompanion());
  }

  @override
  Future<int> deleteTransaction(int id) async {
    return await (_db.delete(_db.transactions)
          ..where((t) => t.id.equals(id)))
        .go();
  }

  @override
  Future<double> getTotalIncome(DateTime start, DateTime end) async {
    final query = _db.selectOnly(_db.transactions)
      ..addColumns([_db.transactions.amount.sum()])
      ..where(_db.transactions.type.equals('income') &
          _db.transactions.date.isBetweenValues(start, end));
    final result = await query.getSingle();
    return result.read(_db.transactions.amount.sum()) ?? 0.0;
  }

  @override
  Future<double> getTotalExpense(DateTime start, DateTime end) async {
    final query = _db.selectOnly(_db.transactions)
      ..addColumns([_db.transactions.amount.sum()])
      ..where(_db.transactions.type.equals('expense') &
          _db.transactions.date.isBetweenValues(start, end));
    final result = await query.getSingle();
    return result.read(_db.transactions.amount.sum()) ?? 0.0;
  }
}
```

Buat `lib/features/finance/data/repositories/category_repository.dart`:

```dart
import 'package:finance_tracker/core/database/app_database.dart';
import 'package:finance_tracker/features/finance/data/models/category_model.dart';

abstract class CategoryRepository {
  Stream<List<CategoryModel>> watchAllCategories();
  Stream<List<CategoryModel>> watchCategoriesByType(TransactionType type);
  Future<CategoryModel?> getCategoryById(int id);
  Future<int> insertCategory(CategoryModel category);
  Future<bool> updateCategory(CategoryModel category);
  Future<int> deleteCategory(int id);
  Future<void> seedDefaultCategories();
}

class CategoryRepositoryImpl implements CategoryRepository {
  final AppDatabase _db;

  CategoryRepositoryImpl(this._db);

  @override
  Stream<List<CategoryModel>> watchAllCategories() {
    return (_db.select(_db.categories)
          ..orderBy([
            (c) => OrderingTerm.asc(c.type),
            (c) => OrderingTerm.asc(c.name),
          ]))
        .watch()
        .map((list) => list.map(CategoryModel.fromEntity).toList());
  }

  @override
  Stream<List<CategoryModel>> watchCategoriesByType(TransactionType type) {
    return (_db.select(_db.categories)
          ..where((c) => c.type.equals(type.name))
          ..orderBy([(c) => OrderingTerm.asc(c.name)]))
        .watch()
        .map((list) => list.map(CategoryModel.fromEntity).toList());
  }

  @override
  Future<CategoryModel?> getCategoryById(int id) async {
    final query = _db.select(_db.categories)..where((c) => c.id.equals(id));
    final result = await query.getSingleOrNull();
    return result != null ? CategoryModel.fromEntity(result) : null;
  }

  @override
  Future<int> insertCategory(CategoryModel category) async {
    return await _db.into(_db.categories).insert(category.toCompanion());
  }

  @override
  Future<bool> updateCategory(CategoryModel category) async {
    if (category.id == null) return false;
    return await _db.update(_db.categories).replace(category.toCompanion());
  }

  @override
  Future<int> deleteCategory(int id) async {
    // Cek apakah kategori masih dipakai transaksi
    final txCount = await (_db.selectOnly(_db.transactions)
          ..addColumns([_db.transactions.id.count()])
          ..where(_db.transactions.categoryId.equals(id)))
        .getSingle();
    
    if (txCount.read(_db.transactions.id.count())! > 0) {
      throw Exception('Kategori masih digunakan transaksi');
    }
    
    return await (_db.delete(_db.categories)
          ..where((c) => c.id.equals(id)))
        .go();
  }

  @override
  Future<void> seedDefaultCategories() async {
    final existing = await _db.select(_db.categories).get();
    if (existing.isNotEmpty) return; // Sudah di-seed

    final defaults = [
      // Income categories
      CategoryModel(
        name: 'Gaji',
        iconCodePoint: '0xe0b0', // Icons.work
        fontFamily: 'MaterialIcons',
        colorValue: Colors.green.value,
        type: TransactionType.income,
        isDefault: true,
        createdAt: DateTime.now(),
      ),
      CategoryModel(
        name: 'Freelance',
        iconCodePoint: '0xe3ae', // Icons.laptop_mac
        fontFamily: 'MaterialIcons',
        colorValue: Colors.blue.value,
        type: TransactionType.income,
        isDefault: true,
        createdAt: DateTime.now(),
      ),
      CategoryModel(
        name: 'Investasi',
        iconCodePoint: '0xe2a7', // Icons.trending_up
        fontFamily: 'MaterialIcons',
        colorValue: Colors.purple.value,
        type: TransactionType.income,
        isDefault: true,
        createdAt: DateTime.now(),
      ),
      CategoryModel(
        name: 'Hadiah',
        iconCodePoint: '0xe8e6', // Icons.card_giftcard
        fontFamily: 'MaterialIcons',
        colorValue: Colors.orange.value,
        type: TransactionType.income,
        isDefault: true,
        createdAt: DateTime.now(),
      ),
      // Expense categories
      CategoryModel(
        name: 'Makanan',
        iconCodePoint: '0xe32a', // Icons.restaurant
        fontFamily: 'MaterialIcons',
        colorValue: Colors.red.value,
        type: TransactionType.expense,
        isDefault: true,
        createdAt: DateTime.now(),
      ),
      CategoryModel(
        name: 'Transport',
        iconCodePoint: '0xe530', // Icons.directions_bus
        fontFamily: 'MaterialIcons',
        colorValue: Colors.blue.value,
        type: TransactionType.expense,
        isDefault: true,
        createdAt: DateTime.now(),
      ),
      CategoryModel(
        name: 'Belanja',
        iconCodePoint: '0xe876', // Icons.shopping_cart
        fontFamily: 'MaterialIcons',
        colorValue: Colors.pink.value,
        type: TransactionType.expense,
        isDefault: true,
        createdAt: DateTime.now(),
      ),
      CategoryModel(
        name: 'Hiburan',
        iconCodePoint: '0xe32e', // Icons.movie
        fontFamily: 'MaterialIcons',
        colorValue: Colors.purple.value,
        type: TransactionType.expense,
        isDefault: true,
        createdAt: DateTime.now(),
      ),
      CategoryModel(
        name: 'Kesehatan',
        iconCodePoint: '0xe0e1', // Icons.local_hospital
        fontFamily: 'MaterialIcons',
        colorValue: Colors.teal.value,
        type: TransactionType.expense,
        isDefault: true,
        createdAt: DateTime.now(),
      ),
      CategoryModel(
        name: 'Pendidikan',
        iconCodePoint: '0xe80c', // Icons.school
        fontFamily: 'MaterialIcons',
        colorValue: Colors.indigo.value,
        type: TransactionType.expense,
        isDefault: true,
        createdAt: DateTime.now(),
      ),
      CategoryModel(
        name: 'Lainnya',
        iconCodePoint: '0xe8d6', // Icons.category
        fontFamily: 'MaterialIcons',
        colorValue: Colors.grey.value,
        type: TransactionType.expense,
        isDefault: true,
        createdAt: DateTime.now(),
      ),
    ];

    await _db.batch((batch) {
      for (final cat in defaults) {
        batch.insert(_db.categories, cat.toCompanion());
      }
    });
  }
}
```

---

## 3. ViewModel - Logika Bisnis

Buat `lib/features/finance/presentation/viewmodels/finance_viewmodel.dart`:

```dart
import 'package:flutter/material.dart';
import 'package:finance_tracker/features/finance/data/models/transaction_model.dart';
import 'package:finance_tracker/features/finance/data/models/category_model.dart';
import 'package:finance_tracker/features/finance/data/repositories/transaction_repository.dart';
import 'package:finance_tracker/features/finance/data/repositories/category_repository.dart';

class FinanceViewModel extends ChangeNotifier {
  final TransactionRepository _transactionRepo;
  final CategoryRepository _categoryRepo;

  FinanceViewModel({
    required TransactionRepository transactionRepo,
    required CategoryRepository categoryRepo,
  })  : _transactionRepo = transactionRepo,
        _categoryRepo = categoryRepo {
    _init();
  }

  // State
  List<TransactionModel> _transactions = [];
  List<CategoryModel> _categories = [];
  List<CategoryModel> _incomeCategories = [];
  List<CategoryModel> _expenseCategories = [];
  bool _isLoading = false;
  String? _error;

  // Getters
  List<TransactionModel> get transactions => _transactions;
  List<CategoryModel> get categories => _categories;
  List<CategoryModel> get incomeCategories => _incomeCategories;
  List<CategoryModel> get expenseCategories => _expenseCategories;
  bool get isLoading => _isLoading;
  String? get error => _error;

  // Computed
  double get totalIncome => _transactions
      .where((t) => t.type == TransactionType.income)
      .fold(0.0, (sum, t) => sum + t.amount);

  double get totalExpense => _transactions
      .where((t) => t.type == TransactionType.expense)
      .fold(0.0, (sum, t) => sum + t.amount);

  double get balance => totalIncome - totalExpense;

  Future<void> _init() async {
    _isLoading = true;
    notifyListeners();

    try {
      await _categoryRepo.seedDefaultCategories();
      _subscribeToStreams();
    } catch (e) {
      _error = e.toString();
    } finally {
      _isLoading = false;
      notifyListeners();
    }
  }

  void _subscribeToStreams() {
    _transactionRepo.watchAllTransactions().listen((list) {
      _transactions = list;
      notifyListeners();
    });

    _categoryRepo.watchAllCategories().listen((list) {
      _categories = list;
      _incomeCategories = list.where((c) => c.type == TransactionType.income).toList();
      _expenseCategories = list.where((c) => c.type == TransactionType.expense).toList();
      notifyListeners();
    });
  }

  // === TRANSACTION OPERATIONS ===
  Future<bool> addTransaction({
    required String title,
    required double amount,
    required TransactionType type,
    required int categoryId,
    required DateTime date,
    String? note,
  }) async {
    try {
      final transaction = TransactionModel(
        title: title,
        amount: amount,
        type: type,
        categoryId: categoryId,
        date: date,
        note: note,
        createdAt: DateTime.now(),
      );
      await _transactionRepo.insertTransaction(transaction);
      return true;
    } catch (e) {
      _error = 'Gagal menambah transaksi: $e';
      notifyListeners();
      return false;
    }
  }

  Future<bool> updateTransaction(TransactionModel transaction) async {
    try {
      await _transactionRepo.updateTransaction(transaction);
      return true;
    } catch (e) {
      _error = 'Gagal update transaksi: $e';
      notifyListeners();
      return false;
    }
  }

  Future<bool> deleteTransaction(int id) async {
    try {
      await _transactionRepo.deleteTransaction(id);
      return true;
    } catch (e) {
      _error = 'Gagal hapus transaksi: $e';
      notifyListeners();
      return false;
    }
  }

  // === CATEGORY OPERATIONS ===
  Future<bool> addCategory({
    required String name,
    required IconData icon,
    required Color color,
    required TransactionType type,
  }) async {
    try {
      final category = CategoryModel(
        name: name,
        iconCodePoint: icon.codePoint.toString(),
        fontFamily: icon.fontFamily ?? 'MaterialIcons',
        colorValue: color.value,
        type: type,
        createdAt: DateTime.now(),
      );
      await _categoryRepo.insertCategory(category);
      return true;
    } catch (e) {
      _error = 'Gagal menambah kategori: $e';
      notifyListeners();
      return false;
    }
  }

  Future<bool> updateCategory(CategoryModel category) async {
    try {
      await _categoryRepo.updateCategory(category);
      return true;
    } catch (e) {
      _error = 'Gagal update kategori: $e';
      notifyListeners();
      return false;
    }
  }

  Future<bool> deleteCategory(int id) async {
    try {
      await _categoryRepo.deleteCategory(id);
      return true;
    } catch (e) {
      _error = 'Gagal hapus kategori: $e';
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

## 4. UI - Halaman Transaksi

Buat `lib/features/finance/presentation/pages/transaction_page.dart`:

```dart
import 'package:flutter/material.dart';
import 'package:intl/intl.dart';
import 'package:provider/provider.dart';
import 'package:finance_tracker/features/finance/data/models/transaction_model.dart';
import 'package:finance_tracker/features/finance/data/models/category_model.dart';
import 'package:finance_tracker/features/finance/presentation/viewmodels/finance_viewmodel.dart';
import 'package:finance_tracker/features/finance/presentation/widgets/transaction_form_bottom_sheet.dart';
import 'package:finance_tracker/features/finance/presentation/widgets/category_chip.dart';

class TransactionPage extends StatelessWidget {
  const TransactionPage({super.key});

  @override
  Widget build(BuildContext context) {
    return Consumer<FinanceViewModel>(
      builder: (context, vm, _) {
        if (vm.isLoading) {
          return const Center(child: CircularProgressIndicator());
        }

        // Group transactions by date
        final grouped = <DateTime, List<TransactionModel>>{};
        for (final tx in vm.transactions) {
          final dateKey = DateTime(tx.date.year, tx.date.month, tx.date.day);
          grouped.putIfAbsent(dateKey, () => []).add(tx);
        }
        final sortedDates = grouped.keys.toList()..sort((a, b) => b.compareTo(a));

        return Scaffold(
          appBar: AppBar(
            title: const Text('Transaksi'),
            actions: [
              IconButton(
                icon: const Icon(Icons.add),
                onPressed: () => _showTransactionForm(context, vm),
              ),
            ],
          ),
          body: vm.transactions.isEmpty
              ? _buildEmptyState(context, vm)
              : ListView.builder(
                  padding: const EdgeInsets.all(16),
                  itemCount: sortedDates.length,
                  itemBuilder: (context, index) {
                    final date = sortedDates[index];
                    final txs = grouped[date]!;
                    final dateStr = DateFormat('EEEE, d MMMM yyyy', 'id_ID').format(date);
                    final dayTotal = txs.fold(0.0, (sum, t) => 
                      sum + (t.type == TransactionType.income ? t.amount : -t.amount));

                    return Column(
                      crossAxisAlignment: CrossAxisAlignment.start,
                      children: [
                        Padding(
                          padding: const EdgeInsets.symmetric(vertical: 8),
                          child: Row(
                            mainAxisAlignment: MainAxisAlignment.spaceBetween,
                            children: [
                              Text(dateStr, style: Theme.of(context).textTheme.titleMedium),
                              Text(
                                NumberFormat.currency(locale: 'id_ID', symbol: 'Rp ', decimalDigits: 0)
                                    .format(dayTotal),
                                style: TextStyle(
                                  fontWeight: FontWeight.bold,
                                  color: dayTotal >= 0 ? Colors.green : Colors.red,
                                ),
                              ),
                            ],
                          ),
                        ),
                        ...txs.map((tx) => _buildTransactionTile(context, vm, tx)),
                        const SizedBox(height: 16),
                      ],
                    );
                  },
                ),
        );
      },
    );
  }

  Widget _buildEmptyState(BuildContext context, FinanceViewModel vm) {
    return Center(
      child: Column(
        mainAxisAlignment: MainAxisAlignment.center,
        children: [
          Icon(Icons.receipt_long, size: 80, color: Colors.grey[400]),
          const SizedBox(height: 16),
          Text('Belum ada transaksi', style: Theme.of(context).textTheme.headlineSmall),
          const SizedBox(height: 8),
          Text('Tambah pemasukan atau pengeluaran pertama kamu', style: TextStyle(color: Colors.grey[600])),
          const SizedBox(height: 24),
          FilledButton.icon(
            icon: const Icon(Icons.add),
            label: const Text('Tambah Transaksi'),
            onPressed: () => _showTransactionForm(context, vm),
          ),
        ],
      ),
    );
  }

  Widget _buildTransactionTile(BuildContext context, FinanceViewModel vm, TransactionModel tx) {
    final category = vm.categories.firstWhere(
      (c) => c.id == tx.categoryId,
      orElse: () => CategoryModel(
        name: 'Unknown',
        iconCodePoint: '0xe8d6',
        fontFamily: 'MaterialIcons',
        colorValue: Colors.grey.value,
        type: tx.type,
        createdAt: DateTime.now(),
      ),
    );

    final isIncome = tx.type == TransactionType.income;
    final amountStr = NumberFormat.currency(locale: 'id_ID', symbol: 'Rp ', decimalDigits: 0).format(tx.amount);

    return Dismissible(
      key: ValueKey(tx.id),
      direction: DismissDirection.endToStart,
      background: Container(
        alignment: Alignment.centerRight,
        padding: const EdgeInsets.only(right: 20),
        color: Colors.red,
        child: const Icon(Icons.delete, color: Colors.white),
      ),
      confirmDismiss: (_) async {
        return await showDialog<bool>(
          context: context,
          builder: (ctx) => AlertDialog(
            title: const Text('Hapus Transaksi?'),
            content: Text('Yakin hapus "${tx.title}"?'),
            actions: [
              TextButton(onPressed: () => Navigator.pop(ctx, false), child: const Text('Batal')),
              FilledButton(onPressed: () => Navigator.pop(ctx, true), child: const Text('Hapus')),
            ],
          ),
        ) ?? false;
      },
      onDismissed: (_) => vm.deleteTransaction(tx.id!),
      child: Card(
        margin: const EdgeInsets.only(bottom: 8),
        child: ListTile(
          leading: CircleAvatar(
            backgroundColor: category.color.withOpacity(0.15),
            child: Icon(category.iconData, color: category.color, size: 20),
          ),
          title: Text(tx.title, style: const TextStyle(fontWeight: FontWeight.w500)),
          subtitle: Column(
            crossAxisAlignment: CrossAxisAlignment.start,
            children: [
              Text(tx.note?.isNotEmpty == true ? tx.note! : '-', style: const TextStyle(fontSize: 12)),
              const SizedBox(height: 4),
              Row(
                children: [
                  CategoryChip(category: category),
                  const Spacer(),
                  Text(
                    DateFormat('HH:mm').format(tx.date),
                    style: TextStyle(fontSize: 11, color: Colors.grey[600]),
                  ),
                ],
              ),
            ],
          ),
          trailing: Text(
            '${isIncome ? '+' : '-'} $amountStr',
            style: TextStyle(
              fontWeight: FontWeight.bold,
              color: isIncome ? Colors.green : Colors.red,
              fontSize: 16,
            ),
          ),
          onTap: () => _showTransactionForm(context, vm, transaction: tx),
        ),
      ),
    );
  }

  void _showTransactionForm(BuildContext context, FinanceViewModel vm, {TransactionModel? transaction}) {
    showModalBottomSheet(
      context: context,
      isScrollControlled: true,
      builder: (_) => TransactionFormBottomSheet(transaction: transaction),
    );
  }
}
```

---

## 5. UI - Form Transaksi (Bottom Sheet)

Buat `lib/features/finance/presentation/widgets/transaction_form_bottom_sheet.dart`:

```dart
import 'package:flutter/material.dart';
import 'package:provider/provider.dart';
import 'package:finance_tracker/features/finance/data/models/transaction_model.dart';
import 'package:finance_tracker/features/finance/data/models/category_model.dart';
import 'package:finance_tracker/features/finance/presentation/viewmodels/finance_viewmodel.dart';
import 'package:finance_tracker/features/finance/presentation/widgets/category_selector.dart';

class TransactionFormBottomSheet extends StatefulWidget {
  final TransactionModel? transaction;

  const TransactionFormBottomSheet({super.key, this.transaction});

  @override
  State<TransactionFormBottomSheet> createState() => _TransactionFormBottomSheetState();
}

class _TransactionFormBottomSheetState extends State<TransactionFormBottomSheet> {
  final _formKey = GlobalKey<FormState>();
  final _titleController = TextEditingController();
  final _amountController = TextEditingController();
  final _noteController = TextEditingController();
  
  TransactionType _selectedType = TransactionType.expense;
  int? _selectedCategoryId;
  DateTime _selectedDate = DateTime.now();
  TimeOfDay _selectedTime = TimeOfDay.now();

  @override
  void initState() {
    super.initState();
    if (widget.transaction != null) {
      final tx = widget.transaction!;
      _titleController.text = tx.title;
      _amountController.text = tx.amount.toString();
      _noteController.text = tx.note ?? '';
      _selectedType = tx.type;
      _selectedCategoryId = tx.categoryId;
      _selectedDate = tx.date;
      _selectedTime = TimeOfDay.fromDateTime(tx.date);
    }
  }

  @override
  void dispose() {
    _titleController.dispose();
    _amountController.dispose();
    _noteController.dispose();
    super.dispose();
  }

  @override
  Widget build(BuildContext context) {
    final vm = context.watch<FinanceViewModel>();
    final categories = _selectedType == TransactionType.income 
        ? vm.incomeCategories 
        : vm.expenseCategories;

    // Auto-select first category if none selected
    if (_selectedCategoryId == null && categories.isNotEmpty) {
      _selectedCategoryId = categories.first.id;
    }

    return Padding(
      padding: EdgeInsets.only(
        bottom: MediaQuery.of(context).viewInsets.bottom,
        left: 16,
        right: 16,
        top: 16,
      ),
      child: Form(
        key: _formKey,
        child: Column(
          mainAxisSize: MainAxisSize.min,
          crossAxisAlignment: CrossAxisAlignment.stretch,
          children: [
            Row(
              mainAxisAlignment: MainAxisAlignment.spaceBetween,
              children: [
                Text(
                  widget.transaction == null ? 'Tambah Transaksi' : 'Edit Transaksi',
                  style: Theme.of(context).textTheme.headlineSmall,
                ),
                IconButton(
                  icon: const Icon(Icons.close),
                  onPressed: () => Navigator.pop(context),
                ),
              ],
            ),
            const SizedBox(height: 16),
            
            // Type Selector
            SegmentedButton<TransactionType>(
              segments: const [
                ButtonSegment(
                  value: TransactionType.income,
                  label: Text('Pemasukan'),
                  icon: Icon(Icons.arrow_downward),
                ),
                ButtonSegment(
                  value: TransactionType.expense,
                  label: Text('Pengeluaran'),
                  icon: Icon(Icons.arrow_upward),
                ),
              ],
              selected: {_selectedType},
              onSelectionChanged: (set) {
                setState(() {
                  _selectedType = set.first;
                  _selectedCategoryId = null; // Reset category when type changes
                });
              },
            ),
            const SizedBox(height: 16),
            
            // Title
            TextFormField(
              controller: _titleController,
              decoration: const InputDecoration(
                labelText: 'Judul *',
                hintText: 'Contoh: Beli kopi, Gaji bulan ini',
                border: OutlineInputBorder(),
              ),
              validator: (v) => v?.isEmpty == true ? 'Wajib diisi' : null,
            ),
            const SizedBox(height: 12),
            
            // Amount
            TextFormField(
              controller: _amountController,
              decoration: const InputDecoration(
                labelText: 'Jumlah *',
                hintText: 'Contoh: 50000',
                prefixText: 'Rp ',
                border: OutlineInputBorder(),
              ),
              keyboardType: TextInputType.number,
              validator: (v) {
                if (v?.isEmpty == true) return 'Wajib diisi';
                if (double.tryParse(v!) == null) return 'Angka tidak valid';
                if (double.parse(v) <= 0) return 'Harus > 0';
                return null;
              },
            ),
            const SizedBox(height: 12),
            
            // Category Selector
            CategorySelector(
              categories: categories,
              selectedId: _selectedCategoryId,
              onChanged: (id) => setState(() => _selectedCategoryId = id),
            ),
            const SizedBox(height: 12),
            
            // Date & Time
            Row(
              children: [
                Expanded(
                  child: OutlinedButton.icon(
                    icon: const Icon(Icons.calendar_today),
                    label: Text(DateFormat('dd MMM yyyy', 'id_ID').format(_selectedDate)),
                    onPressed: () async {
                      final picked = await showDatePicker(
                        context: context,
                        initialDate: _selectedDate,
                        firstDate: DateTime(2020),
                        lastDate: DateTime.now().add(const Duration(days: 365)),
                      );
                      if (picked != null) setState(() => _selectedDate = picked);
                    },
                  ),
                ),
                const SizedBox(width: 12),
                Expanded(
                  child: OutlinedButton.icon(
                    icon: const Icon(Icons.access_time),
                    label: Text(_selectedTime.format(context)),
                    onPressed: () async {
                      final picked = await showTimePicker(
                        context: context,
                        initialTime: _selectedTime,
                      );
                      if (picked != null) setState(() => _selectedTime = picked);
                    },
                  ),
                ),
              ],
            ),
            const SizedBox(height: 12),
            
            // Note
            TextFormField(
              controller: _noteController,
              decoration: const InputDecoration(
                labelText: 'Catatan (opsional)',
                hintText: 'Tambah catatan...',
                border: OutlineInputBorder(),
              ),
              maxLines: 2,
            ),
            const SizedBox(height: 24),
            
            // Submit Button
            FilledButton(
              onPressed: vm.isLoading ? null : _submit,
              child: vm.isLoading
                  ? const SizedBox(height: 20, width: 20, child: CircularProgressIndicator(strokeWidth: 2))
                  : Text(widget.transaction == null ? 'Simpan' : 'Update'),
            ),
            const SizedBox(height: 16),
          ],
        ),
      ),
    );
  }

  Future<void> _submit() async {
    if (!_formKey.currentState!.validate()) return;
    if (_selectedCategoryId == null) {
      ScaffoldMessenger.of(context).showSnackBar(
        const SnackBar(content: Text('Pilih kategori terlebih dahulu')),
      );
      return;
    }

    final vm = context.read<FinanceViewModel>();
    final dateTime = DateTime(
      _selectedDate.year,
      _selectedDate.month,
      _selectedDate.day,
      _selectedTime.hour,
      _selectedTime.minute,
    );

    bool success;
    if (widget.transaction == null) {
      success = await vm.addTransaction(
        title: _titleController.text.trim(),
        amount: double.parse(_amountController.text),
        type: _selectedType,
        categoryId: _selectedCategoryId!,
        date: dateTime,
        note: _noteController.text.trim().isEmpty ? null : _noteController.text.trim(),
      );
    } else {
      final updated = widget.transaction!.copyWith(
        title: _titleController.text.trim(),
        amount: double.parse(_amountController.text),
        type: _selectedType,
        categoryId: _selectedCategoryId!,
        date: dateTime,
        note: _noteController.text.trim().isEmpty ? null : _noteController.text.trim(),
      );
      success = await vm.updateTransaction(updated);
    }

    if (success && mounted) {
      Navigator.pop(context);
      ScaffoldMessenger.of(context).showSnackBar(
        SnackBar(content: Text(widget.transaction == null ? 'Transaksi ditambahkan' : 'Transaksi diupdate')),
      );
    } else if (mounted) {
      ScaffoldMessenger.of(context).showSnackBar(
        SnackBar(content: Text(vm.error ?? 'Gagal menyimpan')),
      );
    }
  }
}
```

---

## 6. Widget Pendukung

Buat `lib/features/finance/presentation/widgets/category_chip.dart`:

```dart
import 'package:flutter/material.dart';
import 'package:finance_tracker/features/finance/data/models/category_model.dart';

class CategoryChip extends StatelessWidget {
  final CategoryModel category;
  final double fontSize;

  const CategoryChip({
    super.key,
    required this.category,
    this.fontSize = 12,
  });

  @override
  Widget build(BuildContext context) {
    return Container(
      padding: const EdgeInsets.symmetric(horizontal: 8, vertical: 2),
      decoration: BoxDecoration(
        color: category.color.withOpacity(0.15),
        borderRadius: BorderRadius.circular(12),
      ),
      child: Row(
        mainAxisSize: MainAxisSize.min,
        children: [
          Icon(category.iconData, size: fontSize, color: category.color),
          const SizedBox(width: 4),
          Text(
            category.name,
            style: TextStyle(
              fontSize: fontSize,
              fontWeight: FontWeight.w500,
              color: category.color,
            ),
          ),
        ],
      ),
    );
  }
}
```

Buat `lib/features/finance/presentation/widgets/category_selector.dart`:

```dart
import 'package:flutter/material.dart';
import 'package:finance_tracker/features/finance/data/models/category_model.dart';

class CategorySelector extends StatelessWidget {
  final List<CategoryModel> categories;
  final int? selectedId;
  final ValueChanged<int?> onChanged;

  const CategorySelector({
    super.key,
    required this.categories,
    required this.selectedId,
    required this.onChanged,
  });

  @override
  Widget build(BuildContext context) {
    if (categories.isEmpty) {
      return const Text('Belum ada kategori. Tambah di halaman Kategori.', style: TextStyle(color: Colors.grey));
    }

    return Wrap(
      spacing: 8,
      runSpacing: 8,
      children: categories.map((cat) {
        final isSelected = cat.id == selectedId;
        return FilterChip(
          selected: isSelected,
          onSelected: (_) => onSelected(cat.id),
          label: Row(
            mainAxisSize: MainAxisSize.min,
            children: [
              Icon(cat.iconData, size: 16, color: isSelected ? Colors.white : cat.color),
              const SizedBox(width: 6),
              Text(cat.name),
            ],
          ),
          selectedColor: cat.color,
          checkmarkColor: Colors.white,
          labelStyle: TextStyle(
            color: isSelected ? Colors.white : cat.color,
            fontWeight: isSelected ? FontWeight.bold : FontWeight.normal,
          ),
          side: BorderSide(color: cat.color),
          backgroundColor: cat.color.withOpacity(0.1),
        );
      }).toList(),
    );
  }
}
```

---

## 7. UI - Halaman Kategori

Buat `lib/features/finance/presentation/pages/category_page.dart`:

```dart
import 'package:flutter/material.dart';
import 'package:provider/provider.dart';
import 'package:finance_tracker/features/finance/data/models/category_model.dart';
import 'package:finance_tracker/features/finance/presentation/viewmodels/finance_viewmodel.dart';
import 'package:finance_tracker/features/finance/presentation/widgets/category_form_dialog.dart';

class CategoryPage extends StatelessWidget {
  const CategoryPage({super.key});

  @override
  Widget build(BuildContext context) {
    return DefaultTabController(
      length: 2,
      child: Scaffold(
        appBar: AppBar(
          title: const Text('Kelola Kategori'),
          bottom: const TabBar(
            tabs: [
              Tab(text: 'Pemasukan', icon: Icon(Icons.arrow_downward)),
              Tab(text: 'Pengeluaran', icon: Icon(Icons.arrow_upward)),
            ],
          ),
          actions: [
            IconButton(
              icon: const Icon(Icons.add),
              onPressed: () => _showCategoryForm(context),
            ),
          ],
        ),
        body: Consumer<FinanceViewModel>(
          builder: (context, vm, _) {
            return TabBarView(
              children: [
                _buildCategoryList(context, vm, vm.incomeCategories, TransactionType.income),
                _buildCategoryList(context, vm, vm.expenseCategories, TransactionType.expense),
              ],
            );
          },
        ),
      ),
    );
  }

  Widget _buildCategoryList(BuildContext context, FinanceViewModel vm, List<CategoryModel> categories, TransactionType type) {
    if (categories.isEmpty) {
      return Center(
        child: Column(
          mainAxisAlignment: MainAxisAlignment.center,
          children: [
            Icon(type == TransactionType.income ? Icons.arrow_downward : Icons.arrow_upward, size: 64, color: Colors.grey[400]),
            const SizedBox(height: 16),
            Text('Belum ada kategori ${type == TransactionType.income ? "pemasukan" : "pengeluaran"}'),
            const SizedBox(height: 16),
            FilledButton.icon(
              icon: const Icon(Icons.add),
              label: const Text('Tambah Kategori'),
              onPressed: () => _showCategoryForm(context, type: type),
            ),
          ],
        ),
      );
    }

    return ListView.separated(
      padding: const EdgeInsets.all(16),
      itemCount: categories.length,
      separatorBuilder: (_, __) => const SizedBox(height: 8),
      itemBuilder: (context, index) {
        final cat = categories[index];
        return Dismissible(
          key: ValueKey(cat.id),
          direction: DismissDirection.endToStart,
          background: Container(
            alignment: Alignment.centerRight,
            padding: const EdgeInsets.only(right: 20),
            color: Colors.red,
            child: const Icon(Icons.delete, color: Colors.white),
          ),
          confirmDismiss: cat.isDefault
              ? (_) async {
                  ScaffoldMessenger.of(context).showSnackBar(
                    const SnackBar(content: Text('Kategori default tidak bisa dihapus')),
                  );
                  return false;
                }
              : (_) async => await showDialog<bool>(
                    context: context,
                    builder: (ctx) => AlertDialog(
                      title: const Text('Hapus Kategori?'),
                      content: Text('Yakin hapus "${cat.name}"?'),
                      actions: [
                        TextButton(onPressed: () => Navigator.pop(ctx, false), child: const Text('Batal')),
                        FilledButton(onPressed: () => Navigator.pop(ctx, true), child: const Text('Hapus')),
                      ],
                    ),
                  ) ?? false,
          onDismissed: (_) => vm.deleteCategory(cat.id!),
          child: Card(
            child: ListTile(
              leading: CircleAvatar(
                backgroundColor: cat.color.withOpacity(0.15),
                child: Icon(cat.iconData, color: cat.color),
              ),
              title: Text(cat.name, style: const TextStyle(fontWeight: FontWeight.w500)),
              subtitle: cat.isDefault ? const Text('Default', style: TextStyle(fontSize: 11, color: Colors.grey)) : null,
              trailing: Row(
                mainAxisSize: MainAxisSize.min,
                children: [
                  IconButton(
                    icon: const Icon(Icons.edit, size: 20),
                    onPressed: () => _showCategoryForm(context, category: cat),
                  ),
                  if (!cat.isDefault)
                    IconButton(
                      icon: const Icon(Icons.delete_outline, size: 20, color: Colors.red),
                      onPressed: () => vm.deleteCategory(cat.id!),
                    ),
                ],
              ),
            ),
          ),
        );
      },
    );
  }

  void _showCategoryForm(BuildContext context, {CategoryModel? category, TransactionType? type}) {
    showDialog(
      context: context,
      builder: (_) => CategoryFormDialog(category: category, defaultType: type),
    );
  }
}
```

---

## 8. Dialog Form Kategori

Buat `lib/features/finance/presentation/widgets/category_form_dialog.dart`:

```dart
import 'package:flutter/material.dart';
import 'package:provider/provider.dart';
import 'package:finance_tracker/features/finance/data/models/category_model.dart';
import 'package:finance_tracker/features/finance/presentation/viewmodels/finance_viewmodel.dart';

class CategoryFormDialog extends StatefulWidget {
  final CategoryModel? category;
  final TransactionType? defaultType;

  const CategoryFormDialog({super.key, this.category, this.defaultType});

  @override
  State<CategoryFormDialog> createState() => _CategoryFormDialogState();
}

class _CategoryFormDialogState extends State<CategoryFormDialog> {
  final _formKey = GlobalKey<FormState>();
  final _nameController = TextEditingController();
  
  late TransactionType _selectedType;
  IconData _selectedIcon = Icons.category;
  Color _selectedColor = Colors.blue;
  final List<Color> _colorOptions = [
    Colors.red, Colors.pink, Colors.purple, Colors.deepPurple,
    Colors.indigo, Colors.blue, Colors.lightBlue, Colors.cyan,
    Colors.teal, Colors.green, Colors.lightGreen, Colors.lime,
    Colors.yellow, Colors.amber, Colors.orange, Colors.deepOrange,
    Colors.brown, Colors.grey, Colors.blueGrey,
  ];

  // Icon options
  final List<IconData> _incomeIcons = [
    Icons.work, Icons.attach_money, Icons.savings, Icons.trending_up,
    Icons.account_balance_wallet, Icons.monetization_on, Icons.card_giftcard,
  ];
  
  final List<IconData> _expenseIcons = [
    Icons.restaurant, Icons.directions_bus, Icons.shopping_cart, Icons.movie,
    Icons.local_hospital, Icons.school, Icons.home, Icons.phone_android,
    Icons.pets, Icons.sports_soccer, Icons.flight, Icons.local_gas_station,
  ];

  @override
  void initState() {
    super.initState();
    if (widget.category != null) {
      _nameController.text = widget.category!.name;
      _selectedType = widget.category!.type;
      _selectedIcon = widget.category!.iconData;
      _selectedColor = widget.category!.color;
    } else {
      _selectedType = widget.defaultType ?? TransactionType.expense;
    }
  }

  @override
  void dispose() {
    _nameController.dispose();
    super.dispose();
  }

  @override
  Widget build(BuildContext context) {
    final vm = context.watch<FinanceViewModel>();
    final icons = _selectedType == TransactionType.income ? _incomeIcons : _expenseIcons;

    return AlertDialog(
      title: Text(widget.category == null ? 'Tambah Kategori' : 'Edit Kategori'),
      content: Form(
        key: _formKey,
        child: SingleChildScrollView(
          child: Column(
            mainAxisSize: MainAxisSize.min,
            children: [
              // Name
              TextFormField(
                controller: _nameController,
                decoration: const InputDecoration(labelText: 'Nama Kategori *'),
                validator: (v) => v?.isEmpty == true ? 'Wajib diisi' : null,
              ),
              const SizedBox(height: 16),
              
              // Type
              SegmentedButton<TransactionType>(
                segments: const [
                  ButtonSegment(value: TransactionType.income, label: Text('Pemasukan'), icon: Icon(Icons.arrow_downward)),
                  ButtonSegment(value: TransactionType.expense, label: Text('Pengeluaran'), icon: Icon(Icons.arrow_upward)),
                ],
                selected: {_selectedType},
                onSelectionChanged: (set) {
                  setState(() {
                    _selectedType = set.first;
                    _selectedIcon = _selectedType == TransactionType.income ? Icons.work : Icons.restaurant;
                  });
                },
              ),
              const SizedBox(height: 16),
              
              // Icon Selector
              Text('Pilih Ikon', style: Theme.of(context).textTheme.titleSmall),
              const SizedBox(height: 8),
              Wrap(
                spacing: 8,
                runSpacing: 8,
                children: icons.map((icon) {
                  final isSelected = icon == _selectedIcon;
                  return InkWell(
                    onTap: () => setState(() => _selectedIcon = icon),
                    borderRadius: BorderRadius.circular(8),
                    child: Container(
                      padding: const EdgeInsets.all(12),
                      decoration: BoxDecoration(
                        color: isSelected ? _selectedColor : Colors.grey[200],
                        borderRadius: BorderRadius.circular(8),
                        border: Border.all(
                          color: isSelected ? _selectedColor : Colors.transparent,
                          width: 2,
                        ),
                      ),
                      child: Icon(icon, color: isSelected ? Colors.white : Colors.grey[700], size: 24),
                    ),
                  );
                }).toList(),
              ),
              const SizedBox(height: 16),
              
              // Color Selector
              Text('Pilih Warna', style: Theme.of(context).textTheme.titleSmall),
              const SizedBox(height: 8),
              Wrap(
                spacing: 8,
                runSpacing: 8,
                children: _colorOptions.map((color) {
                  final isSelected = color == _selectedColor;
                  return InkWell(
                    onTap: () => setState(() => _selectedColor = color),
                    borderRadius: BorderRadius.circular(20),
                    child: Container(
                      width: 36,
                      height: 36,
                      decoration: BoxDecoration(
                        color: color,
                        shape: BoxShape.circle,
                        border: isSelected ? Border.all(color: Colors.black, width: 3) : null,
                        boxShadow: isSelected ? [BoxShadow(color: color.withOpacity(0.5), blurRadius: 8, spreadRadius: 2)] : null,
                      ),
                      child: isSelected ? const Icon(Icons.check, color: Colors.white, size: 20) : null,
                    ),
                  );
                }).toList(),
              ),
            ],
          ),
        ),
      ),
      actions: [
        TextButton(onPressed: () => Navigator.pop(context), child: const Text('Batal')),
        FilledButton(
          onPressed: vm.isLoading ? null : _submit,
          child: vm.isLoading
              ? const SizedBox(height: 20, width: 20, child: CircularProgressIndicator(strokeWidth: 2))
              : Text(widget.category == null ? 'Tambah' : 'Simpan'),
        ),
      ],
    );
  }

  Future<void> _submit() async {
    if (!_formKey.currentState!.validate()) return;

    final vm = context.read<FinanceViewModel>();
    bool success;

    if (widget.category == null) {
      success = await vm.addCategory(
        name: _nameController.text.trim(),
        icon: _selectedIcon,
        color: _selectedColor,
        type: _selectedType,
      );
    } else {
      final updated = widget.category!.copyWith(
        name: _nameController.text.trim(),
        iconCodePoint: _selectedIcon.codePoint.toString(),
        fontFamily: _selectedIcon.fontFamily ?? 'MaterialIcons',
        colorValue: _selectedColor.value,
        type: _selectedType,
      );
      success = await vm.updateCategory(updated);
    }

    if (success && mounted) {
      Navigator.pop(context);
      ScaffoldMessenger.of(context).showSnackBar(
        SnackBar(content: Text(widget.category == null ? 'Kategori ditambahkan' : 'Kategori diupdate')),
      );
    } else if (mounted) {
      ScaffoldMessenger.of(context).showSnackBar(
        SnackBar(content: Text(vm.error ?? 'Gagal menyimpan')),
      );
    }
  }
}
```

---

## 9. Dependency Injection & Routing

Update `lib/core/di/injection.dart` (atau buat baru):

```dart
import 'package:get_it/get_it.dart';
import 'package:finance_tracker/core/database/app_database.dart';
import 'package:finance_tracker/features/finance/data/repositories/transaction_repository.dart';
import 'package:finance_tracker/features/finance/data/repositories/category_repository.dart';
import 'package:finance_tracker/features/finance/presentation/viewmodels/finance_viewmodel.dart';

final getIt = GetIt.instance;

Future<void> setupDependencies() async {
  // Database
  getIt.registerLazySingleton<AppDatabase>(() => AppDatabase());
  
  // Repositories
  getIt.registerLazySingleton<TransactionRepository>(
    () => TransactionRepositoryImpl(getIt<AppDatabase>()),
  );
  getIt.registerLazySingleton<CategoryRepository>(
    () => CategoryRepositoryImpl(getIt<AppDatabase>()),
  );
  
  // ViewModels
  getIt.registerFactory<FinanceViewModel>(
    () => FinanceViewModel(
      transactionRepo: getIt<TransactionRepository>(),
      categoryRepo: getIt<CategoryRepository>(),
    ),
  );
}
```

Update `main.dart` untuk inisialisasi DI dan provider:

```dart
import 'package:flutter/material.dart';
import 'package:provider/provider.dart';
import 'package:finance_tracker/core/di/injection.dart';
import 'package:finance_tracker/features/finance/presentation/viewmodels/finance_viewmodel.dart';
import 'package:finance_tracker/features/finance/presentation/pages/transaction_page.dart';
import 'package:finance_tracker/features/finance/presentation/pages/category_page.dart';

void main() async {
  WidgetsFlutterBinding.ensureInitialized();
  await setupDependencies();
  runApp(const MyApp());
}

class MyApp extends StatelessWidget {
  const MyApp({super.key});

  @override
  Widget build(BuildContext context) {
    return MultiProvider(
      providers: [
        ChangeNotifierProvider(create: (_) => getIt<FinanceViewModel>()),
      ],
      child: MaterialApp(
        title: 'Finance Tracker',
        theme: ThemeData(
          useMaterial3: true,
          colorSchemeSeed: Colors.blue,
        ),
        home: const MainNavigation(),
      ),
    );
  }
}

class MainNavigation extends StatefulWidget {
  const MainNavigation({super.key});

  @override
  State<MainNavigation> createState() => _MainNavigationState();
}

class _MainNavigationState extends State<MainNavigation> {
  int _currentIndex = 0;

  final _pages = [
    const TransactionPage(),
    const CategoryPage(),
    const Center(child: Text('Laporan (Coming Soon)')),
    const Center(child: Text('Pengaturan (Coming Soon)')),
  ];

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      body: _pages[_currentIndex],
      bottomNavigationBar: NavigationBar(
        selectedIndex: _currentIndex,
        onDestinationSelected: (i) => setState(() => _currentIndex = i),
        destinations: const [
          NavigationDestination(icon: Icon(Icons.receipt_long), label: 'Transaksi'),
          NavigationDestination(icon: Icon(Icons.category), label: 'Kategori'),
          NavigationDestination(icon: Icon(Icons.analytics), label: 'Laporan'),
          NavigationDestination(icon: Icon(Icons.settings), label: 'Pengaturan'),
        ],
      ),
    );
  }
}
```

---

## 10. Jalankan & Test

Pastikan `pubspec.yaml` sudah punya dependensi:

```yaml
dependencies:
  flutter:
    sdk: flutter
  drift: ^2.18.0
  sqlite3_flutter_libs: ^0.5.0
  path_provider: ^2.1.0
  path: ^1.9.0
  provider: ^6.1.0
  get_it: ^7.6.0
  intl: ^0.19.0
```

Jalankan:

```bash
flutter pub get
flutter pub run build_runner build --delete-conflicting-outputs
flutter run
```

---

## Kesimpulan

Di Part 2 ini kita sudah implementasi:
- ✅ **Model** Transaction & Category dengan Drift integration
- ✅ **Repository** pattern untuk abstraksi data layer
- ✅ **ViewModel** dengan state management via Provider
- ✅ **UI Transaksi**: List, Group by date, Swipe delete, Form bottom sheet
- ✅ **UI Kategori**: Tab income/expense, Icon & Color picker, Custom category

Di **Part 3** kita bakal bikin **Laporan & Chart** (pie chart kategori, line chart bulanan, export PDF/Excel).

---

**Coba sendiri!** Clone repo, jalankan, dan coba tambah transaksi harianmu. Share ke sosial media dan tag **@ahsai001**!