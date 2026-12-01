---
layout: post
title: "Flutter #81: Finance Tracker Part 3 - Reports & Charts"
date: 2026-12-02 07:00:00 +0700
categories: [flutter]
tags: [flutter, dart, tutorial, indonesia]
---

Selamat datang di **Flutter #81** — bagian ketiga dari seri *Finance Tracker App*. Di artikel sebelumnya (#79 & #80), kita sudah membangun:

1. **Part 1** — Setup project, database Drift, model `Transaction` & `Category`, serta repository pattern.
2. **Part 2** — CRUD transaksi & kategori lengkap dengan form validasi, list transaksi dengan filter, dan state management pakai Provider.

Hari ini kita bakal bikin **fitur laporan & visualisasi data** — supaya user bisa lihat ringkasan keuangan bulanan, perbandingan pemasukan vs pengeluaran, dan breakdown per kategori pakai **chart yang interaktif**.

> 💡 **Prasyarat**: Sudah ikuti Part 1 & 2. Kode lengkap ada di repo GitHub (link di akhir artikel).

---

## 1. Dependencies Baru: `fl_chart`

Kita pakai package `fl_chart` — library chart paling populer & maintained untuk Flutter.

```yaml
# pubspec.yaml
dependencies:
  flutter:
    sdk: flutter
  provider: ^6.1.1
  drift: ^2.18.0
  sqlite3_flutter_libs: ^0.5.0
  path_provider: ^2.1.1
  path: ^1.9.0
  intl: ^0.19.0
  fl_chart: ^0.68.0   # ← TAMBAH INI
```

Jalankan:

```bash
flutter pub get
```

---

## 2. Model Data untuk Laporan

Buat file baru `lib/features/reports/models/report_models.dart` — ini *data transfer object* (DTO) buat bikin chart lebih gampang.

```dart
// lib/features/reports/models/report_models.dart
import 'package:intl/intl.dart';

/// Ringkasan keuangan bulanan
class MonthlySummary {
  final DateTime month; // bulan & tahun (misal: 2026-12-01)
  final double totalIncome;
  final double totalExpense;
  final double balance;

  MonthlySummary({
    required this.month,
    required this.totalIncome,
    required this.totalExpense,
  }) : balance = totalIncome - totalExpense;

  String get monthLabel => DateFormat('MMM yyyy', 'id_ID').format(month);
  String get incomeLabel => NumberFormat.currency(locale: 'id_ID', symbol: 'Rp ', decimalDigits: 0).format(totalIncome);
  String get expenseLabel => NumberFormat.currency(locale: 'id_ID', symbol: 'Rp ', decimalDigits: 0).format(totalExpense);
  String get balanceLabel => NumberFormat.currency(locale: 'id_ID', symbol: 'Rp ', decimalDigits: 0).format(balance);
  bool get isPositive => balance >= 0;
}

/// Breakdown per kategori (untuk pie chart)
class CategoryBreakdown {
  final String categoryId;
  final String categoryName;
  final String categoryIcon;
  final int categoryColor;
  final double totalAmount;
  final int transactionCount;
  final double percentage;

  CategoryBreakdown({
    required this.categoryId,
    required this.categoryName,
    required this.categoryIcon,
    required this.categoryColor,
    required this.totalAmount,
    required this.transactionCount,
    required this.percentage,
  });

  String get amountLabel => NumberFormat.currency(locale: 'id_ID', symbol: 'Rp ', decimalDigits: 0).format(totalAmount);
}

/// Data point untuk line chart (tren 6 bulan)
class TrendDataPoint {
  final DateTime month;
  final double income;
  final double expense;

  TrendDataPoint({
    required this.month,
    required this.income,
    required this.expense,
  });

  String get monthLabel => DateFormat('MMM', 'id_ID').format(month);
}
```

---

## 3. Repository Method untuk Aggregasi Data

Tambah method di `TransactionRepository` (`lib/data/repositories/transaction_repository.dart`) — query SQL agregat pakai Drift.

