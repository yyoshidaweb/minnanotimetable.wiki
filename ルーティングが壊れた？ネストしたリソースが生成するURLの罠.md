これは、 [issue #115](https://github.com/yyoshidaweb/minnanotimetable/issues/115) 実施時のメモです
## ネストされたリソースで `event_key` が取得できない問題について

### 概要

`event_key` を URL パラメータとして受け取ることを想定していましたが、実際には Rails のネストされたリソースの仕様により、`params[:event_key]` ではなく `params[:event_event_key]` が渡されていました。そのため、正しい URL でアクセスしてもパラメーターが認識されず、イベントが取得できない問題が発生していました。

### なぜ `event_event_key` になるのか

Rails ではネストされたリソースで独自パラメータ（例：`event_key`）を使うと、以下のように「モデル名 + カラム名」の形式でパラメータ名が自動生成されます。

* `event` の `event_key` → `event_event_key`
* 仮に `id` であれば → `event_id` となり、この場合は違和感がありません

このため、URL 自体は正しくても、コントローラー側で `params[:event_key]` を参照していると値が取得できません。

### 問題となったコード例

```rb
# ログインユーザーが持つイベントのみ取得するフィルタ（見つからない場合は404エラー）
def set_event
  @event = current_user.events.find_by!(event_key: params[:event_key])  # ← ここが params[:event_key] を期待していた
end
```

### 修正例
```rb
# ログインユーザーが持つイベントのみ取得するフィルタ（見つからない場合は404エラー）
def set_event
  @event = current_user.events.find_by!(event_key: params[:event_event_key])  # ← ここを params[:event_event_key] に修正
end
```

Rails の仕様上、ネストされたリソースで `event_key` を使うと `params[:event_event_key]` に値が入るため、このままではイベントを取得できません。

## 参考
* [Rails のルーティング \- Railsガイド #ネストしたリソース](https://railsguides.jp/routing.html#%E3%83%8D%E3%82%B9%E3%83%88%E3%81%97%E3%81%9F%E3%83%AA%E3%82%BD%E3%83%BC%E3%82%B9)