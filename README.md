# COACHTECH 書籍レビューアプリ「BookShelf」（

書籍の管理やレビュー、お気に入り、いいね登録、ジャンル分類、ランキング機能、読書計画・リマインダー通知・読書レポート、および Sanctum 認証や FormRequest / ApiResource を備えた API を提供する書籍レビューアプリケーションです。

## 作成者

遠山　弘乃　（とおやま　ひろの）

## 使用技術

- PHP 8.x（開発環境: PHP 8.5 / Sail）
- Laravel 10.x
- MySQL 8.4
- Docker / Laravel Sail
- Vite / Tailwind CSS 3.4
- Laravel Fortify（認証）
- Laravel Sanctum（API認証）
- phpMyAdmin

## 開発環境・URL

- OS: WSL2 (Ubuntu 24.04.3 LTS)
- アプリケーション: http://localhost
- phpMyAdmin: http://localhost:8080

## ER図

```mermaid
erDiagram
    users {
        bigint_unsigned id PK
        varchar_255 name
        varchar_255 email UK
        timestamp email_verified_at
        varchar_255 password
        varchar_100 remember_token
        timestamp created_at
        timestamp updated_at
    }

    genres {
        bigint_unsigned id PK
        varchar_255 name UK
        timestamp created_at
        timestamp updated_at
    }

    books {
        bigint_unsigned id PK
        bigint_unsigned user_id FK
        varchar_255 title
        varchar_255 author
        varchar_13 isbn UK
        date published_date
        text description
        varchar_255 image_url
        timestamp created_at
        timestamp updated_at
    }

    book_genre {
        bigint_unsigned id PK
        bigint_unsigned book_id FK
        bigint_unsigned genre_id FK
        timestamp created_at
        timestamp updated_at
    }

    reviews {
        bigint_unsigned id PK
        bigint_unsigned user_id FK
        bigint_unsigned book_id FK
        tinyint rating
        text comment
        timestamp created_at
        timestamp updated_at
    }

    favorites {
        bigint_unsigned id PK
        bigint_unsigned user_id FK
        bigint_unsigned book_id FK
        timestamp created_at
        timestamp updated_at
    }

    review_likes {
        bigint_unsigned id PK
        bigint_unsigned user_id FK
        bigint_unsigned review_id FK
        timestamp created_at
        timestamp updated_at
    }

    reading_plans {
        bigint_unsigned id PK
        bigint_unsigned user_id FK
        bigint_unsigned book_id FK
        date target_date
        timestamp completed_at
        varchar_50 status
        timestamp created_at
        timestamp updated_at
    }

    notifications {
        char_36 id PK
        varchar_255 type
        varchar_255 notifiable_type
        bigint_unsigned notifiable_id
        text data
        timestamp read_at
        timestamp created_at
        timestamp updated_at
    }

    users ||--o{ books : "registers"
    users ||--o{ reviews : "writes"
    users ||--o{ favorites : "likes_book"
    users ||--o{ review_likes : "likes_review"
    users ||--o{ reading_plans : "plans"
    users ||--o{ notifications : "receives"
    books ||--o{ book_genre : "has"
    genres ||--o{ book_genre : "has"
    books ||--o{ reviews : "has"
    books ||--o{ favorites : "has"
    books ||--o{ reading_plans : "has"
    reviews ||--o{ review_likes : "has"
    
```

## 環境構築手順

1.  **リポジトリのクローンと移動**

    ```bash
    git clone <リポジトリURL>
    cd bookshelf-app
    ```

2. **.env ファイルの作成と設定**

    `.env.example` をコピーして` .env` を作成します。

    ```bash
    cp .env.example .env
    ```

    `.env` ファイル内のDB接続情報がSail向けになっているか確認します。`.env.example` のデフォルト値はSail向けではないため、以下のように変更してください。

    ```ini
    DB_CONNECTION=mysql
    DB_HOST=mysql
    DB_PORT=3306
    DB_DATABASE=bookshelf_app
    DB_USERNAME=sail
    DB_PASSWORD=password
    ```

3. **Laravel Sailの起動**

    以下のコマンドでDockerコンテナを起動します。
    ```bash
    ./vendor/bin/sail up -d
    ```

    エイリアスの設定（推奨）
    毎回 `./vendor/bin/sail` と入力するのは手間なので、エイリアスを設定すると便利です。
    ```bash
    alias sail='[ -f sail ] && bash sail || bash vendor/bin/sail'
    ```

