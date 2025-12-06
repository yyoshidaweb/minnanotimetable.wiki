これは [issue #113](https://github.com/yyoshidaweb/minnanotimetable/issues/113) 実施時のメモです

## 概要
この機能は、入力欄に文字を入力するとタグ候補を最大5件表示し、クリックすると入力欄へ反映する仕組みです。Turbo Stream で部分更新し、Stimulus で検索・選択・表示制御を行います。

## 手順

### Stimulus コントローラー
`app/javascript/controllers/tag_suggestion_controller.js`
```js
import { Controller } from "@hotwired/stimulus"

export default class extends Controller {
    // input と候補表示領域（results）をターゲットとして使用
    static targets = ["input", "results"]

    // コントローラ読み込み時に渡される URL を保持（search 用）
    static values = { url: String }

    connect() {
        // フォーカス時：入力済みなら自動的に再検索して候補を再表示
        this.inputTarget.addEventListener("focus", () => {
            if (this.inputTarget.value.trim() !== "") {
                this.search({ target: this.inputTarget })
            }
        })

        // フォーカスが外れた時：候補が一瞬で消えないよう少し遅らせてからクリア
        this.inputTarget.addEventListener("blur", () => {
            setTimeout(() => this.resultsTarget.innerHTML = "", 100)
        })

        // 候補をクリックする瞬間に blur が発火する問題を防ぐための処理
        this.resultsTarget.addEventListener("mousedown", (e) => {
            e.preventDefault() // blur を防止 → 候補クリックを正常動作させる
        })
    }

    search(tag) {
        // 現在の入力値を取得
        const query = tag.target.value

        // 空文字なら候補を消して終了
        if (query.length === 0) {
            this.resultsTarget.innerHTML = ""
            return
        }

        // サーバーへ検索リクエスト（Turbo Stream を受け取る）
        fetch(`${this.urlValue}?query=${encodeURIComponent(query)}`, {
            headers: { Accept: "text/vnd.turbo-stream.html" } // Turbo Stream の MIME タイプ
        })
            .then(r => r.text()) // レスポンスをテキストとして受け取る
            .then(html => {
                // 受け取った部分テンプレート（候補一覧）を results に描画
                this.resultsTarget.innerHTML = html
            })
    }

    choose(tag) {
        // data-tag-suggestion-name-value に入っている候補名を取得
        const name = tag.target.dataset.tagSuggestionNameValue

        // 入力欄へ選択した名称を挿入
        this.inputTarget.value = name

        // 候補一覧を消す
        this.resultsTarget.innerHTML = ""
    }
}
```

### ルーティング
```rb
  resources :event_name_tags, only: [] do
    collection do
      get :search   # /event_name_tags/search
    end
  end
```

### コントローラ
`app/controllers/event_name_tags_controller.rb`
```rb
  def search
    query = params[:query].to_s
    @tags = EventNameTag
              .where("LOWER(name) LIKE ?", "%#{query.downcase}%")
              .limit(5)

    render partial: "event_name_tags/suggestions",
          formats: :turbo_stream,
          locals: { tags: @tags }
  end
```

### 部分テンプレート（候補リスト）
`app/views/event_name_tags/_suggestions.turbo_stream.erb`

> [!NOTE]
> 拡張子が`.html.erb`ではなく、`.turbo_stream.erb`であることに注意。

```erb
<div id="tag-suggestions" class="border border-gray-200 bg-white mt-1 rounded">
  <% tags.each do |tag| %>
    <button 
      class="block w-full text-left p-1 border-b border-gray-100 hover:bg-gray-100 cursor-pointer"
      data-action="click->tag-suggestion#choose"
      data-tag-suggestion-name-value="<%= tag.name %>"
      >
      <%= tag.name %>
    </button>
  <% end %>
</div>
```

### フォーム（入力欄と結果表示）
`new.html.erb`から抜粋
```erb
<div data-controller="tag-suggestion"
     data-tag-suggestion-url-value="<%= search_event_name_tags_path %>">

  <%= f.fields_for :event_name_tag do |ff| %>

    <%= ff.text_field :name,
          data: {
            tag_suggestion_target: "input",
            action: "input->tag-suggestion#search"
          } %>

    <div data-tag-suggestion-target="results"></div>

  <% end %>

</div>
```

| 目的           | 必要な箇所                                        |
| ------------ | -------------------------------------------- |
| Stimulus を起動 | `data-controller="tag-suggestion"`           |
| 検索先 URL の指定  | `data-tag-suggestion-url-value="…"`          |
| 入力欄をターゲットにする | `data-tag-suggestion-target="input"`         |
| 入力されたら検索を実行  | `data-action="input->tag-suggestion#search"` |
| 結果を描画する領域    | `data-tag-suggestion-target="results"`       |


## まとめ
これをテンプレとして扱えばどのモデルでも使い回せます

URL だけ変えれば Performer / Stage など別モデルでも再利用できます\
例：`data-tag-suggestion-url-value="<%= search_performer_tags_path %>"`

フォーム構造は変更不要

fields_for の中で使う必要がある場合は今回のようにそのまま囲めばOK