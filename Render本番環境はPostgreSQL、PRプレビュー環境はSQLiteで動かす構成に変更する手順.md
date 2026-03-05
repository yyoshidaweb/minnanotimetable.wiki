[issue #329](https://github.com/yyoshidaweb/minnanotimetable/issues/327) ではRenderのPRプレビュー環境が本番DBを使用してしまう事故を防ぐため、
本番環境はPostgreSQL、PRプレビュー環境はSQLiteを使用する構成に変更した。

PRプレビューかどうかの判定は Renderが自動で設定する環境変数 `IS_PULL_REQUEST` を使用する。



# 実施手順

## 1. RenderのDATABASE_URLをリネーム

Renderは `DATABASE_URL` を自動設定するが、
Railsは DATABASE_URLをdatabase.ymlより優先して使用する。

そのため、Renderの環境変数を以下に変更する。

```
DATABASE_URL
↓
PRODUCTION_DATABASE_URL
```

Render Dashboard
→ Web Service → Environment → Environment Variables

で変更する。



## 2. database.yml を修正

`IS_PULL_REQUEST` を使ってDBを切り替える。

```
production:
  <% if ENV["IS_PULL_REQUEST"] == "true" %>
  primary:
    <<: *default
    database: tmp/preview.sqlite3
  cache:
    <<: *default
    database: tmp/preview_cache.sqlite3
    migrations_paths: db/cache_migrate
  queue:
    <<: *default
    database: tmp/preview_queue.sqlite3
    migrations_paths: db/queue_migrate
  cable:
    <<: *default
    database: tmp/preview_cable.sqlite3
    migrations_paths: db/cable_migrate
  <% else %>
  primary:
    url: <%= ENV["PRODUCTION_DATABASE_URL"] %>
  cache:
    url: <%= ENV["PRODUCTION_DATABASE_URL"] %>
    migrations_paths: db/cache_migrate
  queue:
    url: <%= ENV["PRODUCTION_DATABASE_URL"] %>
    migrations_paths: db/queue_migrate
  cable:
    url: <%= ENV["PRODUCTION_DATABASE_URL"] %>
    migrations_paths: db/cable_migrate
  <% end %>
```



## 3. PRを作成してPreview環境を確認

Preview環境のRailsコンソールで確認。

Railsコンソール開始
```
bin/rails console
```

SQLiteかPostgreSQLのどちらを確認
```
ActiveRecord::Base.connection.adapter_name
```

結果が、

```
SQLite
```

になれば成功。



## 4. 本番環境の確認

本番環境のRailsコンソール。

```
ActiveRecord::Base.connection.adapter_name
```

結果が、

```
PostgreSQL
```

になれば成功。

---

# 補足（ハマったポイント）

## RailsはDATABASE_URLを最優先する

Railsは `database.yml` よりも DATABASE_URLを優先する仕様になっている。

参考
[Rails アプリケーションを設定する \- Railsガイド](https://railsguides.jp/v6.0/configuring.html#%E6%8E%A5%E7%B6%9A%E8%A8%AD%E5%AE%9A)

そのため、以下のように `database.yml` に条件分岐を書いても

```
<% if ENV["IS_PULL_REQUEST"] == "true" %>
SQLite
<% else %>
PostgreSQL
<% end %>
```

`DATABASE_URL` が存在すると 必ずPostgreSQLが使用されてしまう。



## 最終的な解決方法

解決方法はシンプルで、

```
DATABASE_URL
↓
PRODUCTION_DATABASE_URL
```

に名称変更することで

* RailsがDATABASE_URLを参照できない
* database.ymlの条件分岐が有効になる

という状態を作る。



## この構成のメリット

PRプレビュー環境が

```
本番DB
```

に接続してしまう事故を防げる。

結果として

- 本番 → PostgreSQL
- Preview → SQLite

という 安全な構成になる。