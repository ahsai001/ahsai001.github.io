---
layout: post
title: "Flutter #96: Performance Optimization: Pro Tips & Tools"
date: 2026-12-18 07:00:00 +0700
categories: [flutter]
tags: [flutter, dart, tutorial, indonesia, performance, optimization]
---
Hai Flutter developers! 👋

Sudah sampai artikel ke-96, dan kali ini kita bahas topik yang sering jadi "ghost" di project: **Performance Optimization**. Banyak dev yang bisa bikin fitur jalan, tapi pas di production: lag, jank, battery drain, atau Out of Memory (OOM).

Artikel ini gabungan dari *best practices*, tooling Flutter, dan tips *real-world* yang bisa langsung dipakai. Kita fokus pada 3 pilar: **Rendering**, **Memory**, dan **Startup/Build**.

---

## 1. Pahami Pipeline Rendering Flutter

Flutter render 60fps (atau 120fps di device modern) = **16.67ms per frame**. Jika frame butuh >16ms, user ngerasain *jank* (stutter).

Pipeline per frame:
```
Build → Layout → Paint → Composite → Rasterize (GPU) → Present
```

**Kunci:** Minimalkan kerja di fase `Build` dan `Layout`. GPU sudah cepat, bottleneck biasanya di Dart side.

---

## 2. Tooling Wajib: Performance Overlay & DevTools

### Performance Overlay (Real-time)
```dart
// main.dart
MaterialApp(
  showPerformanceOverlay: true, // Aktifkan di debug mode
  // atau via CLI: flutter run --profile --enable-performance-overlay
)
```
Overlay menampilkan 2 graph:
- **UI Thread (Build/Layout/Paint)** — garis hijau = aman, merah = jank
- **Raster Thread (GPU)** — biasanya aman kalau UI thread aman

### Flutter DevTools (Deep Dive)
```bash
flutter pub global activate devtools
flutter pub global run devtools
```
Tab **Performance** → **Flame Chart** / **Timeline** → lihat *flame graph* mana fungsi yang makan waktu paling banyak.

> 💡 **Pro Tip:** Selalu profile di **`--profile` mode** (bukan `--debug`). Debug mode pakai JIT + assertions, jauh lebih lambat dari AOT release.

---

## 3. Rendering Optimization: Const, RepaintBoundary, & Keys

### `const` Constructor — #1 Quick Win
```dart
// ❌ Baru build tiap frame
Container(color: Colors.blue, child: Text('Hello'))

// ✅ Reuse instance, skip rebuild
const MyWidget() // Harus pakai const constructor di class-nya

class MyWidget extends StatelessWidget {
  const MyWidget({super.key}); // wajib const constructor
  @override
  Widget build(BuildContext context) => const Text('Hello');
}
```
**Aturan:** Bisa `const` kalau *semua* field `final` dan *tidak* bergantung runtime value.

### `RepaintBoundary` — Isolate Repaint
```dart
// ListView dengan item kompleks
ListView.builder(
  itemBuilder: (_, i) => RepaintBoundary(
    key: ValueKey(items[i].id), // Key stabil!
    child: ComplexItemWidget(item: items[i]),
  ),
)
```
`RepaintBoundary` bikin layer terpisah di GPU. Saat item berubah, cuma layer itu yang di-repaint, bukan seluruh list.

> ⚠️ Jangan overuse. Setiap boundary = layer GPU tambahan. Gunakan untuk widget yang **sering berubah** di tengah tree statis.

### Keys: `ValueKey` vs `ObjectKey` vs `UniqueKey`
```dart
// ✅ Stabil identity → Flutter bisa diff dengan benar
ListView.builder(
  itemBuilder: (_, i) => MyTile(key: ValueKey(items[i].id), item: items[i]),
)

// ❌ UniqueKey = selalu beda → force rebuild + lose state
ListView.builder(
  itemBuilder: (_, i) => MyTile(key: UniqueKey(), item: items[i]),
)
```
**Rule of thumb:** Pakai `ValueKey(id)` untuk list item yang punya ID stabil. `ObjectKey(obj)` kalau objeknya sama instance. Hindari `UniqueKey` di list.

