## 手順
以下を実行してローカルPCのgemを最新化しておく
```
bundle install --gemfile /プロジェクトフォルダのパス/Gemfile
```

以下を実行する。
```
bin/rails tailwindcss:upgrade
```

> [!NOTE]
> 独自で作成したCSSファイルを読み込む場合は以下のように相対パスで指定する必要があります。\
> `app/assets/tailwind/application.css`
> ```
> @import "../stylesheets/独自.css";
> ```

## 参考
* [Rails/TailwindCSS\-Rails](https://github.com/rails/tailwindcss-rails?tab=readme-ov-file#upgrading-your-application-from-tailwind-v3-to-v4) 