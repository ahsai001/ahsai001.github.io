---
layout: post
title: "Flutter #82: Finance Tracker Part 4 - Export Data & Backup"
date: 2026-12-03 07:00:00 +0700
categories: [flutter]
tags: [flutter, dart, tutorial, indonesia]
---

Selamat datang di bagian terakhir dari seri **Finance Tracker**! Di artikel sebelumnya kita sudah membangun fitur laporan dan chart yang powerful. Hari ini kita akan melengkapi aplikasi dengan fitur **Export Data** (CSV, Excel, PDF) dan **Backup/Restore** database agar data keuangan kamu selalu aman dan portabel.

---

## Kenapa Export & Backup Penting?

Bayangkan sudah 6 bulan mencatat setiap pengeluaran, tiba-tiba HP rusak atau aplikasi error. Tanpa backup, semua data hilang. Fitur export juga berguna untuk:
- **Analisis eksternal** — buka di Excel/Google Sheets untuk pivot table lanjutan
- **Arsip bulanan/tahunan** — simpan file terpisah per periode
- **Migrasi** — pindah ke aplikasi lain atau device baru
- **Audit pribadi** — kirim ke akuntan/partner keuangan

---

## Dependencies Baru

Tambahkan ke `pubspec.yaml`:

```yaml
dependencies:
  # ... existing deps
  path_provider: ^2.1.2
  share_plus: ^7.2.2
  csv: ^6.0.0
  pdf: ^3.10.7
  printing: ^5.11.0
  open_filex: ^4.4.0
  permission_handler: ^11.0.1
  archive: ^3.6.6
```

Jalankan `flutter pub get`.

---

## 1. Export ke CSV (Palring Mudah & Universal)

CSV bisa dibuka Excel, Google Sheets, Numbers, bahkan Notepad.

```dart
// lib/services/export_service.dart
import 'dart:io';
import 'package:csv/csv.dart';
import 'package:path_provider/path_provider.dart';
import 'package:share_plus/share_plus.dart';
import 'package:open_filex/open_filex.dart';
import '../models/transaction.dart';
import '../models/category.dart';

class ExportService {
  static Future<File> exportTransactionsToCsv({
    required List<Transaction> transactions,
    required List<Category> categories,
    String? startDate,
    String? endDate,
  }) async {
    final directory = await getApplicationDocumentsDirectory();
    final fileName = 'finance_export_${DateTime.now().toIso8601String().split('T').first}.csv';
    final file = File('${directory.path}/$fileName');

    final catMap = {for (var c in categories) c.id: c};

    final rows = <List<dynamic>>[
      ['Tanggal', 'Tipe', 'Kategori', 'Jumlah', 'Catatan'],
      ...transactions.map((t) => [
        t.date.toIso8601String().split('T').first,
        t.type == TransactionType.income ? 'Pemasukan' : 'Pengeluaran',
        catMap[t.categoryId]?.name ?? 'Tidak diketahui',
        t.amount,
        t.note ?? '',
      ]),
    ];

    final csvString = const ListToCsvConverter().convert(rows);
    await file.writeAsString(csvString, encoding: utf8);
    return file;
  }

  static Future<void> shareFile(File file, {String subject = 'Export Data Keuangan'}) async {
    await Share.shareXFiles([XFile(file.path)], subject: subject);
  }

  static Future<void> openFile(File file) async {
    await OpenFilex.open(file.path);
  }
}
```

**Pemakaian di UI:**

```dart
// lib/screens/export_screen.dart
ElevatedButton.icon(
  icon: Icon(Icons.table_chart),
  label: Text('Export CSV'),
  onPressed: () async {
    final transactions = ref.read(transactionProvider).where((t) => 
      t.date.isAfter(startDate) && t.date.isBefore(endDate)).toList();
    final categories = ref.read(categoryProvider);
    
    final file = await ExportService.exportTransactionsToCsv(
      transactions: transactions,
      categories: categories,
    );
    
    if (mounted) {
      await ExportService.shareFile(file);
      ScaffoldMessenger.of(context).showSnackBar(
        SnackBar(content: Text('CSV disimpan di ${file.path}')),
      );
    }
  },
)
```