---

## 4. ListView & GridView: Lazy Loading Done Right

### `ListView.builder` vs `ListView.custom` vs `SliverList`
```dart
// ✅ Standard: lazy build, cacheExtent default 250px
ListView.builder(
  itemCount: 10000,
  itemBuilder: (_, i) => ItemWidget(data[i]),
)

// ✅ Kontrol cache lebih agresif (misal item tinggi)
ListView.builder(
  cacheExtent: 500, // Render 500px di luar viewport
  itemBuilder: ...
)

// ✅ Performa maksimal: SliverList + CustomScrollView
CustomScrollView(
  slivers: [
    SliverList(
      delegate: SliverChildBuilderDelegate(
        (_, i) => ItemWidget(data[i]),
        childCount: 10000,
      ),
    ),
  ],
)
```
`SliverList` lebih efisien karena langsung integrate dengan `RenderSliver`, less overhead.

### `AutomaticKeepAliveClientMixin` — Jangan Hilangkan State
```dart
class _MyTabState extends State<MyTab> with AutomaticKeepAliveClientMixin {
  @override
  bool get wantKeepAlive => true; // Pertahankan state saat tab di-switch

  @override
  Widget build(BuildContext context) {
    super.build(context); // WAJIB panggil super.build!
    return ListView.builder(...);
  }
}
```
Tanpa ini, tab yang tidak aktif di-dispose → rebuild ulang saat kembali. Mahal untuk list besar.

---

## 5. Image & Asset Optimization

### Resize Sebelum Load (Thumbnail)
```dart
// ❌ Load gambar 4000x3000 → resize via fit: BoxFit.cover (CPU heavy)
Image.network(url, fit: BoxFit.cover)

// ✅ Request thumbnail dari server, atau resize via decode
Image.network(
  '$url?w=300&h=200', // Server-side resize (best)
  // Atau client-side decode:
  // Image.memory(await decodeImageFromList(bytes, targetWidth: 300)),
)
```

### Precache Images
```dart
@override
void initState() {
  super.initState();
  // Preload di background saat splash/onboarding
  precacheImage(AssetImage('assets/hero.png'), context);
  precacheImage(NetworkImage('https://cdn.example.com/banner.jpg'), context);
}
```
Hindari *flash* saat image pertama kali muncul.

### WebP & AVIF
```yaml
# pubspec.yaml
flutter:
  assets:
    - assets/images/hero.webp  # Lebih kecil 25-35% vs PNG
    - assets/images/avatar.avif  # Lebih kecil 50% vs JPEG (support Flutter 3.16+)
```

---

## 6. Memory Management: Leak Prevention

### Dispose StreamController, Timer, FocusNode, AnimationController
```dart
class _MyWidgetState extends State<MyWidget> {
  late final StreamController<int> _counterCtrl;
  late final Timer _debounceTimer;
  late final AnimationController _animCtrl;

  @override
  void initState() {
    super.initState();
    _counterCtrl = StreamController.broadcast();
    _animCtrl = AnimationController(vsync: this, duration: 1.seconds);
    _debounceTimer = Timer.periodic(500.ms, (_) => _flush());
  }

  @override
  void dispose() {
    _counterCtrl.close();      // Wajib!
    _debounceTimer.cancel();   // Wajib!
    _animCtrl.dispose();       // Wajib!
    super.dispose();
  }
}
```

### `WeakReference` untuk Callback ke Parent
```dart
// ❌ Parent retain child via callback → leak
child: ChildWidget(onTap: () => parent.doSomething())

// ✅ WeakReference
final _parentRef = WeakReference(parent);
child: ChildWidget(onTap: () => _parentRef.target?.doSomething())
```

### Profile Memory di DevTools
Tab **Memory** → **Snapshot** → bandingkan 2 snapshot (sebelum/sesudah aksi). Cari objek yang naik tapi tidak turun → **leak**.

