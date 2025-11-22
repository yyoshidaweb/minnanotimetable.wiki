## 手順
1. VScodeで拡張機能 [ERB Formatter/Beautify](https://marketplace.visualstudio.com/items?itemName=aliariff.vscode-erb-beautify) をインストールする
2. ローカルPCのターミナルで`gem install htmlbeautifier`を実行してGemをインストール（拡張機能が内部的に使用します）
3. `settings.json`に以下を追加
```
  "files.associations": {
    "*.erb": "erb"
  },
  "[erb]": {
    "editor.defaultFormatter": "aliariff.vscode-erb-beautify",
  }
```
> [!NOTE]
> * `"files.associations":`では`erb`ファイルを`ruby`ではなく`erb`ファイルとして読み込ませる指定をしています。
> * `"[erb]":`では`erb`ファイルのフォーマットとして上記でインストールした拡張機能を使用するように指定しています。


## 参考
* [ERBFormatter/Beautify 設定 \#Rails \- Qiita](https://qiita.com/h-taro/items/74a3522382f17d2d8662)