```dart
// lib/data/repositories/transaction_repository.dart
// ... import existing ...

/// Tambahkan di dalam class TransactionRepository

/// Ambil ringkasan bulanan (6 bulan terakhir)
Future<List<MonthlySummary>> getMonthlySummaries({int months = 6}) async {
  final now = DateTime.now();
  final startDate = DateTime(now.year, now.month - months + 1, 1);
  final endDate = DateTime(now.year, now.month + 1, 0, 23, 59, 59);

  final query = '''
    SELECT 
      strftime('%Y-%m', date) as month,
      SUM(CASE WHEN type = 'income' THEN amount ELSE 0 END) as total_income,
      SUM(CASE WHEN type = 'expense' THEN amount ELSE 0 END) as total_expense
    FROM transactions
    WHERE date BETWEEN ? AND ?
    GROUP BY strftime('%Y-%m', date)
    ORDER BY month ASC
  ''';

  final rows = await _db.customSelect(query, variables: [
    Variable(startDate.toIso8601String()),
    Variable(endDate.toIso8601String()),
  ]).get();

  return rows.map((row) {
    final monthStr = row.read<String>('month')!;
    final parts = monthStr.split('-');
    final month = DateTime(int.parse(parts[0]), int.parse(parts[1]), 1);
    final income = (row.read<num>('total_income') ?? 0).toDouble();
    final expense = (row.read<num>('total_expense') ?? 0).toDouble();
    return MonthlySummary(month: month, totalIncome: income, totalExpense: expense);
  }).toList();
}

/// Breakdown pengeluaran per kategori (bulan ini)
Future<List<CategoryBreakdown>> getExpenseBreakdownByCategory({
  required DateTime month,
}) async {
  final startDate = DateTime(month.year, month.month, 1);
  final endDate = DateTime(month.year, month.month + 1, 0, 23, 59, 59);

  // Total expense bulan ini
  final totalExpenseQuery = '''
    SELECT SUM(amount) as total FROM transactions
    WHERE type = 'expense' AND date BETWEEN ? AND ?
  ''';
  final totalRows = await _db.customSelect(totalExpenseQuery, variables: [
    Variable(startDate.toIso8601String()),
    Variable(endDate.toIso8601String()),
  ]).get();
  final totalExpense = (totalRows.first.read<num>('total') ?? 0).toDouble();

  if (totalExpense == 0) return [];

  // Breakdown per kategori
  final breakdownQuery = '''
    SELECT 
      c.id as category_id,
      c.name as category_name,
      c.icon as category_icon,
      c.color as category_color,
      SUM(t.amount) as total_amount,
      COUNT(*) as transaction_count
    FROM transactions t
    JOIN categories c ON t.category_id = c.id
    WHERE t.type = 'expense' AND t.date BETWEEN ? AND ?
    GROUP BY c.id, c.name, c.icon, c.color
    ORDER BY total_amount DESC
  ''';

  final rows = await _db.customSelect(breakdownQuery, variables: [
    Variable(startDate.toIso8601String()),
    Variable(endDate.toIso8601String()),
  ]).get();

  return rows.map((row) {
    final amount = (row.read<num>('total_amount') ?? 0).toDouble();
    return CategoryBreakdown(
      categoryId: row.read<String>('category_id')!,
      categoryName: row.read<String>('category_name')!,
      categoryIcon: row.read<String>('category_icon')!,
      categoryColor: row.read<int>('category_color')!,
      totalAmount: amount,
      transactionCount: row.read<int>('transaction_count')!,
      percentage: (amount / totalExpense * 100),
    );
  }).toList();
}

/// Tren 6 bulan (income vs expense)
Future<List<TrendDataPoint>> getTrendData({int months = 6}) async {
  final now = DateTime.now();
  final startDate = DateTime(now.year, now.month - months + 1, 1);
  final endDate = DateTime(now.year, now.month + 1, 0, 23, 59, 59);

  final query = '''
    SELECT 
      strftime('%Y-%m', date) as month,
      SUM(CASE WHEN type = 'income' THEN amount ELSE 0 END) as income,
      SUM(CASE WHEN type = 'expense' THEN amount ELSE 0 END) as expense
    FROM transactions
    WHERE date BETWEEN ? AND ?
    GROUP BY strftime('%Y-%m', date)
    ORDER BY month ASC
  ''';

  final rows = await _db.customSelect(query, variables: [
    Variable(startDate.toIso8601String()),
    Variable(endDate.toIso8601String()),
  ]).get();

  return rows.map((row) {
    final monthStr = row.read<String>('month')!;
    final parts = monthStr.split('-');
    final month = DateTime(int.parse(parts[0]), int.parse(parts[1]), 1);
    final income = (row.read<num>('income') ?? 0).toDouble();
    final expense = (row.read<num>('expense') ?? 0).toDouble();
    return TrendDataPoint(month: month, income: income, expense: expense);
  }).toList();
}
```

> **Catatan**: Drift `customSelect` butuh import `import 'package:drift/drift.dart';` buat `Variable`.

---

## 4. Report Provider (State Management)

Buat `lib/features/reports/providers/report_provider.dart` — wrapper biar UI gampang konsumsi data async.

```dart
// lib/features/reports/providers/report_provider.dart
import 'package:flutter/material.dart';
import 'package:finance_tracker/data/repositories/transaction_repository.dart';
import '../models/report_models.dart';

class ReportProvider extends ChangeNotifier {
  final TransactionRepository _repository;

  ReportProvider(this._repository);

  bool _isLoading = false;
  String? _error;
  List<MonthlySummary> _monthlySummaries = [];
  List<CategoryBreakdown> _expenseBreakdown = [];
  List<TrendDataPoint> _trendData = [];
  DateTime _selectedMonth = DateTime.now();

  // Getters
  bool get isLoading => _isLoading;
  String? get error => _error;
  List<MonthlySummary> get monthlySummaries => _monthlySummaries;
  List<CategoryBreakdown> get expenseBreakdown => _expenseBreakdown;
  List<TrendDataPoint> get trendData => _trendData;
  DateTime get selectedMonth => _selectedMonth;
  MonthlySummary? get currentMonthSummary => _monthlySummaries.isNotEmpty
      ? _monthlySummaries.lastWhere(
          (s) => s.month.year == _selectedMonth.year && s.month.month == _selectedMonth.month,
          orElse: () => _monthlySummaries.last,
        )
      : null;

  /// Load semua data laporan
  Future<void> loadReports() async {
    _isLoading = true;
    _error = null;
    notifyListeners();

    try {
      final futures = await Future.wait([
        _repository.getMonthlySummaries(),
        _repository.getExpenseBreakdownByCategory(month: _selectedMonth),
        _repository.getTrendData(),
      ]);

      _monthlySummaries = futures[0] as List<MonthlySummary>;
      _expenseBreakdown = futures[1] as List<CategoryBreakdown>;
      _trendData = futures[2] as List<TrendDataPoint>;
    } catch (e) {
      _error = 'Gagal memuat laporan: $e';
    } finally {
      _isLoading = false;
      notifyListeners();
    }
  }

  /// Ganti bulan yang dipilih (untuk breakdown kategori)
  void changeMonth(DateTime month) {
    _selectedMonth = DateTime(month.year, month.month, 1);
    _loadBreakdownForMonth();
  }

  Future<void> _loadBreakdownForMonth() async {
    try {
      _expenseBreakdown = await _repository.getExpenseBreakdownByCategory(month: _selectedMonth);
      notifyListeners();
    } catch (e) {
      _error = 'Gagal memuat breakdown: $e';
      notifyListeners();
    }
  }
}
```

