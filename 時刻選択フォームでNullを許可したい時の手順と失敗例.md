これは [issue #118](https://github.com/yyoshidaweb/minnanotimetable/issues/118) 実施時のメモです。

## 手順

* DB カラム（`start_time`, `end_time`）は **null 許可** にする
* フォームでは `time_select` を使わず **hour / minute 分離 select** を使う
* **View Helper** で hour / minute の選択肢を生成する（5分刻みなどを集中管理）
* `include_blank: "未定"` を指定して「未定」を表現する
* モデルに **仮想属性** を定義する

  ```ruby
  attr_accessor :start_time_hour, :start_time_minute, :end_time_hour, :end_time_minute
  ```
* controller の `performance_params` で hour / minute から `Time` を組み立てる
* hour または minute が空なら `start_time / end_time` は **nil** にする
* モデルで「片方だけ入力」を禁止するバリデーションを追加する

  ```ruby
  validate :start_time_complete, if: -> { start_time_hour.present? || start_time_minute.present? }
  ```
* **両方未入力の場合は未定として OK** にする
* `start_time && end_time` がある場合のみ大小比較・duration 計算を行う
* エラー時は controller で **仮想属性を復元**し、選択値を保持する


---


## 失敗例：`time_select` を使うと詰む理由（体験談）

1. `time_select` は **hour / minute だけでなく日付も内部的に生成**する
2. その結果、フォームで未選択にしても

   * `2000-01-01 00:00:00` のような **Time オブジェクトが必ず作られる**
3. Rails 側では

   * 「ユーザーが選んだ」のか
   * 「time_select が勝手に補完した」のか
     を **区別できない**
4. `""` を送っても `nil` ではなく **Time としてパースされる**
5. `return if start_time.blank?` では防げない（blank ではないため）
6. `before_validation` で nil に戻そうとしても

   * すでに Time が生成済みで **完全に手遅れ**
7. 「未定」を表現しようとすると

   * DB保存
   * バリデーション
   * 表示
     のすべてが破綻する
8. **結論：time_select で null 許可の時刻入力は設計的に不可能**
9. 解決策は

   * hour / minute を **完全に分離した select**
   * controller で明示的に `nil` を作る
     しかない