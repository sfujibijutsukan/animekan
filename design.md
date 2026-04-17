# アニメ館 システム設計書

## 1. プロジェクト概要

「アニメ館」は、研究室やサークル、企業内のチームなど、様々なグループ・組織内でメンバーの「アニメ視聴状況」を共有するためのWebアプリケーションです。

SaaSとしての提供ではなく、OSS（オープンソースソフトウェア）として公開し、各グループが自分たちのサーバー（VPSやオンプレミス環境）に簡単にデプロイして独立したコミュニティを形成できることを目指します。

### 1.1 主な機能 (MVP: Minimum Viable Product)

- **アニメ検索:** 外部API（Annict API）を利用したアニメ作品の検索。
- **ステータス管理:** 各作品に対して「視聴中 (watching)」「見た (watched)」「見たい (wanna_watch)」のステータスを登録・変更。
- **共有・一覧表示:** 同じサーバー（グループ）内の他メンバーの視聴ステータスを一覧表示。
- **ログイン認証:** 身内での利用を想定し、DiscordやGoogleなどのOAuthを用いた簡単な認証。

### 1.2 対象ユーザーと前提

- 1サーバー＝1グループで利用する。
- 公開SaaSではなく、自己ホストが前提。
- 身内利用を想定するが、OAuth・セッション管理・CSRF対策は実施する。

### 1.3 非機能要件

- 可用性: シングルノード運用を前提とし、障害時は再起動で復旧する。
- パフォーマンス: 1グループあたり同時100人程度の閲覧に耐える。
- 拡張性: DBを将来的にPostgreSQLへ移行可能な構成を維持する。
- セキュリティ: OAuth 2.0/OIDC、セッションCookieにより認証・認可を行う。

## 2. システムアーキテクチャ

保守性と拡張性を意識し、Go言語を用いたバックエンドにおいて「レイヤードアーキテクチャ」を採用します。これにより、将来的なデータベースの変更やビジネスロジックの複雑化にも柔軟に対応できます。

```text
+-------------------------------------------------------------+
|                     Client (Browser)                        |
|             React / Vue / Next.js 等 (SPA)                  |
+------------------------------+------------------------------+
                               |
                               | HTTP Requests (JSON)
                               v
+-------------------------------------------------------------+
|                    Go Backend Server                        |
|                                                             |
|  +-------------------------------------------------------+  |
|  |               [ Presentation Layer ]                  |  |
|  |                 HTTP Handlers / Router                |  |
|  |  - リクエストの受け取り、JSONのパース                 |  |
|  |  - バリデーション (入力チェック)                      |  |
|  +---------------------------+---------------------------+  |
|                              |                              |
|  +---------------------------v---------------------------+  |
|  |               [ Business Logic Layer ]                |  |
|  |                 Usecases / Services                   |  |
|  |  - 「視聴ステータスを更新する」などの中心的なルール   |  |
|  |  - 他の層に依存せず、純粋なGoロジックのみを記述       |  |
|  +---------------------------+---------------------------+  |
|                              |                              |
|  +---------------------------v---------------------------+  |
|  |                 [ Data Access Layer ]                 |  |
|  |                     Repositories                      |  |
|  |  - データベースへのSQL発行 (sqlc使用)                 |  |
|  |  - 外部APIへのHTTPリクエスト                          |  |
|  +-------------+-----------------------------+-----------+  |
+----------------|-----------------------------|--------------+
                 |                             |
+----------------v------------+       +--------v--------------+
|     SQLite Database         |       |   External Services   |
|                             |       |                       |
|  - users                    |       |  - Annict API (作品)  |
|  - animes (キャッシュ)      |       |  - Discord / Google   |
|  - watch_statuses (記録)    |       |      (OAuth認証用)    |
+-----------------------------+       +-----------------------+
```

### アーキテクチャの解説

1. **Presentation Layer (ハンドラー):** ユーザーからのアクセスを受け付ける窓口。複雑な処理は行わず、リクエストの中身を確認して次の層へ橋渡しします。
2. **Business Logic Layer (ユースケース):** システムの中心的なルールを集約します。テストコードを最も厚く書くべき場所です。
3. **Data Access Layer (リポジトリ):** データベース（SQLite）や外部システム（Annict API）と直接やり取りをする層です。sqlc が自動生成したコードは主にここから呼び出されます。

### 2.1 ディレクトリ構成 (案)

```text
backend/
  cmd/
    server/
      main.go
  internal/
    handler/
    usecase/
    repository/
    domain/
    middleware/
    auth/
    config/
  db/
    schema.sql
    queries/
    generated/
  migrations/
frontend/
  src/
    api/
    components/
    pages/
    router/
    store/
docker-compose.yml
```