Daftarkan di `main.dart` (di `MultiProvider`):

```dart
// lib/main.dart
// ... existing imports ...
import 'features/reports/providers/report_provider.dart';

void main() {
  runApp(
    MultiProvider(
      providers: [
        // ... existing providers ...
        ChangeNotifierProvider(create: (_) => ReportProvider(TransactionRepository(AppDatabase()))),
      ],
      child: const FinanceTrackerApp(),
    ),
  );
}
```

---

## 5. Chart Widgets — Reusable Components

Buat folder `lib/features/reports/widgets/charts/` dengan 3 file:

### 5.1 Line Chart — Tren 6 Bulan

```dart
// lib/features/reports/widgets/charts/trend_line_chart.dart
import 'package:flutter/material.dart';
import 'package:fl_chart/fl_chart.dart';
import '../../../models/report_models.dart';

class TrendLineChart extends StatelessWidget {
  final List<TrendDataPoint> data;
  final double height;

  const TrendLineChart({
    super.key,
    required this.data,
    this.height = 220,
  });

  @override
  Widget build(BuildContext context) {
    if (data.isEmpty) {
      return SizedBox(
        height: height,
        child: const Center(child: Text('Belum ada data transaksi')),
      );
    }

    final spotsIncome = data.asMap().entries.map((e) {
      return FlSpot(e.key.toDouble(), e.value.income);
    }).toList();

    final spotsExpense = data.asMap().entries.map((e) {
      return FlSpot(e.key.toDouble(), e.value.expense);
    }).toList();

    final maxY = data
        .map((d) => d.income > d.expense ? d.income : d.expense)
        .reduce((a, b) => a > b ? a : b);

    return SizedBox(
      height: height,
      child: LineChart(
        LineChartData(
          minX: 0,
          maxX: (data.length - 1).toDouble(),
          minY: 0,
          maxY: maxY * 1.2,
          gridData: FlGridData(
            show: true,
            drawVerticalLine: false,
            horizontalInterval: maxY / 4,
            getDrawingHorizontalLine: (value) => FlLine(
              color: Colors.grey.shade300,
              strokeWidth: 0.5,
              dashArray: [5, 5],
            ),
          ),
          titlesData: FlTitlesData(
            leftTitles: AxisTitles(
              sideTitles: SideTitles(
                showTitles: true,
                reservedSize: 50,
                interval: maxY / 4,
                getTitlesWidget: (value, meta) {
                  return Text(
                    NumberFormat.compactCurrency(locale: 'id_ID', symbol: 'Rp ', decimalDigits: 0).format(value),
                    style: const TextStyle(fontSize: 10, color: Colors.grey),
                  );
                },
              ),
            ),
            bottomTitles: AxisTitles(
              sideTitles: SideTitles(
                showTitles: true,
                reservedSize: 30,
                getTitlesWidget: (value, meta) {
                  final index = value.toInt();
                  if (index < 0 || index >= data.length) return const Text('');
                  return Padding(
                    padding: const EdgeInsets.only(top: 8),
                    child: Text(
                      data[index].monthLabel,
                      style: const TextStyle(fontSize: 11, fontWeight: FontWeight.w500),
                    ),
                  );
                },
              ),
            ),
            rightTitles: const AxisTitles(sideTitles: SideTitles(showTitles: false)),
            topTitles: const AxisTitles(sideTitles: SideTitles(showTitles: false)),
          ),
          borderData: FlBorderData(show: false),
          lineBarsData: [
            // Income line
            LineChartBarData(
              spots: spotsIncome,
              isCurved: true,
              color: Colors.green.shade600,
              barWidth: 3,
              dotData: FlDotData(show: true, getDotPainter: (spot, percent, barData, index) {
                return FlDotCirclePainter(
                  radius: 4,
                  color: Colors.green.shade600,
                  strokeWidth: 2,
                  strokeColor: Colors.white,
                );
              }),
              belowBarData: BarAreaData(
                show: true,
                color: Colors.green.shade600.withOpacity(0.1),
              ),
            ),
            // Expense line
            LineChartBarData(
              spots: spotsExpense,
              isCurved: true,
              color: Colors.red.shade600,
              barWidth: 3,
              dotData: FlDotData(show: true, getDotPainter: (spot, percent, barData, index) {
                return FlDotCirclePainter(
                  radius: 4,
                  color: Colors.red.shade600,
                  strokeWidth: 2,
                  strokeColor: Colors.white,
                );
              }),
              belowBarData: BarAreaData(
                show: true,
                color: Colors.red.shade600.withOpacity(0.1),
              ),
            ),
          ],
          lineTouchData: LineTouchData(
            touchTooltipData: LineTouchTooltipData(
              tooltipBgColor: Colors.grey.shade900,
              getTooltipItems: (touchedSpots) {
                return touchedSpots.map((spot) {
                  final index = spot.spotIndex;
                  final point = data[index];
                  final isIncome = spot.barIndex == 0;
                  return LineTooltipItem(
                    '${isIncome ? 'Pemasukan' : 'Pengeluaran'}\n${NumberFormat.currency(locale: 'id_ID', symbol: 'Rp ', decimalDigits: 0).format(isIncome ? point.income : point.expense)}',
                    TextStyle(color: isIncome ? Colors.green.shade300 : Colors.red.shade300, fontSize: 12),
                  );
                }).toList();
              },
            ),
          ),
        ),
      ),
    );
  }
}
```