---

## 2. Export ke Excel (.xlsx) dengan Package `archive`

Excel native support formatting, multiple sheet, dan formula.

```dart
// lib/services/excel_export_service.dart
import 'dart:io';
import 'dart:typed_data';
import 'package:archive/archive.dart';
import 'package:path_provider/path_provider.dart';
import '../models/transaction.dart';
import '../models/category.dart';

class ExcelExportService {
  static Future<File> exportToExcel({
    required List<Transaction> transactions,
    required List<Category> categories,
    required Map<String, double> summary,
  }) async {
    final directory = await getApplicationDocumentsDirectory();
    final fileName = 'finance_report_${DateTime.now().toIso8601String().split('T').first}.xlsx';
    final file = File('${directory.path}/$fileName');

    // Simple XLSX = ZIP containing XML files
    // Kita buat minimal: [Content_Types].xml, _rels/.rels, xl/workbook.xml, xl/worksheets/sheet1.xml
    
    final archive = Archive();
    
    // 1. [Content_Types].xml
    archive.addFile(ArchiveFile(
      '[Content_Types].xml',
      _contentTypesXml.length,
      Uint8List.fromList(_contentTypesXml.codeUnits),
    ));
    
    // 2. _rels/.rels
    archive.addFile(ArchiveFile(
      '_rels/.rels',
      _relsXml.length,
      Uint8List.fromList(_relsXml.codeUnits),
    ));
    
    // 3. xl/workbook.xml
    archive.addFile(ArchiveFile(
      'xl/workbook.xml',
      _workbookXml.length,
      Uint8List.fromList(_workbookXml.codeUnits),
    ));
    
    // 4. xl/worksheets/sheet1.xml (Transaksi)
    final sheet1Xml = _generateSheet1Xml(transactions, categories);
    archive.addFile(ArchiveFile(
      'xl/worksheets/sheet1.xml',
      sheet1Xml.length,
      Uint8List.fromList(sheet1Xml.codeUnits),
    ));
    
    // 5. xl/worksheets/sheet2.xml (Ringkasan)
    final sheet2Xml = _generateSheet2Xml(summary);
    archive.addFile(ArchiveFile(
      'xl/worksheets/sheet2.xml',
      sheet2Xml.length,
      Uint8List.fromList(sheet2Xml.codeUnits),
    ));
    
    // 6. xl/styles.xml (basic formatting)
    archive.addFile(ArchiveFile(
      'xl/styles.xml',
      _stylesXml.length,
      Uint8List.fromList(_stylesXml.codeUnits),
    ));

    final zipEncoder = ZipEncoder();
    final bytes = zipEncoder.encode(archive);
    await file.writeAsBytes(bytes!);
    return file;
  }

  static String _generateSheet1Xml(List<Transaction> txns, List<Category> cats) {
    final catMap = {for (var c in cats) c.id: c.name};
    final rows = StringBuffer();
    
    rows.write('<row><c t="s"><v>0</v></c><c t="s"><v>1</v></c><c t="s"><v>2</v></c><c t="s"><v>3</v></c><c t="s"><v>4</v></c></row>');
    // Shared strings: Tanggal, Tipe, Kategori, Jumlah, Catatan
    
    for (final t in txns) {
      final catName = catMap[t.categoryId] ?? '';
      rows.write('<row>');
      rows.write('<c t="s"><v>${_addSharedString(t.date.toIso8601String().split('T').first)}</v></c>');
      rows.write('<c t="s"><v>${_addSharedString(t.type == TransactionType.income ? 'Pemasukan' : 'Pengeluaran')}</v></c>');
      rows.write('<c t="s"><v>${_addSharedString(catName)}</v></c>');
      rows.write('<c t="n"><v>${t.amount}</v></c>');
      rows.write('<c t="s"><v>${_addSharedString(t.note ?? '')}</v></c>');
      rows.write('</row>');
    }
    
    return '''
<?xml version="1.0" encoding="UTF-8"?>
<worksheet xmlns="http://schemas.openxmlformats.org/spreadsheetml/2006/main">
  <sheetData>${rows.toString()}</sheetData>
</worksheet>''';
  }

  static String _generateSheet2Xml(Map<String, double> summary) {
    return '''
<?xml version="1.0" encoding="UTF-8"?>
<worksheet xmlns="http://schemas.openxmlformats.org/spreadsheetml/2006/main">
  <sheetData>
    <row><c t="s"><v>0</v></c><c t="n"><v>${summary['income'] ?? 0}</v></c></row>
    <row><c t="s"><v>1</v></c><c t="n"><v>${summary['expense'] ?? 0}</v></c></row>
    <row><c t="s"><v>2</v></c><c t="n"><v>${(summary['income'] ?? 0) - (summary['expense'] ?? 0)}</v></c></row>
  </sheetData>
</worksheet>''';
  }

  // XML templates (simplified)
  static const _contentTypesXml = '''<?xml version="1.0" encoding="UTF-8"?>
<Types xmlns="http://schemas.openxmlformats.org/package/2006/content-types">
  <Default Extension="rels" ContentType="application/vnd.openxmlformats-package.relationships+xml"/>
  <Default Extension="xml" ContentType="application/xml"/>
  <Override PartName="/xl/workbook.xml" ContentType="application/vnd.openxmlformats-officedocument.spreadsheetml.sheet.main+xml"/>
  <Override PartName="/xl/worksheets/sheet1.xml" ContentType="application/vnd.openxmlformats-officedocument.spreadsheetml.worksheet+xml"/>
  <Override PartName="/xl/worksheets/sheet2.xml" ContentType="application/vnd.openxmlformats-officedocument.spreadsheetml.worksheet+xml"/>
  <Override PartName="/xl/styles.xml" ContentType="application/vnd.openxmlformats-officedocument.spreadsheetml.styles+xml"/>
</Types>''';

  static const _relsXml = '''<?xml version="1.0" encoding="UTF-8"?>
<Relationships xmlns="http://schemas.openxmlformats.org/package/2006/relationships">
  <Relationship Id="rId1" Type="http://schemas.openxmlformats.org/officeDocument/2006/relationships/officeDocument" Target="xl/workbook.xml"/>
</Relationships>''';

  static const _workbookXml = '''<?xml version="1.0" encoding="UTF-8"?>
<workbook xmlns="http://schemas.openxmlformats.org/spreadsheetml/2006/main" xmlns:r="http://schemas.openxmlformats.org/officeDocument/2006/relationships">
  <sheets>
    <sheet name="Transaksi" sheetId="1" r:id="rId1"/>
    <sheet name="Ringkasan" sheetId="2" r:id="rId2"/>
  </sheets>
</workbook>''';

  static const _stylesXml = '''<?xml version="1.0" encoding="UTF-8"?>
<styleSheet xmlns="http://schemas.openxmlformats.org/spreadsheetml/2006/main">
  <numFmts count="1"><numFmt formatCode="Rp #,##0" numFmtId="164"/></numFmts>
  <cellXfs count="2"><xf numFmtId="0" fontId="0" fillId="0" borderId="0"/><xf numFmtId="164" fontId="0" fillId="0" borderId="0" applyNumberFormat="1"/></cellXfs>
</styleSheet>''';

  static int _sharedStringIndex = 5; // 0-4 reserved for headers
  static final Map<String, int> _sharedStringCache = {};
  
  static int _addSharedString(String value) {
    if (_sharedStringCache.containsKey(value)) return _sharedStringCache[value]!;
    _sharedStringCache[value] = _sharedStringIndex++;
    return _sharedStringCache[value]!;
  }
}
```