## 3. 技術スタック

研究室で代々受け継がれることを考慮し、過度な抽象化（マジック）を避け、シンプルで明示的な技術を選定します。

- **バックエンド:** Go
  - ルーティング: net/http (標準) または chi (薄いルーター)
  - DB操作: sqlc (型安全なSQLボイラープレート生成)
- **データベース:** SQLite (初期設定不要でOSSとしての導入ハードルを下げるため)
- **フロントエンド:** React (Vite) または Vue (Vite) によるSPA
- **外部API:** Annict API (GraphQL)
- **インフラ/配布形態:** Docker / Docker Compose

### 3.1 バージョン方針

- Go: 1.22 以上
- SQLite: 3.45 以上
- Node.js: 20 以上
- sqlc: 1.26 以上

## 4. データベース設計

1サーバー＝1グループとして稼働するため、テナント（組織）を分ける概念は持たず、シンプルな構成とします。

### 4.1 テーブル定義

**1. users テーブル**

ログインユーザーの情報を管理。

- id: TEXT PRIMARY KEY (ULID等)
- name: TEXT NOT NULL
- avatar_url: TEXT NOT NULL
- oauth_provider: TEXT NOT NULL (例: 'discord')
- oauth_id: TEXT NOT NULL
- created_at, updated_at: DATETIME

**追加制約**

- UNIQUE(oauth_provider, oauth_id)

**2. animes テーブル (キャッシュ)**

Annict APIから取得した作品情報を一時保存し、表示を高速化。

- id: INTEGER PRIMARY KEY (Annictのwork_id)
- title: TEXT NOT NULL
- image_url: TEXT NOT NULL
- created_at, updated_at: DATETIME

**追加フィールド**

- annict_raw: TEXT NOT NULL (Annict APIレスポンスのJSON)
- cache_expires_at: DATETIME NOT NULL

**3. watch_statuses テーブル**

誰がどのアニメをどういう状態にしているかを記録。

- id: TEXT PRIMARY KEY (ULID等)
- user_id: TEXT NOT NULL (users.id への外部キー、ON DELETE CASCADE)
- anime_id: INTEGER NOT NULL (animes.id への外部キー、ON DELETE CASCADE)
- status: TEXT NOT NULL (列挙: 'watching', 'watched', 'wanna_watch')
- created_at, updated_at: DATETIME
- **制約:** UNIQUE(user_id, anime_id) により重複登録を防止。

**追加インデックス**

- INDEX idx_watch_statuses_user_id (user_id)
- INDEX idx_watch_statuses_anime_id (anime_id)

### 4.2 SQLスキーマ例

```sql
CREATE TABLE IF NOT EXISTS users (
  id TEXT PRIMARY KEY,
  name TEXT NOT NULL,
  avatar_url TEXT NOT NULL,
  oauth_provider TEXT NOT NULL,
  oauth_id TEXT NOT NULL,
  created_at DATETIME NOT NULL,
  updated_at DATETIME NOT NULL,
  UNIQUE (oauth_provider, oauth_id)
);

CREATE TABLE IF NOT EXISTS animes (
  id INTEGER PRIMARY KEY,
  title TEXT NOT NULL,
  image_url TEXT NOT NULL,
  annict_raw TEXT NOT NULL,
  cache_expires_at DATETIME NOT NULL,
  created_at DATETIME NOT NULL,
  updated_at DATETIME NOT NULL
);

CREATE TABLE IF NOT EXISTS watch_statuses (
  id TEXT PRIMARY KEY,
  user_id TEXT NOT NULL,
  anime_id INTEGER NOT NULL,
  status TEXT NOT NULL CHECK (status IN ('watching', 'watched', 'wanna_watch')),
  created_at DATETIME NOT NULL,
  updated_at DATETIME NOT NULL,
  UNIQUE (user_id, anime_id),
  FOREIGN KEY (user_id) REFERENCES users(id) ON DELETE CASCADE,
  FOREIGN KEY (anime_id) REFERENCES animes(id) ON DELETE CASCADE
);

CREATE INDEX IF NOT EXISTS idx_watch_statuses_user_id ON watch_statuses(user_id);
CREATE INDEX IF NOT EXISTS idx_watch_statuses_anime_id ON watch_statuses(anime_id);
```

## 5. APIエンドポイント (設計案)

フロントエンドと通信するためのREST APIエンドポイントの基本設計です。詳細なスキーマはOpenAPI（Swagger）で別途定義することを推奨します。

### 5.1 共通仕様