### 5.2 Pie Chart — Breakdown Kategori

```dart
// lib/features/reports/widgets/charts/category_pie_chart.dart
import 'package:flutter/material.dart';
import 'package:fl_chart/fl_chart.dart';
import '../../../models/report_models.dart';

class CategoryPieChart extends StatelessWidget {
  final List<CategoryBreakdown> data;
  final double size;

  const CategoryPieChart({
    super.key,
    required this.data,
    this.size = 200,
  });

  @override
  Widget build(BuildContext context) {
    if (data.isEmpty) {
      return SizedBox(
        height: size,
        child: const Center(child: Text('Tidak ada pengeluaran bulan ini')),
      );
    }

    // Ambil top 5, sisanya gabung jadi "Lainnya"
    final top5 = data.take(5).toList();
    double othersAmount = 0;
    if (data.length > 5) {
      othersAmount = data.skip(5).fold(0, (sum, d) => sum + d.totalAmount);
    }
    final displayData = [...top5];
    if (othersAmount > 0) {
      displayData.add(CategoryBreakdown(
        categoryId: 'others',
        categoryName: 'Lainnya',
        categoryIcon: 'more_horiz',
        categoryColor: Colors.grey.value,
        totalAmount: othersAmount,
        transactionCount: data.skip(5).fold(0, (sum, d) => sum + d.transactionCount),
        percentage: (othersAmount / data.fold(0, (sum, d) => sum + d.totalAmount)) * 100,
      ));
    }

    final sections = displayData.asMap().entries.map((entry) {
      final index = entry.key;
      final item = entry.value;
      final colors = [
        Colors.blue, Colors.orange, Colors.purple, Colors.teal, Colors.pink, Colors.grey
      ];
      return PieChartSectionData(
        value: item.totalAmount,
        title: '${item.percentage.toStringAsFixed(1)}%',
        color: Color(item.categoryColor).withOpacity(0.85),
        radius: size * 0.35,
        titleStyle: const TextStyle(fontSize: 11, fontWeight: FontWeight.bold, color: Colors.white),
        badgeWidget: _BadgeIcon(icon: item.categoryIcon, color: Color(item.categoryColor)),
        badgePositionPercentageOffset: 1.15,
      );
    }).toList();

    return SizedBox(
      height: size,
      child: Stack(
        alignment: Alignment.center,
        children: [
          PieChart(
            PieChartData(
              sections: sections,
              centerSpaceRadius: size * 0.25,
              sectionsSpace: 2,
              pieTouchData: PieTouchData(
                touchCallback: (event, response) {},
              ),
            ),
          ),
          // Center text: total expense
          Column(
            mainAxisSize: MainAxisSize.min,
            children: [
              const Text('Total', style: TextStyle(fontSize: 11, color: Colors.grey)),
              Text(
                NumberFormat.currency(locale: 'id_ID', symbol: 'Rp ', decimalDigits: 0)
                    .format(data.fold(0, (sum, d) => sum + d.totalAmount)),
                style: const TextStyle(fontSize: 16, fontWeight: FontWeight.bold),
              ),
            ],
          ),
        ],
      ),
    );
  }
}

class _BadgeIcon extends StatelessWidget {
  final String icon;
  final Color color;

  const _BadgeIcon({required this.icon, required this.color});

  @override
  Widget build(BuildContext context) {
    return Container(
      padding: const EdgeInsets.all(6),
      decoration: BoxDecoration(
        color: Colors.white,
        shape: BoxShape.circle,
        boxShadow: [BoxShadow(color: Colors.black.withOpacity(0.1), blurRadius: 4)],
      ),
      child: Icon(_getIconData(icon), color: color, size: 16),
    );
  }

  IconData _getIconData(String name) {
    switch (name) {
      case 'restaurant': return Icons.restaurant;
      case 'directions_bus': return Icons.directions_bus;
      case 'shopping_cart': return Icons.shopping_cart;
      case 'movie': return Icons.movie;
      case 'local_hospital': return Icons.local_hospital;
      case 'school': return Icons.school;
      case 'fitness_center': return Icons.fitness_center;
      case 'home': return Icons.home;
      case 'more_horiz': return Icons.more_horiz;
      default: return Icons.category;
    }
  }
}
```