> **Catatan**: Implementasi XLSX manual di atas untuk edukasi. Di production, pertimbangkan `excel` package atau `syncfusion_flutter_xlsio` yang lebih robust.

---

## 3. Export ke PDF (Laporan Cantik untuk Cetak)

Gunakan package `pdf` + `printing` untuk generate PDF dengan layout rapi.

```dart
// lib/services/pdf_export_service.dart
import 'package:pdf/pdf.dart';
import 'package:pdf/widgets.dart' as pw;
import 'package:printing/printing.dart';
import 'package:path_provider/path_provider.dart';
import 'dart:io';
import '../models/transaction.dart';
import '../models/category.dart';

class PdfExportService {
  static Future<File> generateReportPdf({
    required List<Transaction> transactions,
    required List<Category> categories,
    required Map<String, double> summary,
    required DateTimeRange dateRange,
  }) async {
    final pdf = pw.Document();
    final catMap = {for (var c in categories) c.id: c};
    final currencyFormat = NumberFormat.currency(locale: 'id_ID', symbol: 'Rp ', decimalDigits: 0);

    pdf.addPage(pw.MultiPage(
      pageFormat: PdfPageFormat.a4,
      margin: pw.EdgeInsets.all(24),
      header: (context) => _buildHeader(dateRange),
      footer: (context) => _buildFooter(context),
      build: (context) => [
        _buildSummaryCards(summary, currencyFormat),
        pw.SizedBox(height: 16),
        _buildTransactionTable(transactions, catMap, currencyFormat),
        pw.SizedBox(height: 24),
        _buildCategoryBreakdown(transactions, catMap, currencyFormat),
      ],
    ));

    final directory = await getApplicationDocumentsDirectory();
    final fileName = 'laporan_keuangan_${dateRange.start.toIso8601String().split('T').first}_${dateRange.end.toIso8601String().split('T').first}.pdf';
    final file = File('${directory.path}/$fileName');
    await file.writeAsBytes(await pdf.save());
    return file;
  }

  static pw.Widget _buildHeader(DateTimeRange range) {
    return pw.Container(
      padding: pw.EdgeInsets.only(bottom: 16),
      decoration: pw.BoxDecoration(border: pw.Border(bottom: pw.BorderSide(width: 1))),
      child: pw.Row(
        mainAxisAlignment: pw.MainAxisAlignment.spaceBetween,
        children: [
          pw.Column(
            crossAxisAlignment: pw.CrossAxisAlignment.start,
            children: [
              pw.Text('Laporan Keuangan Pribadi', style: pw.TextStyle(fontSize: 24, fontWeight: pw.FontWeight.bold)),
              pw.Text('Periode: ${_fmt(range.start)} - ${_fmt(range.end)}', style: pw.TextStyle(fontSize: 12, color: PdfColors.grey700)),
            ],
          ),
          pw.Text('Finance Tracker', style: pw.TextStyle(fontSize: 14, color: PdfColors.blue)),
        ],
      ),
    );
  }

  static pw.Widget _buildFooter(pw.Context context) {
    return pw.Container(
      alignment: pw.Alignment.centerRight,
      margin: pw.EdgeInsets.only(top: 16),
      child: pw.Text('Halaman ${context.pageNumber} dari ${context.pagesCount}', style: pw.TextStyle(fontSize: 10, color: PdfColors.grey600)),
    );
  }

  static pw.Widget _buildSummaryCards(Map<String, double> s, NumberFormat fmt) {
    return pw.Row(
      children: [
        _summaryCard('Total Pemasukan', fmt.format(s['income'] ?? 0), PdfColors.green),
        pw.SizedBox(width: 12),
        _summaryCard('Total Pengeluaran', fmt.format(s['expense'] ?? 0), PdfColors.red),
        pw.SizedBox(width: 12),
        _summaryCard('Saldo', fmt.format((s['income'] ?? 0) - (s['expense'] ?? 0)), PdfColors.blue),
      ],
    );
  }

  static pw.Widget _summaryCard(String label, String value, PdfColor color) {
    return pw.Expanded(
      child: pw.Container(
        padding: pw.EdgeInsets.all(12),
        decoration: pw.BoxDecoration(
          color: color.withOpacity(0.1),
          borderRadius: pw.BorderRadius.circular(8),
          border: pw.Border.all(color: color, width: 1),
        ),
        child: pw.Column(
          children: [
            pw.Text(label, style: pw.TextStyle(fontSize: 10, color: PdfColors.grey700)),
            pw.SizedBox(height: 4),
            pw.Text(value, style: pw.TextStyle(fontSize: 16, fontWeight: pw.FontWeight.bold, color: color)),
          ],
        ),
      ),
    );
  }

  static pw.Widget _buildTransactionTable(List<Transaction> txns, Map<int, Category> cats, NumberFormat fmt) {
    final headers = ['Tanggal', 'Tipe', 'Kategori', 'Jumlah', 'Catatan'];
    final data = txns.map((t) => [
      _fmt(t.date),
      t.type == TransactionType.income ? 'Masuk' : 'Keluar',
      cats[t.categoryId]?.name ?? '-',
      fmt.format(t.amount),
      t.note ?? '-',
    ]).toList();

    return pw.Table.fromTextArray(
      headers: headers,
      data: data,
      headerStyle: pw.TextStyle(fontWeight: pw.FontWeight.bold, fontSize: 9, color: PdfColors.white),
      headerDecoration: pw.BoxDecoration(color: PdfColors.blue800),
      cellStyle: pw.TextStyle(fontSize: 8),
      cellAlignment: pw.Alignment.centerLeft,
      columnWidths: {
        0: pw.FixedColumnWidth(60),
        1: pw.FixedColumnWidth(50),
        2: pw.FixedColumnWidth(80),
        3: pw.FixedColumnWidth(70),
        4: pw.FlexColumnWidth(),
      },
      border: pw.TableBorder.all(color: PdfColors.grey300, width: 0.5),
    );
  }

  static pw.Widget _buildCategoryBreakdown(List<Transaction> txns, Map<int, Category> cats, NumberFormat fmt) {
    final expenseByCat = <String, double>{};
    for (final t in txns.where((t) => t.type == TransactionType.expense)) {
      final name = cats[t.categoryId]?.name ?? 'Lainnya';
      expenseByCat[name] = (expenseByCat[name] ?? 0) + t.amount;
    }

    if (expenseByCat.isEmpty) return pw.SizedBox();

    return pw.Column(
      crossAxisAlignment: pw.CrossAxisAlignment.start,
      children: [
        pw.Text('Pengeluaran per Kategori', style: pw.TextStyle(fontSize: 14, fontWeight: pw.FontWeight.bold)),
        pw.SizedBox(height: 8),
        ...expenseByCat.entries.map((e) => pw.Padding(
          padding: pw.EdgeInsets.symmetric(vertical: 4),
          child: pw.Row(
            mainAxisAlignment: pw.MainAxisAlignment.spaceBetween,
            children: [
              pw.Text(e.key, style: pw.TextStyle(fontSize: 10)),
              pw.Text(fmt.format(e.value), style: pw.TextStyle(fontSize: 10, fontWeight: pw.FontWeight.bold)),
            ],
          ),
        )),
      ],
    );
  }

  static String _fmt(DateTime d) => '${d.day.toString().padLeft(2, '0')}/${d.month.toString().padLeft(2, '0')}/${d.year}';
}
```

