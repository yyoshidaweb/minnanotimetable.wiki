## 手順
### 1. Devise を導入する
1. `Gemfile`に以下を追加
```
gem 'devise'
gem 'omniauth-google-oauth2'
```

2. 以下を実行
```
bundle install
```

3. Deviseをセットアップ
```
bin/rails generate devise:install
```

4. DeviseのUserモデルを作成
```
bin/rails generate devise User
bin/rails db:migrate
```


### 2. User モデルに OAuth 用カラムを追加
1. マイグレーションを作成
```
bin/rails generate migration AddOmniauthToUsers provider:string uid:string
```

2. マイグレーション実行
```
bin/rails db:migrate
```

3. `app/models/user.rb`にDevise設定とOAuth用メソッドを追加
```ruby
class User < ApplicationRecord
  # Include default devise modules. Others available are:
  # :confirmable, :lockable, :timeoutable, :trackable and :omniauthable
  # Deviseで利用する機能を指定（DB認証、登録、パスワードリセット、セッション保持、メール検証、外部認証）
  devise :database_authenticatable, :registerable,
         :recoverable, :rememberable, :validatable,
         :omniauthable, omniauth_providers: [ :google_oauth2 ]

  # Googleログイン時に呼ばれるユーザー検索 or 生成メソッド
  def self.from_omniauth(auth)
    # providerとuidの一致するユーザーを検索し、存在しない場合は新規作成
    where(provider: auth.provider, uid: auth.uid).first_or_create do |user|
      user.email = auth.info.email # Googleから取得したメールアドレスを設定
      user.password = Devise.friendly_token[0, 20] # ランダムなパスワードを自動生成
      user.name = auth.info.name if auth.info.respond_to?(:name) # 名前があれば設定
    end
  end
end
```


### 3. Google OAuth クライアントの準備
1. Google Cloud Console に行く
2. OAuth 用クライアント ID を作成
    * 承認済みリダイレクト URI に以下を登録
```
http://localhost:3000/users/auth/google_oauth2/callback
```
3. クライアント ID とクライアント シークレットを控える



### 4. Credentials に Google のキーを格納
1. 環境に応じて以下のコマンドでcredentials編集を実行
    - 開発環境：`EDITOR="code --wait" bin/rails credentials:edit`
    - ステージング環境：`EDITOR="code --wait" bin/rails credentials:edit --environment staging`
    - 本番環境：`EDITOR="code --wait" bin/rails credentials:edit --environment production`
2. 以下のようなキーを追加（ダブルクォーテーションは必要です。）
```yml
google:
  client_id: "あなたの_GOOGLE_CLIENT_ID"
  client_secret: "あなたの_GOOGLE_CLIENT_SECRET"
```
3. 保存して閉じる → `credentials/`配下のymlファイルが更新される



### 5. OmniAuth 設定
1. Devise初期化ファイルを開く（config/initializers/devise.rb）
2. 以下を追加
```ruby
  # Google OAuth2の設定
  config.omniauth :google_oauth2,
  Rails.application.credentials.dig(:google, :client_id), # Google APIのクライアントID
  Rails.application.credentials.dig(:google, :client_secret), # Google APIのクライアントシークレット
  scope: "email,profile", # 取得する情報の範囲
  prompt: "select_account"  # アカウント選択を毎回促す
```



### 6. OmniAuth コールバック用コントローラを作成
1. コントローラーを作成
```
bin/rails generate controller users/omniauth_callbacks
```
2. コントローラを編集 (`app/controllers/users/omniauth_callbacks_controller.rb`)
```ruby
class Users::OmniauthCallbacksController < Devise::OmniauthCallbacksController
  # Googleから返ってきた認証情報を処理する
  def google_oauth2
    # Googleから取得した認証情報をもとにユーザーを検索 or 作成
    @user = User.from_omniauth(request.env["omniauth.auth"])

    if @user.persisted?
      # DBに保存済みユーザーならログイン処理を実行
      sign_in_and_redirect @user, event: :authentication
      # ログイン成功メッセージを表示（ブラウザアクセス時のみ）
      set_flash_message(:notice, :success, kind: "Google") if is_navigational_format?
    else
      # 保存できなかった認証情報を一時的にセッションへ保持（余計なデータは除外）
      session["devise.google_data"] = request.env["omniauth.auth"].except(:extra)
      # 新規登録画面へリダイレクト＋エラーメッセージ表示
      redirect_to new_user_registration_url, alert: "Google認証に失敗しました"
    end
  end

  # 認証処理が失敗したときの共通ハンドラー
  def failure
    redirect_to root_path
  end
end
```


### 7. ルーティングの追加
`config/routes.rb`にDevise用ルーティングでコールバックコントローラを指定
```ruby
  # Deviseのルーティング設定でOmniauthコールバック用コントローラーを指定
  devise_for :users, controllers: {
    omniauth_callbacks: "users/omniauth_callbacks"
  }
```

### 8. サインイン画面（ビュー）を作成
Deviseのビューファイルを一括作成
```
rails generate devise:views
```

### 9. `omniauth-rails_csrf_protection`を追加する
1. `Gemfile`に以下を追加する
```
# OAuth2のCSRF対策
gem "omniauth-rails_csrf_protection"
```

2. 以下を実行
```
bundle install
```

### 10. Google認証の動作確認
1. ローカル開発環境で
```
http://localhost:3000/users/sign_in
```
にアクセス
2. `Sign in with GoogleOauth2`というリンクをクリックする
3. Googleアカウント選択ページに遷移するので任意のアカウントでログインする
4. トップページにリダイレクトされる
5. `rails console`でコンソールを開く
6. `User.last`で上記でログインしたユーザーの情報が保存されていることが確認できれば成功


## 参考サイト
* [RubyDoc\.info: ファイル: README – omniauth\-google\-oauth2 \(1\.2\.1\) のドキュメント – RubyDoc\.info](https://www.rubydoc.info/gems/omniauth-google-oauth2/1.2.1#devise)

* [OAuth 2\.0 を使用して Google API にアクセスする  \|  Authorization  \|  Google for Developers](https://developers.google.com/identity/protocols/oauth2?hl=ja)

* [OmniAuth: 概要 · heartcombo/devise Wiki](https://github.com/heartcombo/devise/wiki/OmniAuth:-Overview)