## 手順

## 1. モーダルの基本構成（Turbo Frame）

1. 共通レイアウト（または各ページ）に空の受け皿として `turbo_frame_tag "modal"` を配置する
2. モーダルで開きたいリンクに `data: { turbo_frame: "modal" }` を指定する
3. モーダル用ページ（例：new / edit）を通常のHTMLとして作成する



## 2. モーダルの見た目と配置

4. モーダル内の最外側に `fixed inset-0` + 半透明背景を配置する
5. モーダル本体は中央寄せ（flex + items-center + justify-center）で表示する



## 3. モーダルのクローズ処理（Stimulus）

6. モーダル背景と本体を含む要素に `data-controller="modal"` を付与する
7. 「×」ボタンに `data-action="click->modal#close"` を指定する
8. Stimulus controller（modal_controller.js）を作成する
9. `close()` メソッドで `this.element.closest("turbo-frame").innerHTML = ""` を実行する
10. 背景クリックでも閉じたい場合は、背景要素にも `click->modal#close` を指定する
11. モーダル本体には `event.stopPropagation()` でクリック伝播を防ぐ



## 4. 作成・更新後の挙動（Turbo Stream）

12. create / update 成功時は `redirect_to` を行わない
13. 代わりに `create.turbo_stream.erb` を作成する
14. `<%= turbo_stream.update "modal", "" %>` でモーダルを閉じる
15. 必要に応じて他要素（select等）を `turbo_stream.update` で即時更新する（コントローラーで`@stages`や`@performers`をビューに渡す）



## 5. 設計上の注意点とメリット

16. Turbo Stream 側では「作成したモデル自身のID」を使ってUI反映する
17. フォーム途中状態（@performance 等）には依存しない
18. これによりページ遷移せず作成 → 即反映 → モーダルクローズが実現できる
19. 通常遷移とモーダル遷移を同一ビューで共存させられる
20. 入力途中状態を保持したまま関連マスタを追加でき、UXが大幅に向上する





---



## 6. 詰まったポイントと実際の解消方法

### 6.1 モーダルを閉じても「背景だけ残る」

**発生した現象**

* 「×」ボタンは反応する
* モーダル本体は消えるが、黒い半透明背景だけが残る

**原因**

* モーダルの「中身」ではなく、背景を含む要素を空にしていなかった

**実際に効いた対処**

* 背景を含む要素全体を `turbo-frame` の中に入れる
* `this.element.closest("turbo-frame").innerHTML = ""` で frame 全体を空にする



### 6.2 一度目はモーダルで開くが、二度目はページ遷移してしまう

**発生した現象**

* 初回は `turbo_frame="modal"` で正しくモーダル表示
* クローズ後、同じリンクをクリックすると通常遷移になる

**原因**

* Turbo Stream で `turbo_frame` 自体を消してしまっていた
* モーダルの「受け皿」がDOMから消えていた

**実際に効いた対処**

* レイアウト側に常に存在する
  `turbo_frame_tag "modal"` を配置
* Turbo Stream では frame を消さず
  `<%= turbo_stream.update "modal", "" %>` で中身だけを空にする



### 6.3 「×」ボタンを押しても何も起きない（ログも出ない）

**発生した現象**

* click イベントが発火しない
* console.log も出ない

**原因**

* Stimulus controller が正しくロードされていなかった
* controller 名と `data-controller` が一致していなかった

**実際に効いた対処**

* `rails g stimulus modal` で controller を作り直す
* `data-controller="modal"` と
  `modal_controller.js` の命名を一致させる
* `connect()` を一度ログ出力して動作確認



### 6.4 Turbo Stream で select を更新したが選択状態にならない

**発生した現象**

* 選択肢は更新される
* しかし新規作成したステージが selected にならない

**原因**

* `selected_stage` に `@performance.stage_id` を渡していた
* モーダル内作成のため `@performance` が nil / 古い状態だった

**実際に効いた対処**

* Turbo Stream 側で **作成したモデル自身のID** を直接使う

```erb
<%= turbo_stream.update "stage_select" do %>
  <%= render "performances/stage_select",
        stages: @stages,
        selected_stage: @stage.id %>
<% end %>
```



### 6.5 フォーム状態を期待すると破綻する

**発生した現象**

* `@performance` を前提に partial を再利用しようとしてエラー
* `collection_select` が nil で落ちる

**原因**

* Turbo Stream は「別リクエスト」
* フォームのインスタンスは引き継がれない

**実際に効いた対処**

* Turbo Stream 更新では

  * フォームオブジェクトに依存しない
  * 必要な値（stages / selected_id）のみ渡す設計に変更



---



## モーダル前提フォームを通常遷移でも使えるようにする手順（詰まったポイント中心）

1. フォーム自体は **モーダル専用にせず共通化**（`_form.html.erb` はそのまま使用）
2. `new.html.erb` で **`turbo_frame_request?` によって描画だけを分岐**する
   （モーダル時はラッパー付き、通常時は素のフォーム）
3. コントローラーでは **Turbo / HTML の分岐を `respond_to` に集約**する
4. `format.turbo_stream` と `format.html { redirect_to ... }` を必ず両方書く
5. フォーム送信時、**通常遷移でも Turbo が有効なままだとリダイレクトされない**
6. そのため `form_with` に
   `data: { turbo: turbo_frame_request? }` を指定する
7. モーダル経由のみ Turbo を有効化し、通常遷移では Turbo を無効化できる
8. これにより **モーダル：即時反映＋クローズ / 通常：redirect** が両立する
9. ビュー分岐だけで解消でき、コントローラーは汚れない
10. 「HTMLで遷移しない」問題の原因は **Turboが無意識に効いていたこと**だった



---

## この構成を選んだ理由（なぜ redirect しないか）

* タイムテーブル作成中に、出演者・ステージ等の不足に気づくケースが多い

* 通常の `redirect_to` ではフォーム入力途中の状態が失われてしまう

* 入力のやり直しは作業効率・UXを大きく下げる

* 今回の目的は
  **「作業を中断せず、その場で不足データを補完すること」**

* そのため、作成・編集成功後にページ遷移する設計は不適切と判断

* Turbo Frame + モーダルを使い、補助作業をページ内で完結させる

* 成功時は `redirect_to` を行わず

* `create.turbo_stream.erb` で必要なDOMのみを更新する

* モーダルを閉じ、select等を即時反映する

* この構成により

  * フォーム入力状態を保持したまま作業継続できる
  * ユーザーが現在地を見失わない
  * タイムテーブル作成を一連の流れとして完結できる

* CRUD操作より「作業体験」を重視する画面では、この設計が適している