**Cetak / Share PDF:**

```dart
// Di screen atau provider
final file = await PdfExportService.generateReportPdf(
  transactions: filteredTxns,
  categories: categories,
  summary: summary,
  dateRange: selectedRange,
);

// Langsung print
await Printing.layoutPdf(onLayout: (format) => file.readAsBytes());

// Atau share
await Share.shareXFiles([XFile(file.path)], subject: 'Laporan Keuangan PDF');
```

---

## 4. Backup & Restore Database (SQLite/Drift)

Backup = copy file database `.sqlite` + optional compress ke ZIP.

```dart
// lib/services/backup_service.dart
import 'dart:io';
import 'package:archive/archive.dart';
import 'package:path_provider/path_provider.dart';
import 'package:share_plus/share_plus.dart';
import 'package:permission_handler/permission_handler.dart';
import '../database/app_database.dart';

class BackupService {
  static Future<File> createBackup(AppDatabase db) async {
    // 1. Dapatkan path database Drift
    final dbFile = File(db.executor.database.path);
    if (!await dbFile.exists()) throw Exception('Database tidak ditemukan');

    // 2. Buat ZIP dengan timestamp
    final directory = await getApplicationDocumentsDirectory();
    final timestamp = DateTime.now().toIso8601String().replaceAll(':', '-').split('.').first;
    final zipPath = '${directory.path}/finance_backup_$timestamp.zip';
    final zipFile = File(zipPath);

    final archive = Archive();
    
    // Tambahkan file database
    final dbBytes = await dbFile.readAsBytes();
    archive.addFile(ArchiveFile('finance.db', dbBytes.length, dbBytes));
    
    // Tambahkan metadata version
    final meta = '''
version: 1
created: ${DateTime.now().toIso8601String()}
app: Finance Tracker
flutter: ${Platform.version}
''';
    archive.addFile(ArchiveFile('meta.txt', meta.length, Uint8List.fromList(meta.codeUnits)));

    final encoder = ZipEncoder();
    final bytes = encoder.encode(archive);
    await zipFile.writeAsBytes(bytes!);
    
    return zipFile;
  }

  static Future<void> shareBackup(File zipFile) async {
    await Share.shareXFiles([XFile(zipFile.path)], subject: 'Backup Finance Tracker');
  }

  static Future<void> restoreFromBackup(File zipFile, AppDatabase db) async {
    // 1. Extract ZIP
    final bytes = await zipFile.readAsBytes();
    final archive = ZipDecoder().decodeBytes(bytes);
    
    // 2. Cari file .db
    final dbEntry = archive.findFile('finance.db');
    if (dbEntry == null) throw Exception('File database tidak ditemukan di backup');
    
    // 3. Close koneksi database lama
    await db.close();
    
    // 4. Replace file database
    final dbFile = File(db.executor.database.path);
    await dbFile.writeAsBytes(dbEntry.content as List<int>);
    
    // 5. Re-open database (perlu restart app atau re-instantiate Drift)
    // Cara praktis: arahkan user ke restart app
    throw RestartRequiredException('Backup berhasil dipulihkan. Silakan restart aplikasi.');
  }
}

class RestartRequiredException implements Exception {
  final String message;
  RestartRequiredException(this.message);
}
```

