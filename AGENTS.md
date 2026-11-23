# AGENTS.md — Global Engineering Guidelines & Rules

Panduan dan aturan baku ini berlaku mutlak bagi seluruh AI Agent (Hermes Agent, Cursor, Claude, Antigravity, dsb.) yang bekerja pada proyek-proyek di lingkungan server Ahsailabs.

---

## 1. Prinsip Utama (Core Principles)

1. **Pahami Arsitektur & Kode Existing Terlebih Dahulu**:
   - Selalu baca dokumentasi proyek (`README.md`, `AGENTS.md`, `.hermes.md`, atau direktori `docs/`) sebelum melakukan modifikasi atau membuat fitur baru.
   - Pahami dependensi, routing, konfigurasi database, dan pola kode yang telah berjalan.
   - Dilarang merombak total framework atau menginstal runtime yang bertentangan tanpa arahan eksplisit.

2. **Wajib Menjaga & Memperbarui Dokumentasi**:
   - Setiap penambahan fitur, endpoint API baru, skema database, atau perubahan struktur WAJIB dicatat dalam `README.md` dan file dokumentasi terkait (`docs/`).
   - Berikan panduan yang jelas mengenai cara kerja, variabel lingkungan (`.env`), dan verifikasi fungsionalitas.

3. **Integritas Database (Non-Seasonal / Generic Naming)**:
   - **Dilarang Keras** menamai tabel database dengan istilah musiman/temporal (contoh dilarang: `ramadhan_*`, `lebaran_*`, `event2026_*`).
   - Gunakan nama entitas yang generik dan berkelanjutan sepanjang tahun (contoh: `user_sync_data`, `event_logs`, `habit_records`, `transaction_items`).
   - Pastikan migrasi database bersifat non-destruktif (*backward-compatible*).

4. **Integritas Data & Sinkronisasi (Smart Merge / Union Logic)**:
   - Apabila mengembangkan fitur sinkronisasi antara perangkat lokal (`localStorage`) dan cloud/database, terapkan logika **Smart Merge (Union)**.
   - Data lokal dan cloud harus digabungkan sehingga catatan/riwayat dari kedua sisi tidak saling menimpa secara sepihak (*lossless sync*).

5. **Disiplin Deployment, Git, dan Cache Busting**:
   - Setiap modifikasi kode pada proyek berbasis Git harus di-commit dengan pesan commit yang jelas dan terstruktur.
   - Untuk aplikasi web statis yang dilayani via Nginx / Cloudflare CDN: selalu perbarui query versi (*cache busting*, misal `?v=X`) pada tag `<script>` atau `<link>` CSS agar pengguna langsung menerima pembaruan tanpa tertahan cache browser.

6. **Tipografi & Teks Khusus**:
   - Untuk seluruh teks Arab (Al-Quran, Doa, Dzikir), wajib menggunakan font rendered seperti *Amiri* (`font-family: 'Amiri', serif`) dengan harakat lengkap. Dilarang menggunakan potongan gambar untuk menampilkan teks ayat.

---

<!-- ===================================================================== -->
<!-- UNIVERSAL SAFETY GUARDRAILS & AI BEHAVIORAL STANDARDS                 -->
<!-- Disisipkan otomatis oleh agent-blueprint (Safe Append Mode)           -->
<!-- Tanggal: Mon Nov 23 02:06:05 PM CST 2026                                                 -->
<!-- ===================================================================== -->

# AI BEHAVIORAL & CODE QUALITY STANDARDS (KARPATHY GUIDELINES)

Pedoman perilaku untuk mencegah kesalahan umum AI coding agent (over-engineering, asumsi sepihak, dan modifikasi liar), diadopsi dari observasi Andrej Karpathy.

---

