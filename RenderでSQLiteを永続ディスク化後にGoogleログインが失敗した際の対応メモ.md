これは、 [issue #273](https://github.com/yyoshidaweb/minnanotimetable/issues/273) 実施時のメモです。

## 対応

1. 永続ディスクを `/opt/render/project/src/storage` にマウント
1. ログイン時に 500 エラー発生
1. ログで `Schema migrations table does not exist yet.` を確認
1. `ls storage` で `production.sqlite3` の存在を確認
1. `db:migrate:status` 実行 → migration未実行を確認
1. Pre-deployで `db:migrate` を実行していたことを確認
1. RenderではPre-deployは別コンテナで実行されると理解
1. 永続ディスクは本番コンテナにのみマウントされると判明
1. Pre-deployでのmigrateは永続化されないと理解
1. Build CommandからDB系処理を削除
1. `db:schema:load` を廃止（本番でのデータ消失リスク回避）
1. Start Commandに `bin/rails db:migrate` を追加
1. Start Command例： `bin/rails db:migrate && bundle exec puma ...`
1. 再デプロイ実施
1. `db:migrate:status` で全て `up` を確認
1. Googleログイン成功を確認
1. 原因は「migrationが永続ディスクに反映されていなかった」こと
1. SQLite + RenderではStart Commandでmigrateが安全
1. 本番環境では `db:migrate` を使用し、`db:schema:load` は使用しない