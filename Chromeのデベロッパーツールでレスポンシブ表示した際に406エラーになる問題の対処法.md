## 原因
Railsはデフォルトで最新ブラウザしか許可しないが、デベロッパーツールのレスポンシブ表示している際は古いブラウザだと認識されてしまう。

## 対処法
`app/controllers/application_controller.rb`に以下の記述を追加する。

```
  unless Rails.env.development?
      # 本番・ステージングでのみ最新ブラウザのみ許可
      allow_browser versions: :modern
  end
```

これでdevelop環境でのみ全てのブラウザが許可され、production環境やstaging環境では最新ブラウザのみを許可するようになります。