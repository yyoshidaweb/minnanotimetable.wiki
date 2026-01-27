これは、 [issue #216](https://github.com/yyoshidaweb/minnanotimetable/issues/216) 実施時のメモです。

### 1. 前提

* Stage モデルに `position: integer` カラムを追加済み
* 並び替えは「専用ページで編集 → 保存して反映」方式を採用

---

### 2. ルーティング

* `stages` に並び替え専用アクションを追加

  * `GET /events/:event_key/stages/sort`（並び替え画面）
  * `PATCH /events/:event_key/stages/update_sort`（保存処理）

---

### 3. コントローラー

* `sort`：並び替え用に stages を `position` 昇順で取得
* `update_sort`：

  * `params[:stage_ids]` を順番にループ
  * index を使って `position` を一括更新
  * 更新後は通常のステージ一覧へリダイレクト

---

### 4. ビュー（並び替えページ）

* `ul` + `li` 構造のまま実装
* 各 `li` に `data-id="<stage.id>"` を付与
* 並び順送信用に `hidden_field_tag "stage_ids[]"` を使用
* ドラッグ用ハンドル要素を右端に配置

---

### 5. SortableJS 導入（importmap）

* `bin/importmap pin sortablejs` を実行
* Stimulus コントローラーで初期化

```js
    connect() {
        this.sortable = Sortable.create(this.element, {
            animation: 150, // 並び替え時のアニメーション
            handle: ".stage-handle", // ドラッグ可能な部分を指定
            scroll: true,              // 自動スクロール有効
            scrollSensitivity: 120,     // 端から何pxで反応するか
            scrollSpeed: 10,           // スクロール速度
            scrollContainer: this.element, // スクロールさせるコンテナ
            forceFallback: true,        // フォールバックモードを強制的に有効化
        })
    }
```

---

### 6. UI・レイアウト

* ページ全体は `h-svh`
* 並び替え対象リストのみをスクロール領域に設定
* 保存ボタンはリスト外に固定配置

---

### 7. 注意点

* 並び替えは自動保存せず、明示的な「保存」ボタンで確定