### 5.3 Bar Chart — Ringkasan Bulanan (Income vs Expense)

```dart
// lib/features/reports/widgets/charts/monthly_bar_chart.dart
import 'package:flutter/material.dart';
import 'package:fl_chart/fl_chart.dart'
import '../../../models/report_models.dart';

class MonthlyBarChart extends StatelessWidget {
  final List<MonthlySummary> data;
  final double height;

  const MonthlyBarChart({
    super.key,
    required this.data,
    this.height = 200,
  });

  @override
  Widget build(BuildContext context) {
    if (data.isEmpty) {
      return SizedBox(
        height: height,
        child: const Center(child: Text('Belum ada data bulanan')),
      );
    }

    final maxY = data
        .map((d) => d.totalIncome > d.totalExpense ? d.totalIncome : d.totalExpense)
        .reduce((a, b) => a > b ? a : b);

    final barGroups = data.asMap().entries.map((entry) {
      final index = entry.key;
      final item = entry.value;
      return BarChartGroupData(
        x: index,
        barRods: [
          BarChartRodData(
            toY: item.totalIncome,
            color: Colors.green.shade600,
            width: 16,
            borderRadius: const BorderRadius.vertical(top: Radius.circular(4)),
          ),
          BarChartRodData(
            toY: item.totalExpense,
            color: Colors.red.shade600,
            width: 16,
            borderRadius: const BorderRadius.vertical(top: Radius.circular(4)),
          ),
        ],
        barsSpace: 4,
      );
    }).toList();

    return SizedBox(
      height: height,
      child: BarChart(
        BarChartData(
          maxY: maxY * 1.3,
          minY: 0,
          groupsSpace: 24,
          barGroups: barGroups,
          gridData: FlGridData(
            show: true,
            drawVerticalLine: false,
            horizontalInterval: maxY / 4,
            getDrawingHorizontalLine: (value) => FlLine(
              color: Colors.grey.shade300,
              strokeWidth: 0.5,
              dashArray: [5, 5],
            ),
          ),
          titlesData: FlTitlesData(
            leftTitles: AxisTitles(
              sideTitles: SideTitles(
                showTitles: true,
                reservedSize: 50,
                interval: maxY / 4,
                getTitlesWidget: (value, meta) => Text(
                  NumberFormat.compactCurrency(locale: 'id_ID', symbol: 'Rp ', decimalDigits: 0).format(value),
                  style: const TextStyle(fontSize: 10, color: Colors.grey),
                ),
              ),
            ),
            bottomTitles: AxisTitles(
              sideTitles: SideTitles(
                showTitles: true,
                reservedSize: 30,
                getTitlesWidget: (value, meta) {
                  final index = value.toInt();
                  if (index < 0 || index >= data.length) return const Text('');
                  return Padding(
                    padding: const EdgeInsets.only(top: 8),
                    child: Text(
                      data[index].monthLabel,
                      style: const TextStyle(fontSize: 11, fontWeight: FontWeight.w500),
                    ),
                  );
                },
              ),
            ),
            rightTitles: const AxisTitles(sideTitles: SideTitles(showTitles: false)),
            topTitles: const AxisTitles(sideTitles: SideTitles(showTitles: false)),
          ),
          borderData: FlBorderData(show: false),
          barTouchData: BarTouchData(
            touchTooltipData: BarTouchTooltipData(
              tooltipBgColor: Colors.grey.shade900,
              getTooltipItem: (group, groupIndex, rod, rodIndex) {
                final item = data[groupIndex];
                final isIncome = rodIndex == 0;
                return BarTooltipItem(
                  '${isIncome ? 'Masuk' : 'Keluar'}\n${NumberFormat.currency(locale: 'id_ID', symbol: 'Rp ', decimalDigits: 0).format(isIncome ? item.totalIncome : item.totalExpense)}',
                  TextStyle(color: isIncome ? Colors.green.shade300 : Colors.red.shade300, fontSize: 11),
                );
              },
            ),
          ),
        ),
      ),
    );
  }
}
```

---

## 6. Halaman Laporan (Reports Page)

Sekarang gabungkan semuanya di `lib/features/reports/pages/reports_page.dart`.

