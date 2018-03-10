## Railsで使えるヒント

### ユーザー情報を扱いたい

```
<% @users = User.all %>
<% @users.each do |user| %>
  <%= user.id %><br/>
  <%= user.username %><br/>
  <%= user.email %><br/>
  <%= user.encrypted_password %><br/>
<% end %>
```

### 記事情報を扱いたい

```
<% @articles = Article.all %>
<% @articles.each do |article| %>
  <%= article.id %><br/>
  <%= article.body %><br/>
<% end %>
```