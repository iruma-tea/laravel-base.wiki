# 11. Api
Apiの作成これまで作成してきたコントローラと変わらない。  
返す値がビューではなく、データや結果になるだけ。

```
php artisan make:controller API/MessageController
```

## 11.1. ルーティング
API用のルーティングファイル、**routes/api.php**がすでにあるので、そちらに追記する。  

- api.phpに書かれたルーティングは自動的にプレフィックス「/api」が追加される。
- api.phpに書かれたルーティングはクロスサイトリクエストフォージュリジュリから保護されない。
- php artisan route:list --path=api/messages

### 11.1.1. 稼働確認
- 開発サーバを起動する
  - DBサーバを起動する
  - Appサーバを起動する。(php artisan serve)
  - Apiの疎通確認
    - curl -X POST -d 'body=Hello' http://localhost:8000/api/messages
    - curl -X POST -d 'body=Good Bye' http://localhost:8000/api/messages
    - curl -X GET http://localhost:8000/api/messages
    - curl -X GET http://localhost:8000/api/messages/1
    - curl -X DELETE http://localhost:8000/api/messages/2
    - curl -X GET http://localhost:8000/api/messages

## 11.2. リソースによるJSONの作成
場合によってはモデルの値をそのまま返されても困ることがある。  
例えば、created_at, updated_atは不要だったり、モデルが保持していない情報も一緒に渡してほしい場合など。。  
この場合、リソースという仕組みを使うと簡単に望み通りのJSONデータを作成することができる。   

```
php artisan make:resource MessageResource
```

## 11.3. APIのテスト
```
php artisan make:test API/MessageTest
```