```dart
// lib/features/reports/pages/reports_page.dart
import 'package:flutter/material.dart';
import 'package:intl/intl.dart';
import 'package:provider/provider.dart';
import '../providers/report_provider.dart';
import '../widgets/charts/trend_line_chart.dart';
import '../widgets/charts/category_pie_chart.dart';
import '../widgets/charts/monthly_bar_chart.dart';
import '../models/report_models.dart';

class ReportsPage extends StatefulWidget {
  const ReportsPage({super.key});

  @override
  State<ReportsPage> createState() => _ReportsPageState();
}

class _ReportsPageState extends State<ReportsPage> with SingleTickerProviderStateMixin {
  late TabController _tabController;

  @override
  void initState() {
    super.initState();
    _tabController = TabController(length: 3, vsync: this);
    WidgetsBinding.instance.addPostFrameCallback((_) {
      context.read<ReportProvider>().loadReports();
    });
  }

  @override
  void dispose() {
    _tabController.dispose();
    super.dispose();
  }

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(
        title: const Text('Laporan Keuangan'),
        bottom: TabBar(
          controller: _tabController,
          tabs: const [
            Tab(text: 'Ringkasan', icon: Icon(Icons.dashboard)),
            Tab(text: 'Kategori', icon: Icon(Icons.pie_chart)),
            Tab(text: 'Tren', icon: Icon(Icons.show_chart)),
          ],
        ),
      ),
      body: Consumer<ReportProvider>(
        builder: (context, provider, _) {
          if (provider.isLoading) {
            return const Center(child: CircularProgressIndicator());
          }
          if (provider.error != null) {
            return Center(
              child: Column(
                mainAxisSize: MainAxisSize.min,
                children: [
                  Text(provider.error!, style: const TextStyle(color: Colors.red)),
                  const SizedBox(height: 16),
                  ElevatedButton(
                    onPressed: () => provider.loadReports(),
                    child: const Text('Coba Lagi'),
                  ),
                ],
              ),
            );
          }

          return TabBarView(
            controller: _tabController,
            children: [
              _buildSummaryTab(provider),
              _buildCategoryTab(provider),
              _buildTrendTab(provider),
            ],
          );
        },
      ),
    );
  }

  /// Tab 1: Ringkasan Bulanan + Bar Chart
  Widget _buildSummaryTab(ReportProvider provider) {
    final current = provider.currentMonthSummary;
    final summaries = provider.monthlySummaries;

    return SingleChildScrollView(
      padding: const EdgeInsets.all(16),
      child: Column(
        crossAxisAlignment: CrossAxisAlignment.start,
        children: [
          // Current Month Cards
          if (current != null) ...[
            Row(
              children: [
                Expanded(child: _SummaryCard(title: 'Pemasukan', value: current.incomeLabel, color: Colors.green, icon: Icons.arrow_downward)),
                const SizedBox(width: 12),
                Expanded(child: _SummaryCard(title: 'Pengeluaran', value: current.expenseLabel, color: Colors.red, icon: Icons.arrow_upward)),
              ],
            ),
            const SizedBox(height: 12),
            _SummaryCard(
              title: 'Saldo Bulan Ini',
              value: current.balanceLabel,
              color: current.isPositive ? Colors.green : Colors.red,
              icon: current.isPositive ? Icons.trending_up : Icons.trending_down,
              fullWidth: true,
            ),
            const SizedBox(height: 24),
          ],

          // Monthly Bar Chart
          Text('Ringkasan 6 Bulan Terakhir', style: Theme.of(context).textTheme.titleLarge),
          const SizedBox(height: 12),
          MonthlyBarChart(data: summaries),
          const SizedBox(height: 24),

          // Legend
          Row(
            mainAxisAlignment: MainAxisAlignment.center,
            children: [
              _LegendItem(color: Colors.green, label: 'Pemasukan'),
              const SizedBox(width: 24),
              _LegendItem(color: Colors.red, label: 'Pengeluaran'),
            ],
          ),
        ],
      ),
    );
  }

  /// Tab 2: Breakdown Kategori (Pie Chart + List)
  Widget _buildCategoryTab(ReportProvider provider) {
    final breakdown = provider.expenseBreakdown;
    final currentMonth = provider.selectedMonth;

    return SingleChildScrollView(
      padding: const EdgeInsets.all(16),
      child: Column(
        crossAxisAlignment: CrossAxisAlignment.start,
        children: [
          // Month Selector
          Row(
            mainAxisAlignment: MainAxisAlignment.spaceBetween,
            children: [
              Text('Pengeluaran per Kategori', style: Theme.of(context).textTheme.titleLarge),
              TextButton.icon(
                onPressed: () => _pickMonth(context, provider),
                icon: const Icon(Icons.calendar_month, size: 18),
                label: Text(DateFormat('MMMM yyyy', 'id_ID').format(currentMonth)),
              ),
            ],
          ),
          const SizedBox(height: 8),

          // Pie Chart
          Center(child: CategoryPieChart(data: breakdown, size: 240)),
          const SizedBox(height: 24),

          // List Detail
          Text('Detail Kategori', style: Theme.of(context).textTheme.titleMedium),
          const SizedBox(height: 8),
          ...breakdown.map((item) => _CategoryListTile(item: item)).toList(),
          if (breakdown.isEmpty)
            const Center(
              child: Padding(
                padding: EdgeInsets.all(32),
                child: Text('Belum ada pengeluaran bulan ini', style: TextStyle(color: Colors.grey)),
              ),
            ),
        ],
      ),
    );
  }

  /// Tab 3: Tren 6 Bulan (Line Chart)
  Widget _buildTrendTab(ReportProvider provider) {
    final trend = provider.trendData;

    return SingleChildScrollView(
      padding: const EdgeInsets.all(16),
      child: Column(
        crossAxisAlignment: CrossAxisAlignment.start,
        children: [
          Text('Tren Pemasukan vs Pengeluaran', style: Theme.of(context).textTheme.titleLarge),
          const SizedBox(height: 8),
          Text('6 bulan terakhir', style: Theme.of(context).textTheme.bodyMedium?.copyWith(color: Colors.grey)),
          const SizedBox(height: 16),
          TrendLineChart(data: trend),
          const SizedBox(height: 24),
          Row(
            mainAxisAlignment: MainAxisAlignment.center,
            children: [
              _LegendItem(color: Colors.green, label: 'Pemasukan'),
              const SizedBox(width: 24),
              _LegendItem(color: Colors.red, label: 'Pengeluaran'),
            ],
          ),
          const SizedBox(height: 16),
          // Insight sederhana
          if (trend.length >= 2) _buildInsightCard(trend),
        ],
      ),
    );
  }

  Widget _buildInsightCard(List<TrendDataPoint> trend) {
    final last = trend.last;
    final prev = trend[trend.length - 2];
    final incomeChange = last.income - prev.income;
    final expenseChange = last.expense - prev.expense;

    return Card(
      color: Colors.blue.shade50,
      child: Padding(
        padding: const EdgeInsets.all(16),
        child: Column(
          crossAxisAlignment: CrossAxisAlignment.start,
          children: [
            Row(
              children: [
                Icon(Icons.lightbulb_outline, color: Colors.blue.shade700),
                const SizedBox(width: 8),
                Text('Insight Bulan Ini', style: TextStyle(fontWeight: FontWeight.bold, color: Colors.blue.shade700)),
              ],
            ),
            const SizedBox(height: 12),
            _InsightRow(
              label: 'Pemasukan',
              change: incomeChange,
              isPositive: incomeChange >= 0,
            ),
            _InsightRow(
              label: 'Pengeluaran',
              change: expenseChange,
              isPositive: expenseChange <= 0, // expense turun = bagus
            ),
            _InsightRow(
              label: 'Saldo',
              change: incomeChange - expenseChange,
              isPositive: (incomeChange - expenseChange) >= 0,
            ),
          ],
        ),
      ),
    );
  }

  void _pickMonth(BuildContext context, ReportProvider provider) async {
    final picked = await showDatePicker(
      context: context,
      initialDate: provider.selectedMonth,
      firstDate: DateTime(2020),
      lastDate: DateTime.now(),
      helpText: 'Pilih Bulan',
      initialDatePickerMode: DatePickerMode.year,
    );
    if (picked != null) {
      provider.changeMonth(picked);
    }
  }
}

// --- Helper Widgets ---

class _SummaryCard extends StatelessWidget {
  final String title;
  final String value;
  final Color color;
  final IconData icon;
  final bool fullWidth;

  const _SummaryCard({
    required this.title,
    required this.value,
    required this.color,
    required this.icon,
    this.fullWidth = false,
  });

  @override
  Widget build(BuildContext context) {
    return Container(
      width: fullWidth ? double.infinity : null,
      padding: const EdgeInsets.all(16),
      decoration: BoxDecoration(
        color: color.withOpacity(0.1),
        borderRadius: BorderRadius.circular(16),
        border: Border.all(color: color.withOpacity(0.3)),
      ),
      child: Column(
        crossAxisAlignment: CrossAxisAlignment.start,
        children: [
          Row(
            children: [
              Icon(icon, color: color, size: 20),
              const SizedBox(width: 8),
              Text(title, style: TextStyle(color: color, fontWeight: FontWeight.w500)),
            ],
          ),
          const SizedBox(height: 8),
          Text(value, style: TextStyle(fontSize: 20, fontWeight: FontWeight.bold, color: color)),
        ],
      ),
    );
  }
}

class _LegendItem extends StatelessWidget {
  final Color color;
  final String label;

  const _LegendItem({required this.color, required this.label});

  @override
  Widget build(BuildContext context) {
    return Row(
      mainAxisSize: MainAxisSize.min,
      children: [
        Container(width: 12, height: 12, decoration: BoxDecoration(color: color, shape: BoxShape.circle)),
        const SizedBox(width: 6),
        Text(label, style: const TextStyle(fontSize: 12, fontWeight: FontWeight.w500)),
      ],
    );
  }
}

class _CategoryListTile extends StatelessWidget {
  final CategoryBreakdown item;

  const _CategoryListTile({required this.item});

  @override
  Widget build(BuildContext context) {
    return ListTile(
      leading: CircleAvatar(
        backgroundColor: Color(item.categoryColor).withOpacity(0.2),
        child: Icon(_getIcon(item.categoryIcon), color: Color(item.categoryColor)),
      ),
      title: Text(item.categoryName),
      subtitle: Text('${item.transactionCount} transaksi • ${item.percentage.toStringAsFixed(1)}%'),
      trailing: Text(item.amountLabel, style: const TextStyle(fontWeight: FontWeight.bold, color: Colors.red)),
    );
  }

  IconData _getIcon(String name) {
    switch (name) {
      case 'restaurant': return Icons.restaurant;
      case 'directions_bus': return Icons.directions_bus;
      case 'shopping_cart': return Icons.shopping_cart;
      case 'movie': return Icons.movie;
      case 'local_hospital': return Icons.local_hospital;
      case 'school': return Icons.school;
      case 'fitness_center': return Icons.fitness_center;
      case 'home': return Icons.home;
      default: return Icons.category;
    }
  }
}

class _InsightRow extends StatelessWidget {
  final String label;
  final double change;
  final bool isPositive;

  const _InsightRow({required this.label, required this.change, required this.isPositive});

  @override
  Widget build(BuildContext context) {
    final fmt = NumberFormat.currency(locale: 'id_ID', symbol: 'Rp ', decimalDigits: 0);
    return Padding(
      padding: const EdgeInsets.symmetric(vertical: 4),
      child: Row(
        mainAxisAlignment: MainAxisAlignment.spaceBetween,
        children: [
          Text(label, style: const TextStyle(fontSize: 13)),
          Row(
            children: [
              Icon(isPositive ? Icons.arrow_upward : Icons.arrow_downward,
                  color: isPositive ? Colors.green : Colors.red, size: 16),
              const SizedBox(width: 4),
              Text(
                '${isPositive ? '+' : ''}${fmt.format(change.abs())}',
                style: TextStyle(fontSize: 13, fontWeight: FontWeight.w600, color: isPositive ? Colors.green : Colors.red),
              ),
            ],
          ),
        ],
      ),
    );
  }
}
```