4. **依存パッケージのインストールとキー生成**

    ```bash
    sail composer install
    sail artisan key:generate
    sail npm install
    sail npm run build
    ```

5. **データベースのマイグレーションと初期データ投入**
    以下のコマンドでテーブルを作成し、ダミーデータを投入します。

    ```bash
    sail artisan migrate:fresh --seed
    ```
    ※データベースの接続エラーが起きた場合は、一度以下のコマンドでコンテナを初期化してください。
    ```bash
        sail down -v
        sail up -d //コマンド実行後にSQLコンテナが立ち上がるまで時間がかかります。30秒ほどお待ちください。
        sail artisan migrate:fresh --seed
    ```
6. **日次リマインダーコマンドとスケジューラ**
    - 手動実行: `sail artisan reading-plans:remind`
    - スケジュール実行（毎日 09:00 JST）: `sail artisan schedule:run`（本番/常時稼働時は cron から `php artisan schedule:run` を毎分実行）

7. **フロントエンドのビルド**

    ```bash
    sail npm install
    sail npm install alpinejs
    sail npm install -D tailwindcss@^3.4.0 @tailwindcss/forms postcss autoprefixer
    ```
    （Tailwind CSS本体と、フォーム用デザインパーツ、ブラウザ自動調整ツールを一括でインストールします）

    ```bash
    sail npx tailwindcss init -p
    sail npm run dev
    ```
    `npm run dev` は開発中、常に起動したままにしてください。

7. **アプリケーションへのアクセス**

    ブラウザで http://localhost にアクセスします。

## テスト実行

```bash
sail artisan test
```
カバレッジ付きで実行する場合:
```bash
sail artisan test --coverage
```

## 機能一覧

- ユーザー認証機能（会員登録・ログイン・ログアウト）※Laravel Fortify
- 書籍管理機能（一覧表示・詳細表示・新規登録・編集・削除）
- ジャンル管理機能（一覧表示・詳細表示・新規登録・編集）
- レビュー機能（投稿・編集）
- お気に入り機能（登録・解除のトグル）
- いいね機能（レビューへのいいね登録・解除のトグル）
- ランキング機能（レビュー平均評価TOP10の表示）
- 読書計画管理（作成・編集・削除・完了処理・ステータス絞り込み・`ReadingPlanStatus` Enum・日次リマインダーバッチによる期限前/当日/期限超過通知と `overdue` 自動更新）
- マイ読書レポート（基本統計・評価分布・高評価書籍 TOP5・ジャンル別評価傾向 TOP5）
- 通知機能（通知一覧表示・既読更新・未読件数表示）
- API 機能（`/api/v1`、Laravel Sanctum 認証、FormRequest / ApiResource）

## バリデーションルール概要
- 書籍登録・更新: `title`（必須・文字列・最大255文字）、`author`（必須・文字列・最大255文字）、`isbn`（必須・13桁数字・一意）、`published_date`（必須・日付）、`description`（任意・文字列・最大1000文字）、`image_url`（任意・URL・最大255文字）、ジャンル指定（配列・存在チェック）
- レビュー投稿・更新: `rating`（必須・整数・1〜5）、コメント項目（任意・文字列・文字数制限）
- ジャンル登録・更新: `name`（必須・文字列・最大50文字・一意）
- 認証: メールアドレス・パスワード（ログイン時は8文字以上、登録時は確認用一致）

## APIエンドポイント一覧

 認証不要の公開APIです。全エンドポイントは `/api/v1` プレフィックス配下に定義されています。

| HTTPメソッド | URI | 概要 | 認証 |
|---|---|---|---|
| GET | /api/v1/books | 書籍一覧を取得する（検索・ページネーション付き） | 不要 |
| GET | /api/v1/books/{book} | 書籍詳細を取得する | 不要 |
| POST | /api/v1/login | ログインしてAPIトークンを発行する | 不要 | 
| POST | /api/v1/books | 書籍を新規登録する | auth:sanctum |
| PUT / PATCH | /api/v1/books/{book} | 書籍を更新する | auth:sanctum |
| DELETE | /api/v1/books/{book} | 書籍を削除する | auth:sanctum |
| POST | /api/v1/logout | ログアウトする（現在のトークンを無効化） | auth:sanctum | 
