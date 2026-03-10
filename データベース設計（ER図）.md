## データベース設計
以下のER図に基づいて構築。

```mermaid
erDiagram
  %% ======= リレーション =======
  %% ユーザー
  USERS ||--o{ EVENTS : "複数のイベントを持つ"
  USERS ||--o{ EVENT_FAVORITES : "お気に入りイベント情報<br>（中間テーブル）"
  USERS ||--o{ PERFORMANCE_FAVORITES : "お気に入り出演情報<br>（中間テーブル）"

  %% イベント
  EVENT_NAME_TAGS ||--o{ EVENTS : "イベント名をタグとして登録する"
  EVENTS ||--o{ STAGES : "複数のステージを持つ"
  EVENTS ||--o{ DAYS : "複数の日付を持つ"
  EVENTS ||--o{ PERFORMERS : "複数の出演者を持つ"
  EVENTS ||--o{ EVENT_FAVORITES : "お気に入りイベント情報<br>（中間テーブル）"

  %% ステージ
  STAGE_NAME_TAGS ||--o{ STAGES : "ステージ名をタグとして登録する"
  STAGES ||--o{ PERFORMANCES : "出演情報<br>（中間テーブル）"

  %% 日付
  DAYS ||--o{ PERFORMANCES : "出演情報<br>（中間テーブル）"

  %% 出演者
  PERFORMER_NAME_TAGS ||--o{ PERFORMERS : "出演者名をタグとして登録する"
  PERFORMERS ||--o{ PERFORMANCES : "出演情報<br>（中間テーブル）"
  PERFORMANCES ||--o{ PERFORMANCE_FAVORITES : "お気に入り出演情報<br>（中間テーブル）"

  %% ======= エンティティ =======
  %% ユーザー
  USERS {
    bigint id PK
    string username UK
    string name
    text description
    string provider
    string uid
    string email
    string encrypted_password
    datetime remember_created_at
    datetime reset_password_sent_at
    string reset_password_token
    datetime created_at
    datetime updated_at
  }

  %% イベント名タグ
  EVENT_NAME_TAGS {
    bigint id PK
    string name UK
    datetime created_at
    datetime updated_at
  }

  %% ステージ名タグ
  STAGE_NAME_TAGS {
    bigint id PK
    string name UK
    datetime created_at
    datetime updated_at
  }

  %% 出演者名タグ
  PERFORMER_NAME_TAGS {
    bigint id PK
    string name UK
    datetime created_at
    datetime updated_at
  }

  %% イベント
  EVENTS {
    bigint id PK "主キー"
    string event_key UK "一意のイベントキー"
    bigint user_id FK "ユーザーの外部キー"
    bigint event_name_tag_id FK "タグの外部キー"
    boolean is_published "公開フラグ"
    text description "説明"
    datetime created_at "作成日"
    datetime updated_at "更新日"
  }

  %% ステージ
  STAGES {
    bigint id PK
    bigint event_id FK
    bigint stage_name_tag_id FK
    text description
    string address
    integer position
    datetime created_at
    datetime updated_at
  }

  %% 日付
  DAYS {
    bigint id PK
    bigint event_id FK
    date date
    datetime created_at
    datetime updated_at
  }

  %% 出演者（プロフィールのみ）
  PERFORMERS {
    bigint id PK
    bigint event_id FK
    bigint performer_name_tag_id FK
    text description
    string website_url
    datetime created_at
    datetime updated_at
  }

  %% 出演情報（中間テーブル）
  PERFORMANCES {
    bigint id PK "主キー"
    bigint performer_id FK "出演者（Not Null）"
    bigint stage_id FK "ステージ"
    bigint day_id FK "日付"
    time start_time "開始時刻"
    time end_time "終了時刻"
    integer duration "出演時間（自動計算）"
    datetime created_at "作成日時（Not Null）"
    datetime updated_at "更新日時（Not Null）"
  }

  %% お気に入りイベント情報<br>（中間テーブル）
  EVENT_FAVORITES {
    bigint id PK
    bigint user_id FK
    bigint event_id FK
    datetime created_at
    datetime updated_at
  }

  %% お気に入り出演情報<br>（中間テーブル）
  PERFORMANCE_FAVORITES {
    bigint id PK
    bigint user_id FK
    bigint performance_id FK
    datetime created_at
    datetime updated_at
  }
```

## 現在のschema.rb
- https://github.com/yyoshidaweb/minnanotimetable/blob/main/db/schema.rb