**UI Backup/Restore:**

```dart
// lib/screens/settings/backup_screen.dart
class BackupScreen extends ConsumerWidget {
  @override
  Widget build(BuildContext context, WidgetRef ref) {
    final db = ref.watch(databaseProvider);
    
    return ListView(
      padding: EdgeInsets.all(16),
      children: [
        _buildActionCard(
          icon: Icons.backup,
          title: 'Buat Backup Sekarang',
          subtitle: 'Simpan salinan database ke file ZIP',
          onTap: () async {
            try {
              final file = await BackupService.createBackup(db);
              await BackupService.shareBackup(file);
              _showSnack(context, 'Backup dibuat: ${file.path}');
            } catch (e) {
              _showSnack(context, 'Error: $e', isError: true);
            }
          },
        ),
        _buildActionCard(
          icon: Icons.restore,
          title: 'Pulihkan dari Backup',
          subtitle: 'Pilih file ZIP backup untuk restore data',
          onTap: () => _pickAndRestore(context, db),
        ),
        _buildActionCard(
          icon: Icons.cloud_upload,
          title: 'Auto Backup ke Cloud',
          subtitle: 'Coming soon: Google Drive / Dropbox sync',
          onTap: () {},
          enabled: false,
        ),
      ],
    );
  }

  Future<void> _pickAndRestore(BuildContext context, AppDatabase db) async {
    // Gunakan file_picker package
    final result = await FilePicker.platform.pickFiles(type: FileType.custom, allowedExtensions: ['zip']);
    if (result == null) return;
    
    final confirm = await showDialog<bool>(
      context: context,
      builder: (c) => AlertDialog(
        title: Text('Pulihkan Backup?'),
        content: Text('Ini akan MENIMPA semua data saat ini. Lanjutkan?'),
        actions: [
          TextButton(onPressed: () => Navigator.pop(c, false), child: Text('Batal')),
          FilledButton(onPressed: () => Navigator.pop(c, true), child: Text('Ya, Pulihkan')),
        ],
      ),
    );
    
    if (confirm != true) return;
    
    try {
      await BackupService.restoreFromBackup(File(result.files.single.path!), db);
    } on RestartRequiredException catch (e) {
      _showSnack(context, e.message);
      // Bisa trigger restart app di sini jika pakai flutter_restart
    } catch (e) {
      _showSnack(context, 'Gagal restore: $e', isError: true);
    }
  }
}
```