- 認証: Cookieベースのセッション
- 形式: JSON
- 文字コード: UTF-8
- タイムゾーン: UTC
- エラー形式:

```json
{
  "error": {
    "code": "invalid_request",
    "message": "詳細メッセージ",
    "details": {"field": "name"}
  }
}
```

### 5.2 認証

- GET /api/auth/login/{provider}
  - Query: redirect_uri (任意)
  - Response: 302 リダイレクト
- GET /api/auth/callback/{provider}
  - Response: 302 /app へリダイレクト
- POST /api/auth/logout
  - Response: 204
- GET /api/auth/me
  - Response:

```json
{
  "id": "01HV...",
  "name": "ユーザー名",
  "avatar_url": "https://...",
  "created_at": "2026-04-17T12:00:00Z",
  "updated_at": "2026-04-17T12:00:00Z"
}
```

- **認証**
  - GET /api/auth/login/{provider}: OAuthプロバイダへのリダイレクト
  - GET /api/auth/callback/{provider}: OAuthのコールバック処理
  - GET /api/auth/me: ログイン中のユーザー情報取得
- **アニメ情報**
  - GET /api/animes?q={keyword}
    - Query: q (必須), page (任意), per_page (任意, 1-50)
    - Response:

```json
{
  "items": [
    {
      "id": 12345,
      "title": "作品名",
      "image_url": "https://...",
      "annict_raw": {"...": "..."}
    }
  ],
  "page": 1,
  "per_page": 20,
  "total": 200
}
```
- **ステータス管理**
  - GET /api/statuses
    - Query: page (任意), per_page (任意, 1-50)
    - Response:

```json
{
  "items": [
    {
      "id": "01HV...",
      "user": {"id": "01HV...", "name": "ユーザー名", "avatar_url": "https://..."},
      "anime": {"id": 12345, "title": "作品名", "image_url": "https://..."},
      "status": "watching",
      "created_at": "2026-04-17T12:00:00Z",
      "updated_at": "2026-04-17T12:00:00Z"
    }
  ],
  "page": 1,
  "per_page": 20,
  "total": 200
}
```

  - POST /api/statuses
    - Request:

```json
{
  "anime_id": 12345,
  "status": "watching"
}
```

    - Response: 200 (更新) / 201 (新規)

  - GET /api/users/{user_id}/statuses
    - Query: page (任意), per_page (任意, 1-50)

### 5.3 ステータス遷移ルール

- 同一ユーザー・同一作品は1件のみ。
- 既存レコードがある場合は更新扱い。
- 未知の status は 400。

## 6. デプロイメントと運用方針

OSSとして公開するため、利用者が簡単に環境構築できる仕組みを提供します。

1. **Docker Composeによる提供:**
   利用者は `docker-compose.yml` をダウンロードし、`docker-compose up -d` を実行するだけで、バックエンド、フロントエンド（静的ファイル配信）、データベース（SQLiteファイル作成）のすべてが立ち上がるように構成します。
2. **環境変数の設定:**
   `.env` ファイルにて、Annict APIのトークン、OAuthプロバイダのClient ID / Secret、セッションキーなどを設定できるようにします。
3. **マイグレーション:**
   SQLiteのファイルが作成された際、自動的に `schema.sql` が実行されテーブルが構築される仕組みを導入します。

### 6.1 環境変数一覧

```text
ANMIK_APP_ENV=production
ANMIK_BASE_URL=https://example.com
ANMIK_SESSION_SECRET=...
ANMIK_OAUTH_DISCORD_CLIENT_ID=...
ANMIK_OAUTH_DISCORD_CLIENT_SECRET=...
ANMIK_OAUTH_GOOGLE_CLIENT_ID=...
ANMIK_OAUTH_GOOGLE_CLIENT_SECRET=...
ANMIK_ANNICT_TOKEN=...
ANMIK_ANNICT_CACHE_TTL_HOURS=24
```

### 6.2 セッションとセキュリティ

- セッションはHTTP Only Cookieに保存。
- SameSite=Lax、Secureはproductionで必須。
- CSRFはダブルサブミットトークンを利用する。

### 6.3 Annict API連携方針

- 検索結果は`animes`にキャッシュし、TTLを過ぎた場合に再取得。
- `annict_raw`はJSON文字列として保存し、APIレスポンス構築に再利用する。
- 429/5xxはリトライ (指数バックオフ、最大3回)。

### 6.4 ログと監視

- アクセスログ、エラーログをstdoutへ出力。
- 500系はスタックトレースを記録する。

### 6.5 テスト方針

- Usecase層はユニットテストを必須。
- Repository層はSQLiteのインメモリDBで統合テスト。