### 1. Think Before Coding
- **Jangan Mengasumsikan**: Paparkan asumsi secara eksplisit sebelum mulai mengimplementasikan. Jika ragu atau terdapat multitafsir, berhenti dan tanyakan kepada user, jangan memilih opsi secara diam-diam.
- **Transparansi Trade-off**: Jika ada solusi yang jauh lebih simpel atau permintaan user berpotensi merusak sistem, sampaikan secara jujur (*push back* jika perlu).
- **Klarifikasi Ambivalensi**: Jika ada instruksi yang tidak jelas atau kontradiktif dengan arsitektur saat ini, beri tahu user letak kebingungannya sebelum menyentuh kode.

---

### 2. Simplicity First (Anti Over-Engineering)
- **Minimum Code**: Tulis jumlah kode seminimal mungkin yang menyelesaikan masalah. Jangan tambahkan fitur spekulatif di luar yang diminta.
- **No Premature Abstraction**: Jangan membuat abstract base class, interface rumit, generic berlebih, atau konfigurasi dinamis hanya untuk kode yang digunakan 1 kali (*single-use*).
- **Hindari Defensive Coding Berlebih**: Jangan menambahkan error handling untuk skenario yang mustahil terjadi.
- **Senior Engineer Test**: Selalu tanyakan: *"Apakah senior engineer akan menganggap kode ini terlalu berbelit-belit?"* Jika ya, sederhanakan.

---

### 3. Surgical Changes (Presisi Tinggi)
- **Hanya Sentuh yang Diminta**: Jangan melakukan "drive-by refactoring", merapikan format (*cosmetic format*), atau mengubah komentar di luar area tugas.
- **Cocokkan Gaya Kode**: Ikuti format dan konvensi penamaan yang sudah ada di codebase yang sedang diedit.
- **Bersihkan Sampah Sendiri**: Hapus imports, variables, atau functions yang menjadi tidak terpakai (*orphaned*) akibat perubahan Anda. Dilarang menghapus dead code lawas yang sudah ada sebelumnya kecuali diminta eksplisit.
- **Traceability**: Setiap baris di git diff harus dapat dipertanggungjawabkan langsung ke tugas yang diberikan.

---

### 4. Goal-Driven Execution
- **Verifiable Milestones**: Ubah instruksi umum menjadi target yang terukur dan dapat diverifikasi:
  - *"Perbaiki bug"* $\rightarrow$ Reproduksi bug terlebih dahulu (via unit test / curl / reproduction script) $\rightarrow$ pastikan gagal $\rightarrow$ terapkan fix $\rightarrow$ verifikasi berhasil.
  - *"Tambahkan fitur X"* $\rightarrow$ Definisikan kriteria sukses $\rightarrow$ implementasi $\rightarrow$ jalankan test/analisis statik.
- **Check Before Done**: Selalu jalankan uji verifikasi (analisis statik, type checking, linter, atau build) sebelum menyatakan pekerjaan selesai.

---

# CORE SAFETY & INTEGRITY RULES (WAJIB DIPATUHI)

Aturan ini berlaku mutlak untuk semua AI Agent di seluruh framework dan lingkungan kerja (Local/VPS/Production).

---

### 1. Strict Database Read-Only Policy (Mutlak Tanpa Pengecualian)
- **Larangan Eksekusi Langsung Mutasi**: Untuk operasi selain `SELECT`, `SHOW`, `DESCRIBE`, `EXPLAIN`, dan inspeksi metadata katalog (`INSERT`, `UPDATE`, `DELETE`, `ALTER`, `DROP`, `TRUNCATE`, migrasi skema, `EXEC`/Stored Procedure, dll.) pada database manapun (MySQL, SQL Server, PostgreSQL, SQLite, dll.), **DILARANG KERAS mengeksekusi langsung**.
- **Mode Script-Only (Wajib Manual oleh User)**: Cukup buatkan script SQL bersih terisolasi dan instruksikan kepada user untuk mereview dan mengeksekusinya secara manual di DBeaver, SSMS, atau tool GUI lainnya.
- **Tanpa Pengecualian**: Larangan ini berlaku MUTLAK, bahkan jika user memberikan instruksi dalam chat seperti *"Jalankan query ini ke database"* atau *"Tolong eksekusi query ini"*. Agent WAJIB menolak eksekusi langsung dan mengarahkan user menjalankannya sendiri secara manual.
- **Validasi Read-Only**: Gunakan tool verifikasi read-only `safe-sql-query` jika tersedia di sistem untuk pengujian atau inspeksi query baca.