---

## 5. Izin Storage (Android 13+)

Di `android/app/src/main/AndroidManifest.xml`:

```xml
<uses-permission android:name="android.permission.READ_EXTERNAL_STORAGE" />
<uses-permission android:name="android.permission.WRITE_EXTERNAL_STORAGE" />
<uses-permission android:name="android.permission.MANAGE_EXTERNAL_STORAGE" 
    tools:ignore="ScopedStorage" />
```

Di `MainActivity.kt` atau sebelum export:

```dart
Future<bool> requestStoragePermission() async {
  if (Platform.isAndroid) {
    final status = await Permission.manageExternalStorage.request();
    return status.isGranted;
  }
  return true; // iOS handled by share_plus
}
```

---

## 6. Integrasi ke Menu Utama

Tambahkan tab/route "Export & Backup" di `BottomNavigationBar` atau `Drawer`:

```dart
// lib/main.dart - route baru
GoRoute(
  path: '/export',
  builder: (context, state) => const ExportScreen(),
),
GoRoute(
  path: '/backup',
  builder: (context, state) => const BackupScreen(),
),
```

---

## Checklist Fitur Lengkap Finance Tracker

| Fitur | Status |
|-------|--------|
| ✅ Setup Project & Database (Drift) | Part 1 |
| ✅ CRUD Transaksi & Kategori | Part 1 |
| ✅ Provider State Management | Part 1 |
| ✅ Dashboard Ringkasan & Chart | Part 3 |
| ✅ Laporan Bulanan & Kategori | Part 3 |
| ✅ **Export CSV** | **Part 4** |
| ✅ **Export Excel (.xlsx)** | **Part 4** |
| ✅ **Export PDF Laporan** | **Part 4** |
| ✅ **Backup/Restore Database** | **Part 4** |
| 🔄 Cloud Sync (Drive/Dropbox) | Future |
| 🔄 Multi-device Sync | Future |

