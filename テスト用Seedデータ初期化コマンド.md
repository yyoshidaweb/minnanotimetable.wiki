## コマンド

> [!CAUTION]
> 絶対に本番環境では実行しないでください。
### ローカル開発環境
```
bin/rails db:drop db:create db:migrate db:seed
```

### ステージング環境
```bash
bin/rails db:drop db:create db:schema:load db:seed
```