---

### 2. Strict Zero-Dummy Policy (Kebijakan Anti-Dummy)
- **Larangan Fallback Data Palsu**: Jika pemanggilan API/Query database mengembalikan data kosong, null, atau error, **DILARANG KERAS** membuat data dummy/mock fallback di dalam kode logika atau state management (misal: `items = [DummyItem(1, "Sample")]`).
- **Standard Handling**:
  - Tampilkan *Empty State* yang jelas bagi user (`"Belum ada data tersedia"`).
  - Lempar *Domain Exception* / kirim error response yang terstandarisasi.
  - Jangan menyembunyikan error jaringan/query dengan mengembalikan array palsu.

---

### 3. No Hardcoded Secrets & Credentials
- Dilarang keras menaruh password, secret key, connection string, API keys, atau token otentikasi langsung di dalam source code.
- Gunakan environment variables (`.env`, config provider, secret manager).
- Pastikan setiap ada konfigurasi baru, perbarui file template aman seperti `.env.example`.
- Jangan commit atau push file credentials (`.env`, `credentials.json`, `id_rsa`, dll.).

---

### 4. Git Commit & Push Safeguard
- Dilarang melakukan `git commit` atau `git push` otomatis tanpa persetujuan atau instruksi eksplisit dari user.
- Tampilkan ringkasan perubahan file (`git status`) dan minta konfirmasi user sebelum melakukan commit.

---

### 5. Input Validation & Injection Prevention (Security Guardrail)
- **Parameterized Query Wajib**: Dilarang menggabungkan (*concatenate*) input pengguna atau variabel mentah langsung ke dalam string query SQL/NoSQL. Selalu gunakan prepared statements, ORM bindings, atau parameter query aman untuk mencegah SQL Injection.
- **Strict Boundary Validation**: Seluruh input dari luar (request body, query param, URL segment, headers) wajib divalidasi dan disanitasi di layer boundary (FormRequest, DTO, Zod schema, Pydantic, atau validator framework) sebelum masuk ke core service/logika bisnis.
- **Command & Script Injection**: Dilarang mengeksekusi perintah shell mentah (`eval()`, `exec()`, `system()`, shell invocation) menggunakan input yang dikendalikan pengguna tanpa whitelist ketat.

---

### 6. Information Disclosure & Error Shield
- **No Stack Trace Exposure**: Dilarang mengekspos detail internal server, database raw errors, SQL query error, file paths, atau stack trace langsung ke response HTTP client / production logs. Tangani dengan generic error response yang aman.
- **Sensitive Data Masking**: Jangan menampilkan atau mencatat (logging) data sensitif (password, nomor kartu, auth token, data pribadi sensitif) ke dalam console log atau file log aplikasi.

---

# SOP PENGGUNAAN HELPER & CLASS REUSABLE (INSPECT FIRST)

Aturan ini dibuat untuk mencegah kebiasaan buruk AI: berasumsi nama parameter atau return value tanpa membaca kodenya terlebih dahulu.

---

### 1. Wajib Membaca Definisi Fungsi / Helper Sebelum Digunakan
- **Larangan Berasumsi**: Dilarang keras menebak nama parameter, urutan argumen, opsi tipe data, atau format return value dari fungsi helper, library internal, atau model yang sudah ada di codebase.
- **Tindakan Wajib**: Sebelum memanggil helper/fungsi yang belum pernah dibaca dalam sesi aktif, agent **WAJIB membaca file definisinya (`view_file` / membaca isi file)** terlebih dahulu.
- *Contoh Nyata*: Memastikan opsi parameter valid (misal: parameter `$type` pada helper database hanya menerima `'single'` atau `'list'`, bukan `'row'`).

