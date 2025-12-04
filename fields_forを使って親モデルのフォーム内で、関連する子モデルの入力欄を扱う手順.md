## 概要
`fields_for` は、親モデルのフォーム内で子モデルをまとめて編集・保存するための仕組み。\
バリデーションは通常通り子モデルに書けば、エラーは親オブジェクトに集約されて表示される。

## 手順
### 1. 親モデルに`accepts_nested_attributes_for`を定義する
→ これにより `xxx_attributes` 形式のパラメーターを受け取れるようになる。

### 2. コントローラーで Strong Parameters を `xxx_attributes:` 形式で許可する
例：`event_name_tag_attributes: :name`\
→ ネストされたフォーム入力が子モデルに渡る。

### 3. ビューで fields_for を使い、親フォーム内に子モデルの入力欄を作る
子モデルのオブジェクトは `build_xxx` しておく必要がある（new 時のみ）。