---

## 7. Integrasi ke Navigation (Bottom Nav)

Tambah tab "Laporan" di `MainNavigation` (`lib/features/main/pages/main_navigation.dart`):

```dart
// lib/features/main/pages/main_navigation.dart
// ... existing imports ...
import 'package:finance_tracker/features/reports/pages/reports_page.dart';

class MainNavigation extends StatefulWidget {
  // ...
}

class _MainNavigationState extends State<MainNavigation> {
  int _currentIndex = 0;

  final List<Widget> _pages = [
    const DashboardPage(),      // index 0
    const TransactionsPage(),   // index 1
    const ReportsPage(),        // index 2 ← BARU
    const SettingsPage(),       // index 3
  ];

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      body: _pages[_currentIndex],
      bottomNavigationBar: NavigationBar(
        selectedIndex: _currentIndex,
        onDestinationSelected: (i) => setState(() => _currentIndex = i),
        destinations: const [
          NavigationDestination(icon: Icon(Icons.dashboard), label: 'Dashboard'),
          NavigationDestination(icon: Icon(Icons.receipt_long), label: 'Transaksi'),
          NavigationDestination(icon: Icon(Icons.analytics), label: 'Laporan'), // ← BARU
          NavigationDestination(icon: Icon(Icons.settings), label: 'Pengaturan'),
        ],
      ),
    );
  }
}
```