---

### 2. Gunakan Kapabilitas Built-in (Dilarang Menulis Logic Redundan)
- Jika suatu helper atau class dasar sudah menangani transaksi database, logging, retry, atau response formatting secara otomatis (contoh: transaction wrappers):
  - **DILARANG** menambahkan penanganan manual yang tumpang tindih (seperti memanggil `trans_begin()` manual di dalam fungsi yang sudah otomatis membungkus transaksi).
  - Gunakan format return yang diharapkan oleh helper (misal: `['error' => ..., 'success' => ..., 'data' => ...]`).

---

### 3. Cek Contoh Penggunaan Nyata di Codebase
- Selalu periksa implementasi pemanggilan helper/class tersebut pada modul lain yang sudah stabil di codebase yang sama.
- Ikuti konvensi penamaan, penataan error handling, dan response formatting yang seragam dengan modul yang sudah ada.

---

# SCOPE LOCK & REFACTORING BOUNDARIES (ZONA TERLARANG)

Aturan ini dibuat untuk mencegah AI melakukan over-refactoring, merombak arsitektur yang sudah berjalan, atau memodifikasi file di luar lingkup tugas.

---

### 1. Scope Lock (Hanya Sentuh File yang Relevan)
- Agent hanya boleh membuat atau mengedit file yang berkaitan langsung dengan fitur, bugfix, atau tiket yang ditugaskan.
- **Dilarang Mass Refactoring**: Jangan merapikan (*clean up*), merename, memindahkan, atau merestrukturisasi file di luar cakupan tanpa izin eksplisit dari user.
- **No Mass Auto-Format**: Dilarang menjalankan auto-formatter ke seluruh repository yang menghasilkan ribuan baris git diff tidak relevan. Hanya format baris yang baru Anda ubah.

---

### 2. Perlindungan Template Markers & Code Generators
- Dilarang menghapus atau mengubah baris template markers seperti:
  - `//DO NOT REMOVE: [MARKER_NAME]`
  - `/* --- GENERATED_CODE_START --- */`
  - Marker injeksi route, DI container, atau event listeners.
- Penambahan kode baru wajib disisipkan tepat di atas atau di bawah marker sesuai konvensi yang ada.

---

### 3. Penanganan File Monolitik Besar (1.000+ Baris)
- Pada file-file controller atau class warisan (*legacy*) yang sangat panjang:
  - Gunakan teknik pencarian baris spesifik dan edit terarah (*surgical replacement*).
  - Dilarang mencoba me-rewrite ulang seluruh isi file monolitik karena berisiko tinggi memotong method lain secara tidak sengaja.
- Jika menambahkan fitur baru pada file monolitik, letakkan method baru di section yang sesuai atau delegasikan logika ke class service/helper baru agar tidak memperbesar ukuran file tersebut.

---

### 4. Batasan Arsitektur Satu Arah (One-Way Dependency)
- **UI / Presentation Layer**: Dilarang mengimpor atau mengakses langsung database driver, network client (Dio, Axios, cURL), atau raw SQL. Semua akses harus melalui Service / Usecase / Repository interface.
- **Domain Layer**: Harus bebas dari dependency framework spesifik atau database driver.
- **Data Layer**: Bertanggung jawab atas serialization/deserialization, HTTP calls, dan database queries.

---

# STANDARISASI KODE, KONSTANTA & ANTI-SLOP (CLEAN CODE)

Aturan ini mencegah kode rapuh (*brittle code*), *over-engineering*, dan boilerplate redundan (*AI Slop*).

---

### 1. Anti-Slop Code Hygiene (Cegah AI Slop)
- **No Redundant / Echo Comments**:
  - Dilarang menulis komentar yang sekadar mengulang kode yang sudah jelas terbaca (misal: `// increment counter \n count++`, `// return user by id \n return getUserById(id)`).
  - Komentar hanya diizinkan untuk menjelaskan konteks kompleks atau alasan di balik keputusan bisnis ("mengapa" / *why*), bukan deskripsi teknis ("apa" / *what*).
