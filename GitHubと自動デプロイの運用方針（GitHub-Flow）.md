## ブランチ運用

- `main` ブランチのみを唯一長期ブランチとして使用
- 他ブランチ（feature/xxxなど）はプルリクエスト経由で `main` にマージ

## デプロイ運用
### PRプレビュー環境（使い捨てのステージング）
Renderの [Pull Request Previews](https://render.com/docs/service-previews) 機能を利用し、以下のフローで本番環境同様のテストを実施する

1. プルリクエスト作成
1. Renderが発行する独立したURLで動作確認を行う
1. マージと同時に本番環境にリリースされる

### 本番環境
mainブランチと完全に同期