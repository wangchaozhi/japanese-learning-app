<div align="center">

<img src="front/mobile/macos/Runner/Assets.xcassets/AppIcon.appiconset/app_icon_256.png" width="96" height="96" alt="japanese-learning-app Logo" />

# japanese-learning-app

**Go バックエンド・React 管理画面・Flutter モバイルで構成された日本語学習アプリ。五十音練習・JLPT N5 単語カード・TTS 音声再生に対応。**

[![Release](https://img.shields.io/github/v/release/wangchaozhi/japanese-learning-app?color=007aff&label=Release)](https://github.com/wangchaozhi/japanese-learning-app/releases)
[![Stars](https://img.shields.io/github/stars/wangchaozhi/japanese-learning-app?style=flat&color=f59e0b)](https://github.com/wangchaozhi/japanese-learning-app/stargazers)

[English](README.md) | [简体中文](README.zh-CN.md) | **日本語**

[最新版をダウンロード](https://github.com/wangchaozhi/japanese-learning-app/releases/latest)

</div>

---

Go バックエンド、React 管理画面、Flutter モバイルクライアントで構成された日本語学習アプリのスタータープロジェクトです。アカウント・ロール・メニュー・ボタン権限・アバターといった基盤機能を維持しつつ、モバイルのホーム画面を日本語学習向けに構築しています。

実装済みの学習機能：

- **五十音練習**：ひらがな／カタカナ一覧、清音・濁音・拗音のグループ分け、グループ別選択式クイズ
- **単語カード**：JLPT N5 語彙のフラッシュカード（めくり・前後切替・例文付き・単語意味クイズ）、**お気に入り＆間違いノート**（スター登録・クイズ誤答の自動収録）、スピーカーアイコンによる音声読み上げ
- **リスニング練習**：TTS を用いた音声聞き取り・意味選択ドリル
- **学習記録**：ホーム画面でローカル学習履歴をリアルタイム集計（今日の復習数・連続学習日数・学習済み単語数・N5 進捗・デイリー目標達成率）、右上アイコンから直近 14 日間の復習棒グラフを表示

今後、コース機能やクラウド同期の復習履歴などへ拡張できます。

> 発音およびリスニング機能は端末の日本語 TTS エンジン（`flutter_tts`）に依存します。音声は実機で検証してください。エミュレータや日本語音声パック未導入の端末では音が出ない場合があります。

## プロジェクト構成

```text
.
├── docker-compose.yml                 # PostgreSQL + MinIO ローカル開発環境
├── backend/                           # Go バックエンドモジュール
│   ├── go.mod / go.sum                # バックエンド依存関係
│   ├── cmd/server/main.go             # Go サーバーエントリポイント
│   └── internal/
│       ├── admin/                     # 管理画面 API
│       ├── auth/                      # ログイン認証 API
│       ├── server/                    # ルーティングと CORS
│       └── store/                     # GORM、PostgreSQL、SQL マイグレーション
│           └── migrations/            # モジュール化された SQL マイグレーション
├── front/admin/                       # React + TypeScript + Vite 運営管理画面
└── front/mobile/                      # Flutter 日本語学習クライアント
```

## 動作環境

- Docker / Docker Compose
- Go 1.26+
- Node.js および npm
- Flutter SDK 3.10+

## PostgreSQL と MinIO の起動

```bash
docker compose up -d postgres minio
```

PostgreSQL のデフォルト接続情報：

```text
host=localhost
port=5432
database=japanese_learning_app
user=japanese_learning
password=japanese_learning_password
```

バックエンドはデフォルトで上記の接続を使用します。`DATABASE_DSN` で上書き可能です：

```bash
cd backend
DATABASE_DSN="host=localhost port=5432 user=japanese_learning password=japanese_learning_password dbname=japanese_learning_app sslmode=disable TimeZone=Asia/Shanghai" go run ./cmd/server
```

バックエンド設定ファイルは `backend/configs/` にあり、デフォルトでは `local.yml` を読み込みます。`APP_ENV` で環境を切り替えられます：

```bash
cd backend
APP_ENV=local go run ./cmd/server
APP_ENV=dev go run ./cmd/server
APP_ENV=prod DATABASE_DSN="..." MINIO_ENDPOINT="..." MINIO_ACCESS_KEY="..." MINIO_SECRET_KEY="..." go run ./cmd/server
```

`CONFIG_FILE` で設定ファイルのフルパスを指定することもできます。ローカルサーバーはデフォルトで `0.0.0.0:8080` をリッスンするため、デスクトップ、Android エミュレータ、同一 LAN 上の実機からアクセスできます。

MinIO のデフォルト情報：

```text
API:     http://localhost:9000
Console: http://localhost:9001
user:    japanese_learning
password: japanese_learning_password
bucket:  japanese-learning-avatars
```

環境変数で上書き可能です：

```text
MINIO_ENDPOINT
MINIO_ACCESS_KEY
MINIO_SECRET_KEY
MINIO_USE_SSL
MINIO_AVATAR_BUCKET
```

## バックエンドの起動

```bash
cd backend
go mod download
go run ./cmd/server
```

デフォルトのサービス URL：

```text
http://localhost:8080
```

初回起動時に `backend/internal/store/migrations/*.sql` が自動実行され、適用済みバージョンは `schema_migrations` テーブルに記録されます。アバター用バケットも自動作成され、ユーザーテーマ・アバターオブジェクトキー・サムネイルキーはマイグレーションで `admin_users` に追加されます。

ヘルスチェック：

```text
GET /api/health
```

## 運営管理画面の起動

```bash
cd front/admin
npm install
npm run dev
```

デフォルトの管理アカウント：

```text
admin / 123456
operator / 123456
```

`admin` はすべてのメニューおよびボタン権限を持ちます。ボタン権限の一覧：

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

## 日本語学習クライアントの起動

```bash
cd front/mobile
flutter pub get
flutter run
```

デフォルトの学習者アカウント：

```text
user / 123456
```

API のベース URL はプラットフォーム別のデフォルト値とビルド時オプションによる上書きに対応しています：

```text
Android エミュレータ:          http://10.0.2.2:8080
macOS/iOS/Windows/Linux/Web:   http://127.0.0.1:8080
```

実機デバッグ時はホストマシンの LAN IP を指定してください：

```bash
flutter run --dart-define=API_BASE_URL=http://192.168.1.10:8080
```

Release CI で Android APK をビルドする際は `--dart-define` で API URL が固定されます。デフォルト値：

```text
http://192.168.1.23:8080
```

変更する場合は GitHub リポジトリ変数 `MOBILE_API_BASE_URL` を設定してください。CI 成果物に正式なリリース署名を行うには、以下の GitHub Secrets を設定します：

```text
ANDROID_KEYSTORE_BASE64
ANDROID_KEYSTORE_PASSWORD
ANDROID_KEY_ALIAS
ANDROID_KEY_PASSWORD
```

`ANDROID_KEYSTORE_BASE64` は `.jks` ファイルの Base64 文字列です。シークレットが未設定の場合はデバッグ署名にフォールバックし、テスト用 APK の生成を継続します。

## バックエンド API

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

統一レスポンス形式：

```json
{
  "code": 0,
  "msg": "ok",
  "data": {}
}
```

## よく使うコマンド

```bash
# PostgreSQL + MinIO
docker compose up -d postgres minio
docker compose logs -f postgres
docker compose logs -f minio

# バックエンド
cd backend
go run ./cmd/server
go test ./...

# 運営管理画面
cd front/admin
npm run dev
npm run build

# 日本語学習クライアント
cd front/mobile
flutter run
```