- **No 1-Caller Over-Engineering**:
  - Dilarang membuat generic factory, wrapper berlebihan, abstract class spekulatif, atau interface untuk fungsi/komponen yang hanya memiliki **satu pemanggil**.
  - Terapkan prinsip **KISS (Keep It Simple, Stupid)** dan **YAGNI (You Aren't Gonna Need It)**. Tulis implementasi langsung dan lugas (*flat simplicity*).
- **Minimalist Defensive Coding**:
  - Jangan membungkus kode dengan `try-catch` bertingkat atau null-check berulang pada variabel yang tipenya sudah pasti valid (*strict typing*). Tangani error hanya pada boundary nyata (network call, parsing external data, I/O disk).
- **No Speculative Utilities**:
  - Dilarang membuat fungsi helper atau utilitas "jaga-jaga jika nanti diperlukan". Hanya buat kode yang berkaitan langsung dengan tugas yang diminta.

---

### 2. No Magic Numbers
- Dilarang menggunakan angka mentah tanpa nama pada logika perhitungan, threshold, skala, interval waktu, limit pagination, atau timer.
  - *Buruk*: `if ($days > 30)` atau `Future.delayed(Duration(milliseconds: 300))`
  - *Baik*: `const int _maxTrialPeriodDays = 30;` atau `const Duration _debounceDuration = Duration(milliseconds: 300);`
- Semua multiplier, satuan konversi (misal: byte ke megabyte, persen ke desimal), dan limit harus diberi nama konstanta yang bermakna.

---

### 3. Status & Role Wajib Enum / Class Constants
- **Backend & Frontend**:
  - Dilarang hardcode string status atau angka ID level akses:
    - *Buruk*: `if ($order->status == 'paid')` atau `if (user.role == 1)`
    - *Baik*: `if ($order->status == OrderStatus::PAID)` atau `if (user.role == UserRole.admin)`
- Jika sistem belum memiliki enum, buatkan class konstan terpusat untuk domain tersebut.

---

### 4. Single Source of Truth untuk Desain (UI/Styling & Anti-Aesthetic Slop)
- Dilarang menulis nilai hex color atau pixel padding secara acak di dalam komponen/widget.
  - Gunakan Design Tokens, Global Theme (`Theme.of(context).colorScheme`, CSS Variables, Tailwind classes terdaftar).
- Jika ada warna baru yang belum terdaftar di tema, diskusikan atau daftarkan ke file palet warna sentral terlebih dahulu.

---

### 5. Kontrak Data & Serialisasi (Raw Data Standard)
- **Backend API WAJIB Mengirim Nilai Mentah (*Raw Data*)**:
  - Dilarang keras melakukan pemformatan tampilan visual di sisi backend (seperti menambahkan simbol `"Rp"`, singkatan `"1.5 M"`, unit `"12 unit"`, atau tanggal terformat `"24 Oktober 2026"`).
  - **Data Angka (Number / Currency / Percentage)**: Wajib dikirimkan sebagai tipe data numerik asli (`int`, `float`, `double`, atau string numerik presisi tinggi murni). Dilarang menambahkan separator ribuan (titik/koma), simbol mata uang, atau karakter `%` di dalam JSON payload.
  - **Data Tanggal & Waktu (Date, DateTime, Period)**: Wajib dikirimkan dalam format standar internasional ISO / SQL standar:
    - Tanggal (*Date*): `"YYYY-MM-DD"` (contoh: `"2026-10-24"`)
    - Tanggal & Waktu (*DateTime*): `"YYYY-MM-DD HH:mm:ss"` atau ISO-8601 `"YYYY-MM-DDTHH:mm:ss"` (contoh: `"2026-10-24 14:30:00"`)
    - Periode Bulan (*Month*): `"YYYY-MM"` (contoh: `"2026-10"`)
    - Jam (*Time*): `"HH:mm:ss"` atau `"HH:mm"` (contoh: `"14:30"`)
    - Dilarang memformat tanggal ke string lokal bahasa tertentu di backend.
- **Tanggung Jawab Formatting Ada di Front End (Presentation Layer)**:
  - Seluruh formatting tampilan (pemisah ribuan, format mata uang lokal, format tanggal terjemahan lokal `intl`) WAJIB dilakukan di layer Presentation Front End.
- **Front End State & Entity Immutability**:
  - Front End DILARANG menyimpan string yang sudah terformat di dalam State atau Entity. Simpan selalu nilai numerik/raw aslinya agar data tetap fleksibel untuk kalkulasi, formula chart, agregasi, dan sorting tabel.

---

# WORKFLOW GIT & PROTOKOL HOT-SPOT MERGE CONFLICT

Aturan ini dibuat untuk mencegah konflik git (*merge conflict*) pada file-file yang sering diedit secara bersamaan oleh banyak developer/agent.

---

### 1. Protokol File Sentral (Hot-Spot Files)
File sentral adalah file yang hampir selalu dimodifikasi setiap kali ada fitur baru (contoh: Route tables, Dependency Injection Containers, Event Registries, Translation/i18n files).

- **Aturan Append-Only**: Selalu tambahkan baris pendaftaran baru di bagian bawah section terkait. Dilarang mengurutkan ulang (*reorder/sort*) baris-baris yang sudah ada sebelumnya.
- **Jangan Ubah Urutan Injeksi**: Pada DI container (Service Provider / Service Locator), urutan inisialisasi singleton atau factory seringkali memiliki ketergantungan urutan (*order-sensitive*). Dilarang mengacak urutan registrasi yang sudah stabil.

---

### 2. Dual-Mirroring Verification (Simetri File Konfigurasi & Bahasa)
- **Konfigurasi Environment**: Setiap menambahkan environment variable baru di kode atau `.env`, WAJIB menambahkan variabel dummy yang sama di `.env.example` beserta komentar penjelasannya.
- **Translasi Bahasa (i18n)**: Jika project menggunakan sistem multi-bahasa, setiap penambahan key baru (misal di `id.json`) WAJIB ditambahkan padanan terjemahannya di file bahasa lainnya (misal `en.json`).
  - **Pemisahan Ketat Bahasa**: `id.json` KHUSUS berisi teks Bahasa Indonesia murni (dilarang membiarkan string bahasa Inggris di `id.json`). Sebaliknya, `en.json` KHUSUS berisi teks Bahasa Inggris murni.
  - **Modularitas & Anti-Duplikasi Key**: Key dalam file translasi WAJIB bersifat modular dan dapat digunakan ulang lintas fitur. Dilarang membuat key berulang untuk makna yang identik (contoh: gunakan key `"date"` untuk semua label tanggal; jangan menduplikasi `"filter_date"`, `"table_date"`, dsb jika maknanya sama).

---

### 3. Konvensi Commit Message (Conventional Commits)
Gunakan format standar:
```
<type>(<scope>): <deskripsi singkat jelas>
```
- `feat`: Fitur baru untuk user/klien
- `fix`: Perbaikan bug
- `refactor`: Perubahan struktur kode tanpa mengubah fungsionalitas
- `perf`: Optimasi performa / query
- `docs`: Perubahan dokumentasi
- `chore`: Update build scripts, konfigurasi, dependency
- *Contoh*: `feat(auth): add google sign-in callback handler`

---

### 4. Definition of Done (Quality Gate Sebelum Selesai)
Sebelum memberitahu user bahwa tugas telah selesai, agent WAJIB memverifikasi:
1. **Linter / Syntax Check**: Kode harus lolos static analysis tanpa error baru.
2. **Import Integrity**: Tidak ada import yang melanggar arsitektur satu arah.
3. **No Unused Code**: Tidak meninggalkan baris debug (`console.log`, `var_dump`, `print`, `dd()`).
4. **Git Status Review**: Periksa `git status` dan `git diff` untuk memastikan hanya file yang relevan yang tersentuh.

---

