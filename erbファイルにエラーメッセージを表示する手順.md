## 手順
以下のように`app/views/devise/shared/_error_messages.html.erb`を`render`する。

`app/views/profiles/edit.html.erb`
```erb
  <%= form_with model: current_user, url: profile_path, method: :patch, class: "space-y-6" do |f| %>
    <%# エラーメッセージ %>
    <%= render "devise/shared/error_messages", resource: current_user %>
```