---

## 8. Demo & Testing

Jalankan app:

```bash
flutter run
```

**Flow test manual:**
1. Buka tab **Transaksi** → tambah beberapa pemasukan & pengeluaran bulan ini & bulan lalu.
2. Buka tab **Laporan** → lihat 3 tab:
   - **Ringkasan**: Card saldo + bar chart 6 bulan.
   - **Kategori**: Pie chart breakdown + list detail. Bisa ganti bulan via kalender.
   - **Tren**: Line chart income vs expense + insight otomatis.

---

## 9. Tips Performa & Best Practice

| Tips | Penjelasan |
|------|------------|
| **Index DB** | Tambah index di kolom `date` & `type` di tabel `transactions` biar query agregat cepat. |
| **Cache Provider** | `ReportProvider` sudah cache data — cuma reload kalau user ganti bulan atau pull-to-refresh. |
| **Limit Data** | Query default 6 bulan. Ubah parameter `months` kalau mau lebih panjang. |
| **Empty State** | Semua chart handle empty state dengan pesan ramah. |
| **Responsive** | Chart pakai `SizedBox` height fixed; bisa bungkus `LayoutBuilder` kalau mau adaptive. |

---

## 10. What's Next? (Part 4)

Di **Flutter #82** (Finance Tracker Part 4) kita bakal bahas:
- 📤 **Export PDF/CSV** laporan bulanan.
- 🔔 **Budget Alert** — notifikasi kalau pengeluaran melebihi batas per kategori.
- 🎨 **Custom Theme** — dark mode + accent color per user.
- 🔐 **Biometric Lock** — lokal auth pakai `local_auth`.

---

## Kode Lengkap & Repo

Kode lengkap seri Finance Tracker (Part 1–3) ada di:
👉 **https://github.com/ahsai001/finance-tracker-flutter**

Clone & jalankan:
```bash
git clone https://github.com/ahsai001/finance-tracker-flutter.git
cd finance-tracker-flutter
flutter pub get
flutter run
```

---

## Kesimpulan

Hari ini kita belajar:
1. **Aggregasi SQL** pakai Drift `customSelect` buat summary, breakdown, dan trend.
2. **fl_chart** — bikin LineChart, PieChart, BarChart yang interaktif & cantik.
3. **Provider pattern** untuk state management laporan (load once, cache, refresh on demand).
4. **TabBarView** + **DatePicker** buat UX pilih bulan yang smooth.
5. **Insight otomatis** sederhana dari perbandingan bulan lalu vs sekarang.

Visualisasi data bikin user *aware* pola belanja — ini fitur *killer* buat apps keuangan pribadi.

> **Tantangan**: Coba tambahin **budget per kategori** (set limit bulanan) + progress bar di halaman Kategori. Share ke sosmed & tag **@ahsai001** kalau berhasil! 🚀

---

**Artikel Selanjutnya**: Flutter #82 — Finance Tracker Part 4: Export, Budget Alert & Biometric Lock.