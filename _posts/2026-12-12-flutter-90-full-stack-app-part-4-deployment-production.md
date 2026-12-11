---
layout: post
title: "Flutter #90: Full-Stack App Part 4 — Deployment & Production"
date: 2026-12-12 07:00:00 +0700
categories: [flutter]
tags: [flutter, dart, tutorial, indonesia]
---

Selamat datang di artikel terakhir seri **Full-Stack App**! 🎉

Kita sudah sampai di bagian ke-4 dan terakhir. Di [part 1](/blog/2026/12/09/flutter-87-full-stack-app-part-1-setup/) kita setup project, [part 2](/blog/2026/12/10/flutter-88-full-stack-app-part-2-backend-api/) kita bangun backend API dengan Dart Frog, dan [part 3](/blog/2026/12/11/flutter-89-full-stack-app-part-3-frontend-integration/) kita hubungkan frontend Flutter ke backend.

Hari ini: **Deployment ke production** — supaya app kamu bisa diakses orang lain, bukan cuma di localhost.

---

## Siapkan Environment Production

Bedanya development vs production:

| Aspek | Development | Production |
|-------|-------------|------------|
| Database | SQLite / local Postgres | Managed Postgres (Supabase, Neon, Railway) |
| Backend | `dart_frog dev` | Docker container / Cloud Run / VPS |
| Frontend | `flutter run -d chrome` | Flutter Web build + CDN (Firebase Hosting, Vercel, Netlify) |
| Secrets | `.env` lokal | Secret manager / env vars platform |

---

## 1. Database: Migrasi ke Managed Postgres

Gunakan **Supabase** (gratis 500MB), **Neon** (gratis 0.5GB), atau **Railway**.

1. Buat project baru di Supabase
2. Dapatkan connection string: `postgresql://postgres:[password]@db.xxx.supabase.co:5432/postgres`
3. Jalankan migrasi:

```bash
# Di folder backend
dart_frog db migrate --database-url "postgresql://postgres:xxx@db.xxx.supabase.co:5432/postgres"
```

Atau manual via Supabase SQL Editor — copy isi file migrasi dari `migrations/`.

---

## 2. Backend: Deploy ke Cloud Run (GCP) / Railway / Render

### Opsi A: Cloud Run (Recommended, scalable & cheap)

**Dockerfile** di root backend:

```dockerfile
# Dockerfile
FROM dart:stable AS build
WORKDIR /app
COPY pubspec.* ./
RUN dart pub get
COPY . .
RUN dart compile exe bin/server.dart -o bin/server

FROM debian:bookworm-slim
RUN apt-get update && apt-get install -y libpq5 ca-certificates && rm -rf /var/lib/apt/lists/*
COPY --from=build /app/bin/server /app/bin/server
EXPOSE 8080
CMD ["/app/bin/server"]
```

**cloudbuild.yaml** untuk CI/CD otomatis:

```yaml
steps:
  - name: 'gcr.io/cloud-builders/docker'
    args: ['build', '-t', 'gcr.io/$PROJECT_ID/flutter-fullstack-backend', '.']
  - name: 'gcr.io/cloud-builders/docker'
    args: ['push', 'gcr.io/$PROJECT_ID/flutter-fullstack-backend']
  - name: 'gcr.io/google.com/cloudsdktool/cloud-sdk'
    entrypoint: 'gcloud'
    args: ['run', 'deploy', 'flutter-backend', '--image', 'gcr.io/$PROJECT_ID/flutter-fullstack-backend', '--region', 'asia-southeast2', '--platform', 'managed', '--allow-unauthenticated', '--set-env-vars', 'DATABASE_URL=$_DATABASE_URL,JWT_SECRET=$_JWT_SECRET']
```

Deploy:

```bash
gcloud builds submit --config cloudbuild.yaml --substitutions=_DATABASE_URL="postgresql://...",_JWT_SECRET="your-secret"
```

### Opsi B: Railway (Mudah, cuma connect GitHub)

1. Push backend ke GitHub repo terpisah (atau monorepo dengan folder `backend/`)
2. Di Railway: **New Project** → **Deploy from GitHub repo**
3. Set environment variables: `DATABASE_URL`, `JWT_SECRET`, `PORT=8080`
4. Railway auto-detect Dart Frog + build dengan Nixpacks

---

## 3. Frontend Flutter Web: Deploy ke Firebase Hosting

### Build production

```bash
cd frontend
flutter build web --release --web-renderer canvaskit \
  --dart-define=API_BASE_URL=https://flutter-backend-xxx.a.run.app/api/v1
```

> **Penting**: Gunakan `--dart-define` untuk inject URL backend production. Jangan hardcode!

### Firebase Hosting Setup

```bash
# Install Firebase CLI
npm install -g firebase-tools

# Login & init
firebase login
firebase init hosting
# Pilih project Firebase, public directory: build/web, single-page app: Yes
```

**firebase.json**:

```json
{
  "hosting": {
    "public": "build/web",
    "ignore": ["firebase.json", "**/.*", "**/node_modules/**"],
    "rewrites": [
      {
        "source": "**",
        "destination": "/index.html"
      }
    ],
    "headers": [
      {
        "source": "**/*.@(js|wasm|css)",
        "headers": [{"key": "Cache-Control", "value": "public, max-age=31536000, immutable"}]
      }
    ]
  }
}
```

Deploy:

```bash
firebase deploy --only hosting
```

Selesai! Frontend live di `https://your-project.web.app` 🎉

---

## 4. Custom Domain & SSL

### Firebase Hosting + Custom Domain

