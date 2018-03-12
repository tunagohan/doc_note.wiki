## Docker系

### コンテナ起動

```
$ docker-compose up -d
```

### コンテナ停止

```
$ docker-compose stop
```

### コンテナ状態確認

```
$ docker-compose ps
```

### コンテナ内に入る

```
$ docker exec -it コンテナ名 bash
```

### ログの確認

```
$ docker logs -f コンテナ名
```

### コンテナ内にファイルを送る

```
# コンテナ内のファイルをコピーする
$ docker cp コンテナID:ファイルまでのパス ローカルの保存したい場所

# ローカルのファイルをコンテナにコピーする
$ docker cp ローカルファイルの場所 コンテナID:コンテナの保存したい場所
```

## Rails系

### コントローラの作成

```
$ docker-compose run --rm app bundle exec rails g controller コントローラ名
```

### モデルの作成

```
$ docker-compose run --rm app bundle exec rails g model モデル名
```

### スキャフォールドの作成

```
$ docker-compose run --rm app bundle exec rails g scaffold モデル名 カラム名1:データ型1 カラム名2:データ型
```

### ルーティングの確認

```
$ docker-compose run --rm app rake routes
```

### DB Create/Migrate

```
$ docker-compose run --rm app rake db:create db:migrate
```

### Gemを更新したら

```
$ docker-compose run --rm app bundle install
```

一連の流れとして以下をやっておくといい

```
docker-compose stop
docker-compose run --rm app bundle install
docker-compose build
docker-compose up -d
docker-compose run --rm app rake db:create db:migrate:reset db:seed
```

## RSpec系

### テストの作成

```
$ docker-compose run --rm app rails g rspec:controller コントローラ名
$ docker-compose run --rm app rails g rspec:model モデル名
```

### テスト実行

```
# 全実行
$ docker-compose run --rm app rake rspec

# 指定実行
$ docker-compose run --rm app rake rspec spec/controllers/user_controller_spec.rb
```

## MySQL系

### 権限を付与する

```
$ GRANT ALL PRIVILEGES ON *.* TO '権限を付与したいユーザー名'@'%';
$ FLUSH PRIVILEGES;
```