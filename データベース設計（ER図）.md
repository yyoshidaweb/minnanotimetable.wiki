## データベース設計
以下のER図に基づいて構築。

```mermaid
erDiagram
  %% ======= リレーション =======
  EventNameTag ||--o{ Event : "イベント名タグ登録"
  StageNameTag ||--o{ Stage : "ステージ名タグ登録"
  PerformerNameTag ||--o{ Performer : "出演者名タグ登録"

  Event ||--o{ Stage : "ステージ"
  Event ||--o{ Day : "日付"

  Stage ||--o{ Performance : "出演情報（中間テーブル）"

  Day ||--o{ Performance : "出演情報（中間テーブル）"

  Performer ||--o{ Performance : "出演情報（中間テーブル）"

  %% ======= タグ類 =======
  EventNameTag {
    bigint id PK
    string name
    datetime created_at
    datetime updated_at
  }

  StageNameTag {
    bigint id PK
    string name
    datetime created_at
    datetime updated_at
  }

  PerformerNameTag {
    bigint id PK
    string name
    datetime created_at
    datetime updated_at
  }

  %% ======= イベント構造 =======
  Event {
    bigint id PK
    bigint user_id FK
    bigint event_name_tag_id FK
    text description
    datetime created_at
    datetime updated_at
  }

  Stage {
    bigint id PK
    bigint event_id FK
    bigint stage_name_tag_id FK
    text description
    string address
    datetime created_at
    datetime updated_at
  }

  Day {
    bigint id PK
    bigint event_id FK
    date date
    datetime created_at
    datetime updated_at
  }

  %% ======= 出演者（プロフィールのみ） =======
  Performer {
    bigint id PK
    bigint performer_name_tag_id FK
    text description
    string url
    datetime created_at
    datetime updated_at
  }

  %% ======= 出演情報 =======
  Performance {
    bigint id PK
    bigint performer_id FK
    bigint stage_id FK
    bigint day_id FK
    time start_time
    time end_time
    text notes
    datetime created_at
    datetime updated_at
  }
```