---

## 7. Startup & Build Optimization

### `flutter run --profile` vs `--release`
| Mode | Compiler | Use Case |
|------|----------|----------|
| Debug | JIT + Assert | Development |
| Profile | AOT + No Assert | **Profiling performa** |
| Release | AOT + Strip + Obfuscate | **Production** |

### Tree Shaking & Code Size
```yaml
# pubspec.yaml
flutter:
  # Hanya include font yg dipakai
  fonts:
    - family: Roboto
      fonts:
        - asset: fonts/Roboto-Regular.ttf
        - asset: fonts/Roboto-Bold.ttf
          weight: 700
```
Flutter tree-shake otomatis: kode & asset yg tidak dipakai tidak masuk build.

### Deferred Components (Lazy Load Fitur Besar)
```dart
// main.dart
Future<void> main() async {
  WidgetsFlutterBinding.ensureInitialized();
  // Load fitur berat nanti
  await Future.wait([
    _loadChatFeature(),
    _loadPaymentFeature(),
  ]);
  runApp(MyApp());
}

Future<void> _loadChatFeature() async {
  await import('package:my_app/chat_feature.dart').then((lib) {
    ChatFeature.register(); // Register routes, DI, dll
  });
}
```
```yaml
# pubspec.yaml
flutter:
  deferred-components:
    - name: chat_feature
      libraries: [package:my_app/chat_feature.dart]
```
Fitur chat hanya di-download saat user buka chat. **Ukuran initial APK turun drastis.**

### Baseline Profiles (Android) / App Store Optimization (iOS)
```bash
# Generate baseline profile untuk startup cepat
flutter build apk --profile --baseline-profile
```
Baseline profile memberi hint ke ART (Android Runtime) method mana yang harus di-compile AOT saat install → **startup 20-30% lebih cepat**.

---

## 8. Async & Compute: Jangan Blok Main Thread

### `compute()` untuk Parsing JSON Besar
```dart
// ❌ Parse di main thread → jank
final data = jsonDecode(hugeJsonString);

// ✅ Parse di background isolate
final data = await compute(_parseJson, hugeJsonString);

static List<Item> _parseJson(String json) {
  final list = jsonDecode(json) as List;
  return list.map((e) => Item.fromJson(e)).toList();
}
```
`compute()` spawn isolate, return result via port. Cocok untuk: JSON parsing, image decode, encryption, heavy math.

### `Isolate` Manual untuk Streaming/Long-running
```dart
// Heavy processing dengan progress callback
final receivePort = ReceivePort();
await Isolate.spawn(_worker, receivePort.sendPort);
final sendPort = await receivePort.first as SendPort;

final resultPort = ReceivePort();
sendPort.send([inputData, resultPort.sendPort]);
final result = await resultPort.first;
```

---

## 9. State Management & Rebuild Control

### `Select<T>` / `Consumer<T>` Granular (Provider)
```dart
// ❌ Rebuild seluruh widget saat counter berubah
Consumer<CounterModel>(
  builder: (_, model, __) => Text('${model.count}'),
)

// ✅ Hanya rebuild Text
Select<CounterModel, int>(
  selector: (_, model) => model.count,
  builder: (_, count, __) => Text('$count'),
)
```

### `BlocBuilder` dengan `buildWhen`
```dart
BlocBuilder<SearchBloc, SearchState>(
  buildWhen: (prev, curr) => curr is SearchResults, // Hanya rebuild saat results
  builder: (_, state) => state is SearchResults ? ResultList(state.items) : Loading(),
)
```

### `setState` Minimal Scope
```dart
// ❌ Rebuild seluruh build()
setState(() => _count++);

// ✅ Extract ke widget terpisah
class _CounterText extends StatelessWidget {
  final int count;
  const _CounterText(this.count);
  @override
  Widget build(_) => Text('$count');
}

// Di parent:
_CounterText(_count) // Hanya widget ini rebuild
```