---

## Tips Production-Ready

1. **Validasi sebelum export** — cek apakah ada data di range tanggal
2. **Progress indicator** — export PDF/Excel besar butuh waktu, tampilkan `CircularProgressIndicator`
3. **Error handling** — wrap di `try-catch`, tampilkan `SnackBar` yang informatif
4. **Testing** — test export di device fisik (emulator kadang beda permission)
5. **Cleanup** — hapus file export lama > 30 hari otomatis via background task

---

## Kesimpulan

Selamat! 🎉 Seri **Finance Tracker 4 bagian** sudah lengkap:
1. **Setup & Database** — Drift, Provider, Repository
2. **Transaksi & Kategori** — CRUD, Form, Validasi
3. **Laporan & Chart** — fl_chart, GroupBy, DateRange
4. **Export & Backup** — CSV, Excel, PDF, ZIP Backup

Kamu sekarang punya aplikasi pencatatan keuangan **production-ready** dengan arsitektur clean, state management modern, dan fitur export profesional.

**Langkah selanjutnya?** Coba tambahkan:
- 🔔 Notifikasi pengingat catat harian
- ☁️ Cloud sync dengan Firebase/Supabase
- 📊 Budget planning per kategori
- 🔐 Biometric lock (local_auth)

Coba sendiri! Share ke sosial media dan tag **@ahsai001**.

---

*Artikel ini bagian dari kurikulum 90 Hari Flutter. Baca artikel sebelumnya: [Flutter #81: Finance Tracker Part 3 - Reports & Charts](/blog/2026/12/02/flutter-81-finance-tracker-part-3-reports-charts/)*