1. Di Firebase Console → Hosting → **Add custom domain**
2. Masukkan domain (misal `app.ahsailabs.my.id`)
3. Firebase kasih records DNS (A + TXT untuk verifikasi)
4. Tambahkan di Cloudflare / registrar DNS
5. Tunggu propagasi → SSL otomatis dari Let's Encrypt

### Backend Custom Domain (Cloud Run)

```bash
gcloud run domain-mappings create --service flutter-backend \
  --domain api.ahsailabs.my.id --region asia-southeast2
```

Update `API_BASE_URL` di frontend build ke domain custom backend.

---

## 5. CI/CD Pipeline Otomatis (GitHub Actions)

Supaya setiap push ke `main` auto-deploy.

**.github/workflows/deploy-backend.yml**:

```yaml
name: Deploy Backend
on:
  push:
    branches: [main]
    paths: ['backend/**']
jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: google-github-actions/auth@v2
        with:
          credentials_json: ${{ secrets.GCP_SA_KEY }}
      - uses: google-github-actions/setup-gcloud@v2
      - name: Build & Deploy
        run: |
          cd backend
          gcloud builds submit --config cloudbuild.yaml \
            --substitutions=_DATABASE_URL="${{ secrets.DATABASE_URL }}",_JWT_SECRET="${{ secrets.JWT_SECRET }}"
```

**.github/workflows/deploy-frontend.yml**:

```yaml
name: Deploy Frontend
on:
  push:
    branches: [main]
    paths: ['frontend/**']
jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: subosito/flutter-action@v2
        with:
          flutter-version: '3.24.0'
      - run: cd frontend && flutter pub get
      - run: cd frontend && flutter build web --release --dart-define=API_BASE_URL=${{ secrets.API_BASE_URL }}
      - uses: FirebaseExtended/action-hosting-deploy@v0
        with:
          repoToken: ${{ secrets.GITHUB_TOKEN }}
          firebaseServiceAccount: ${{ secrets.FIREBASE_SA_KEY }}
          projectId: your-firebase-project
```

Simpan secrets di GitHub: **Settings → Secrets and variables → Actions**.

---

## 6. Monitoring & Logging Production

### Backend Logging (Cloud Run)

```dart
// Di middleware atau main.dart
import 'dart:developer' as developer;

app.use((context, next) {
  final stopwatch = Stopwatch()..start();
  return next().then((response) {
    stopwatch.stop();
    developer.log(
      '${context.request.method} ${context.request.uri.path} '
      '${response.statusCode} ${stopwatch.elapsedMilliseconds}ms',
      name: 'http',
    );
    return response;
  });
});
```

Log otomatis ke **Cloud Logging** (GCP) / **Railway Logs**.

### Frontend Error Tracking (Sentry)

```yaml
# pubspec.yaml
dependencies:
  sentry_flutter: ^8.0.0
```

```dart
// main.dart
await SentryFlutter.init(
  options: Options(
    dsn: 'https://xxx@sentry.io/xxx',
    environment: 'production',
  ),
  appRunner: () => runApp(const MyApp()),
);
```

Error crash & exception langsung ke dashboard Sentry.

### Uptime Monitoring (Uptime Kuma / Better Stack)

Sudah ada di VPS Ahsailabs! Tambahkan endpoint:
- Frontend: `https://app.ahsailabs.my.id`
- Backend health: `https://api.ahsailabs.my.id/health`

---

## 7. Checklist Pre-Launch

Sebelum announce ke user:

- [ ] Database migration applied di production
- [ ] Environment variables semua ter-set (DB, JWT, API keys)
- [ ] CORS di backend allow domain frontend production
- [ ] HTTPS aktif di frontend & backend
- [ ] Error tracking (Sentry) terpasang
- [ ] Uptime monitoring aktif
- [ ] Backup database otomatis (Supabase/Neon daily backup)
- [ ] Load test minimal (bisa pakai `hey` atau k6)
- [ ] Documentation API (Swagger/OpenAPI) update

---

## 8. Cost Estimation (Rough Monthly)

| Service | Free Tier | Estimasi Paid |
|---------|-----------|---------------|
| Supabase/Neon DB | 500MB - 0.5GB | $25/bulan (8GB) |
| Cloud Run (backend) | 2M requests, 360k vCPU-s | ~$5-15/bulan |
| Firebase Hosting | 10GB storage, 360MB/hari | Gratis untuk mostly static |
| Sentry | 5k errors/bulan | $26/bulan (100k) |
| Uptime Kuma (self-hosted) | Gratis | VPS cost |
| **Total** | **$0** | **~$30-50/bulan** |

---

## Kesimpulan & Selamat! 🏁

Selamat! Kamu sudah menyelesaikan **90 hari kurikulum Flutter** — dari "Apa itu Flutter" sampai **Full-Stack App deployment production**.

Yang sudah kamu kuasai:
- ✅ Fundamental Dart & Widget
- ✅ State Management (Provider, BLoC, GetX)
- ✅ Backend API dengan Dart Frog
- ✅ Database (SQLite, Drift, Postgres)
- ✅ Firebase (Auth, Firestore, Storage, FCM)
- ✅ Testing (Unit, Widget, Integration)
- ✅ CI/CD, Docker, Cloud Deploy
- ✅ Monitoring, Logging, Error Tracking
- ✅ Production-ready architecture

**Langkah selanjutnya?** Bangun project sendiri! E-commerce, SaaS, mobile app untuk client, atau kontribusi open source.

---

> **Coba sendiri!** Deploy project full-stack kamu, share ke sosial media, dan tag **@ahsai001** — saya mau lihat hasilnya! 🚀

---

*Ini artikel terakhir seri 90 Hari Flutter. Terima kasih sudah mengikuti dari awal sampai akhir! Jika bermanfaat, share ke teman-teman developer lain ya. Sampai jumpa di project selanjutnya! 👋*