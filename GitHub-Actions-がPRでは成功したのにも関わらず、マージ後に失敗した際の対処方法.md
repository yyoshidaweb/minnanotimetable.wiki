## 対処方法
* **最初の対応は Re-run jobs**
* ほとんどの場合、再実行で成功する
* workflow やコード修正は基本不要
* 同じエラーが継続する場合のみ設定を疑う

## GitHub Actions が PR では成功し、マージ後に失敗する理由

* 多くの場合、**コードやテストは無罪**
* `actions/checkout` で失敗している場合は **GitHub 側の通信障害**
* `Failed to connect to github.com port 443` は一時的なネットワーク問題
* テストや bundle install が始まる前に落ちていればインフラ要因
* PR と main では **別の Runner** が使われる
* 環境差により成功／失敗が分かれることがある