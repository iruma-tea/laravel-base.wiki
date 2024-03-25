# 2. MVC開発手順

## 2.1. マイグレーション
- マイグレーションファイルの作成
  - php artisan make:migration create_messages_table --create=messages
- マイグレーションの実行
  - php artisan migrate
- テストデータの投入
  - `insert into messages (body) VALUE ('Hello World!');`
  - `insert into messages (body) VALUE ('Hello Laravel!');`

## 2.2 モデルの作成
- モデルの作成
  - `php artisan make:model Message`

## 2.3 コントローラの作成
- コントローラの作成
  - php artisan make:controller MessageController
- コントローラの編集
  - MessageControllerに以下のアクションを追加
    - [indexアクションの実装](https://github.com/iruma-tea/laravel-base/blob/main/app/Http/Controllers/MessageController.php#L12)
    - [storeアクションの実装](https://github.com/iruma-tea/laravel-base/blob/main/app/Http/Controllers/MessageController.php#L22)

## 2.4 ルーティングの設定
- MessageController#indexアクションのルーティング設定
  - [indexアクションのルーティング設定](https://github.com/iruma-tea/laravel-base/blob/main/routes/web.php#L21)
  - [登録アクションのルーティング設定](https://github.com/iruma-tea/laravel-base/blob/main/routes/web.php#L22)

## 2.5 ビューの生成
- MessageController#indexのビュー作成
  - [message/index.blade.php](https://github.com/iruma-tea/laravel-base/blob/main/resources/views/message/index.blade.php)

