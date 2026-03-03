## ブランチ運用

- `main` ブランチのみを唯一長期ブランチとして使用
- 他ブランチ（feature/xxxなど）はプルリクエスト経由で `main` にマージ

## デプロイ運用
### 1. プルリクエスト作成
PRプレビュー環境（使い捨てのステージング）が作成される。\
PRプレビュー環境はRenderの [Pull Request Previews](https://render.com/docs/service-previews) 機能を利用し、以下のフローで本番環境同様のテストを実施する

1. プルリクエスト作成
1. Renderが発行する独立したURLで動作確認を行う

> [!CAUTION]
> データベースはプレビュー環境と本番環境で共有しています。\
> データ追加、削除は慎重に行ってください。

### 2. `main`にマージ
プルリクエストを`main`ブランチにマージするとRenderが自動デプロイ
- 同時にステージング環境にも同じ内容が自動デプロイされる

### Renderに設定している起動コマンドメモ
* Build Command: `bundle install && bundle exec rake assets:precompile && bundle exec rake assets:clean`
* Start Command: `bin/rails db:migrate && if [ "$IS_PULL_REQUEST" = "true" ]; then bin/rails db:seed; fi && bundle exec puma -t 5:5 -p ${PORT:-3000} -e ${RAILS_ENV}`