---

## 10. Checklist Release: Performance Audit

Sebelum release, jalankan checklist ini:

```bash
# 1. Profile build
flutter build apk --profile
flutter run --profile --enable-performance-overlay

# 2. Analyze bundle size
flutter build apk --analyze-size
# Output: build/apk-analyze.html → buka di browser

# 3. Memory leak test
# - Buka DevTools → Memory
# - Lakukan user flow utama 3x
# - Ambil snapshot tiap kali → bandingkan

# 4. Startup time (Android)
adb shell am start -S -W com.example.app/.MainActivity
# Lihat "TotalTime" → target < 2000ms (cold start)

# 5. Frame timeline
# DevTools → Performance → Record 10 detik scroll/interaksi
# Target: 0 frame > 16ms, 95th percentile < 8ms

# 6. Shader compilation jank (SkSL warmup)
# flutter run --cache-sksl --purge-persistent-cache
# Lalu jalankan app, capture SkSL → include di build
```

---

## 11. Contoh Nyata: Optimasi List 10.000 Item

**Sebelum (Jank 45fps scroll):**
```dart
ListView.builder(
  itemCount: 10000,
  itemBuilder: (_, i) => Card(
    child: ListTile(
      leading: Image.network(items[i].imageUrl),
      title: Text(items[i].name),
      subtitle: Text(items[i].desc),
    ),
  ),
)
```

**Sesudah (60fps konsisten):**
```dart
ListView.builder(
  cacheExtent: 300,
  itemCount: 10000,
  itemBuilder: (_, i) => RepaintBoundary(
    key: ValueKey(items[i].id),
    child: _CachedListItem(item: items[i]),
  ),
)

class _CachedListItem extends StatelessWidget {
  final Item item;
  const _CachedListItem({required this.item});

  @override
  Widget build(BuildContext context) => Card(
    child: ListTile(
      leading: _ThumbnailImage(url: item.imageUrl), // Precached/resized
      title: Text(item.name),
      subtitle: Text(item.desc),
    ),
  );
}

class _ThumbnailImage extends StatelessWidget {
  final String url;
  const _ThumbnailImage({required this.url});

  @override
  Widget build(BuildContext context) => Image.network(
    '$url?w=64&h=64&fit=crop', // Server resize
    width: 64, height: 64,
    fit: BoxFit.cover,
    // Optional: fadeIn untuk smooth load
    frameBuilder: (_, child, frame, _) => frame == null
        ? const SizedBox(width: 64, height: 64)
        : child,
  );
}
```

**Perubahan kunci:**
1. `RepaintBoundary` + `ValueKey` → isolate repaint per item
2. `cacheExtent` → prepaint item sebelum masuk viewport
3. Server-side thumbnail → skip decode besar di client
4. `const` constructor di `_CachedListItem` → skip rebuild parent

---

## Kesimpulan

Performance optimization bukan *one-time fix*, tapi **kultur engineering**:

| Kategori | Quick Wins | Deep Dives |
|----------|------------|------------|
| Rendering | `const`, `RepaintBoundary`, keys | Custom render objects, shaders |
| Memory | `dispose()`, `WeakReference` | Isolate pooling, object pools |
| Startup | Deferred components, baseline profile | AOT tuning, native splash |
| Async | `compute()`, isolates | Background sync, workmanager |

**Mantra:** *Profile first, optimize second, measure always.*

---

## Referensi & Lanjutan

- [Flutter Performance Best Practices](https://docs.flutter.dev/perf/best-practices)
- [DevTools Performance Tab](https://docs.flutter.dev/tools/devtools/performance)
- [Baseline Profiles](https://developer.android.com/topic/performance/baselineprofiles)
- [SkSL Warmup](https://docs.flutter.dev/perf/shader-compilation)

---

Coba sendiri! Share ke sosial media dan tag **@ahsai001** 🚀

*Artikel selanjutnya: Flutter #97 — Advanced Animations: Implicit vs Explicit vs Custom*