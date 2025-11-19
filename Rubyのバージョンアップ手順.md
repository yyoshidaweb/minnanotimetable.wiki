## 概要
https://github.com/yyoshidaweb/minnanotimetable/issues/30 実施時のメモです

## 手順

1. 以下のコマンドで現在のrubyのバージョンを確認する
```
ruby -v
```
2. Rubyの最新の安定バージョンを検索するため、以下のコマンドを実行する
```
mise ls-remote ruby | grep -v - | tail -1
```

3. 上記コマンドで出力されたバージョンのRubyをインストールするため、以下のコマンドを実行する。
    * 例：3.4.7の場合
```
mise install ruby@3.4.7
```

4. `.ruby-version`に記載のバージョンを最新に変更する
    * 例：`ruby-3.4.7`

5. `Gemfile`の最上部に使用するrubyのバージョンの記載を追加する
    * 例：`ruby "3.4.7"`
6. 以下のコマンドでgemをインストールする
```
gem install bundler
bundle install
```

7. 以下のコマンドで`mise.toml`ファイルを作成する

    * 例 3.4.7の場合
```
mise use ruby@3.4.7
```
8. 以下のコマンドでrubyのバージョンを確認する
```
ruby -v
```
9. 以下のコマンドでアプリの起動確認を行う
```
bin/dev
```