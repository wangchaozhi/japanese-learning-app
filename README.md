<div align="center">

<img src="front/mobile/macos/Runner/Assets.xcassets/AppIcon.appiconset/app_icon_256.png" width="96" height="96" alt="japanese-learning-app Logo" />

# japanese-learning-app

**A full-stack Japanese learning app built with Go, React, and Flutter — featuring Kana drills, JLPT N5 flashcards, and TTS pronunciation.**

[![Release](https://img.shields.io/github/v/release/wangchaozhi/japanese-learning-app?color=007aff&label=Release)](https://github.com/wangchaozhi/japanese-learning-app/releases)
[![Stars](https://img.shields.io/github/stars/wangchaozhi/japanese-learning-app?style=flat&color=f59e0b)](https://github.com/wangchaozhi/japanese-learning-app/stargazers)

**English** | [简体中文](README.zh-CN.md) | [日本語](README.ja.md)

[Download Latest](https://github.com/wangchaozhi/japanese-learning-app/releases/latest)

</div>

---

A starter full-stack Japanese learning project powered by a Go backend, a React operations admin console, and a Flutter mobile client. It retains foundational capabilities such as accounts, roles, menus, button-level permissions, and avatars while tailoring the mobile home screen for Japanese study.

Implemented learning features include:

- **Kana Practice (Gojūon)**: Hiragana/Katakana chart browsing, Seion/Dakuon/Yōon groupings, and group-based multiple-choice quizzes
- **Vocabulary Flashcards**: JLPT N5 word deck with flip cards, prev/next navigation, example sentences, word-to-meaning quizzes, **Favorites & Mistake Book** (star bookmarking + automatic collection of missed quiz items), and tap-to-speak audio
- **Listening & Shadowing**: Listen-to-meaning drills powered by TTS
- **Learning Progress**: Real-time local tracking on the home screen (today's reviews, study streak, learned words, N5 progress, daily goal progress), plus a 14-day review bar chart via the top-right icon

Courses and cloud-synced review history can be extended on top of this foundation.

> Pronunciation and listening rely on the device's Japanese TTS engine (`flutter_tts`). Verify audio playback on a physical device; emulators or devices without a Japanese voice pack may produce no sound.

## Project Structure

```text
.
├── docker-compose.yml                 # PostgreSQL + MinIO local dev environment
├── backend/                           # Go backend module
│   ├── go.mod / go.sum                # Backend dependencies
│   ├── cmd/server/main.go             # Go server entry point
│   └── internal/
│       ├── admin/                     # Admin APIs
│       ├── auth/                      # Authentication APIs
│       ├── server/                    # Routing and CORS
│       └── store/                     # GORM, PostgreSQL, SQL migrations
│           └── migrations/            # Modular SQL migration files
├── front/admin/                       # React + TypeScript + Vite operations console
└── front/mobile/                      # Flutter Japanese learning client
```

## Prerequisites

- Docker / Docker Compose
- Go 1.26+
- Node.js and npm
- Flutter SDK 3.10+

## Start PostgreSQL and MinIO

```bash
docker compose up -d postgres minio
```

Default PostgreSQL connection details:

```text
host=localhost
port=5432
database=japanese_learning_app
user=japanese_learning
password=japanese_learning_password
```

The backend uses the above connection by default. You can override it with `DATABASE_DSN`:

```bash
cd backend
DATABASE_DSN="host=localhost port=5432 user=japanese_learning password=japanese_learning_password dbname=japanese_learning_app sslmode=disable TimeZone=Asia/Shanghai" go run ./cmd/server
```

Backend configuration files live in `backend/configs/` and default to `local.yml`. Switch environments via `APP_ENV`:

```bash
cd backend
APP_ENV=local go run ./cmd/server
APP_ENV=dev go run ./cmd/server
APP_ENV=prod DATABASE_DSN="..." MINIO_ENDPOINT="..." MINIO_ACCESS_KEY="..." MINIO_SECRET_KEY="..." go run ./cmd/server
```

You can also specify a full config path using `CONFIG_FILE`. The server listens on `0.0.0.0:8080` by default for easy access from desktop clients, Android emulators, and physical devices on the same LAN.

Default MinIO details:

```text
API:     http://localhost:9000
Console: http://localhost:9001
user:    japanese_learning
password: japanese_learning_password
bucket:  japanese-learning-avatars
```

Override with environment variables:

```text
MINIO_ENDPOINT
MINIO_ACCESS_KEY
MINIO_SECRET_KEY
MINIO_USE_SSL
MINIO_AVATAR_BUCKET
```

## Start the Backend

```bash
cd backend
go mod download
go run ./cmd/server
```

Default service URL:

```text
http://localhost:8080
```

On first startup, the server automatically runs `backend/internal/store/migrations/*.sql` and tracks applied versions in the `schema_migrations` table. It also creates the avatar bucket automatically. User theme, avatar object key, and thumbnail object key are added to `admin_users` via migrations.

Health check:

```text
GET /api/health
```

## Start the Admin Console

```bash
cd front/admin
npm install
npm run dev
```

Default admin accounts:

```text
admin / 123456
operator / 123456
```

`admin` has all menu and button permissions. Button permissions include:

```text
user:create
user:edit
user:delete
role:create
role:edit
role:delete
menu:create
menu:edit
menu:delete
```

## Start the Mobile Learning Client

```bash
cd front/mobile
flutter pub get
flutter run
```

Default learner account:

```text
user / 123456
```

The mobile client supports platform-specific default API base URLs and compile-time overrides:

```text
Android emulator:              http://10.0.2.2:8080
macOS/iOS/Windows/Linux/Web:   http://127.0.0.1:8080
```

When debugging on a physical device, pass your host machine's LAN IP:

```bash
flutter run --dart-define=API_BASE_URL=http://192.168.1.10:8080
```

Release CI pins the API base URL via `--dart-define` when building the Android APK. The default value is:

```text
http://192.168.1.23:8080
```

To customize it, set the `MOBILE_API_BASE_URL` repository variable on GitHub. To sign CI release builds with a production keystore, configure these GitHub Secrets:

```text
ANDROID_KEYSTORE_BASE64
ANDROID_KEYSTORE_PASSWORD
ANDROID_KEY_ALIAS
ANDROID_KEY_PASSWORD
```

`ANDROID_KEYSTORE_BASE64` is the Base64-encoded contents of your `.jks` file. If secrets are not fully configured, CI falls back to debug signing so test APKs can still be produced.

## Backend APIs

```text
POST   /api/admin/login
GET    /api/admin/profile
PUT    /api/admin/profile/theme
POST   /api/admin/profile/avatar
GET    /api/admin/profile/assets/avatar
GET    /api/admin/profile/assets/thumbnail
POST   /api/mobile/login
GET    /api/mobile/words
GET    /api/admin/users
POST   /api/admin/users
PUT    /api/admin/users/{id}
DELETE /api/admin/users/{id}
GET    /api/admin/app-users
POST   /api/admin/app-users
PUT    /api/admin/app-users/{id}
DELETE /api/admin/app-users/{id}
GET    /api/admin/roles
POST   /api/admin/roles
PUT    /api/admin/roles/{id}
DELETE /api/admin/roles/{id}
GET    /api/admin/menus
POST   /api/admin/menus
PUT    /api/admin/menus/{id}
DELETE /api/admin/menus/{id}
```

Unified response format:

```json
{
  "code": 0,
  "msg": "ok",
  "data": {}
}
```

## Common Commands

```bash
# PostgreSQL + MinIO
docker compose up -d postgres minio
docker compose logs -f postgres
docker compose logs -f minio

# Backend
cd backend
go run ./cmd/server
go test ./...

# Admin console
cd front/admin
npm run dev
npm run build

# Mobile learning client
cd front/mobile
flutter run
```
