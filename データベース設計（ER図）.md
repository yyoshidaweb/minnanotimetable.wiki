## データベース設計
以下のER図に基づいて構築。

```mermaid
erDiagram
    USERS {
        string id PK "主キー"
        string username UK "ユニーク"
        string email UK "ユニーク"
        string password "ハッシュ化"
    }

    TIMETABLES {
        string id PK "主キー"
        string user_id FK "外部キー(USERS.id)"
        string name "タイトル"
        string description "説明"
        boolean is_published "公開フラグ"
        datetime created_at "作成日時"
        datetime updated_at "更新日時"
    }

    STAGES {
        string id PK "主キー"
        string timetable_id FK "外部キー(TIMETABLES.id)"
        string name "ステージ名"
        string description "説明"
        string address "住所"
    }

    ARTISTS {
        string id PK "主キー"
        string timetable_id FK "外部キー(TIMETABLES.id)"
        string stage_id FK "外部キー(STAGES.id)"
        string name "アーティスト名"
        string start_time "開始時間"
        string end_time "終了時間"
        string description "説明"
    }

    USERS ||--o{ TIMETABLES : "作成"
    TIMETABLES ||--o{ STAGES : "持つ"
    TIMETABLES ||--o{ ARTISTS : "持つ"
    STAGES ||--o{ ARTISTS : "関連"
```