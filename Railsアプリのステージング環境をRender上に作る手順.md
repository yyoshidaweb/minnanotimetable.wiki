## データベース設定
config/database.yml にステージング用設定を追加する。

```yml
# ステージング環境
staging:
  primary:
    <<: *default
    database: storage/staging.sqlite3
  cache:
    <<: *default
    database: storage/staging_cache.sqlite3
    migrations_paths: db/cache_migrate
  queue:
    <<: *default
    database: storage/staging_queue.sqlite3
    migrations_paths: db/queue_migrate
  cable:
    <<: *default
    database: storage/staging_cable.sqlite3
    migrations_paths: db/cable_migrate
```

## マイグレーション
ローカル開発環境で以下のコマンドを実行し、`schema.rb`を作成する。
```bash
db:migrate
```

## `master.key`を作成する
以下のコマンドを実行し、`master.key`を作成する。
```bash
bin/rails credentials:edit
```
> [!WARNING]
> 上記コマンドで作成された`config/credentials.yml.enc`と`config/master.key`は絶対にエディタで直接編集せず、コマンドのみで作成するように注意してください。\
> 参考：[困ったときのヒント集 \- Railsチュートリアル](https://railstutorial.jp/help#deploy-error)


## Render Webサービス作成

1. Render にログインしWeb Serviceを作成
2. リポジトリを選択
3. ブランチに `main` を指定
4. 環境変数設定
   - `RAILS_ENV=staging`
   - `RAILS_MASTER_KEY=<ローカルで生成した master.key の値>`
5. Build Command
以下のように修正する。
```bash
bundle install && bundle exec rake assets:precompile && bundle exec rake assets:clean && bin/rails db:schema:load && bin/rails db:seed
```

6. Start Command
以下のように修正する。
```bash
bundle exec puma -t 5:5 -p ${PORT:-3000} -e ${RAILS_ENV}
```

7. デプロイ
Renderでデプロイを実行する。


---