# 5. Controllerについて
コントローラーを作成し、ルーティングの設定することでLaravelアプリケーション  
はリクエストを受けられるようになる

## 5.1. コントローラーの作成
コントローラを次のコマンドで作成する  
`php artisan make:controller Admin/BookController`

## 5.2. ルーティングの設定
**ルーティング**とはクライアントからのリクエストを受けたさいどのコントローラーが処理を担当するかを指定すること。  


|URL|リクエストメソッド|コントローラー#メソッド|
|:---|:---|:---|
|/admin/books|GET|BookController#index|
|/admin/books/{id}|GET|BookController#show|

### 5.2.1. 現在のルーティングの確認
現在のルーティングの設定は以下のコマンドで確認できる。  
`php artisan route:list`