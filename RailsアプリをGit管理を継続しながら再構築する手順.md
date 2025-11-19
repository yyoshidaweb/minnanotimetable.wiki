## 概要
[issue #30](https://github.com/yyoshidaweb/minnanotimetable/issues/30) 実施時のメモです。

## 手順
1. 事前準備として、対象フォルダ（今回は`minnanotimetable`）をコピーしてバックアップとして保管しておく。
2. 対象フォルダを開き、フォルダを削除するため、以下のコマンドを実行する
```
rm -rf app config db bin lib log node_modules assets public script storage test tmp vendor
```

> [!NOTE]
> Git管理に必要なファイルを誤って削除してしまうことを防ぐため、上記コマンドで実施するのがおすすめです。
 
3. アプリを作成するため、以下のコマンドを実行する
```
rails new . --css=tailwind
```
