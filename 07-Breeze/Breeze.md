# 7. Laravel Breezeについて
Laravelでは認証のスターターキットとして、**Laravel Breeze**という仕組みが用意されている。  
**Laravel Breeze**は、ユーザー登録、ログイン、ログアウトなどの基本的は認証機能を提供する。  

## 7.1. インストール
Laravel Breezeをインストールすると、**routes/web.php**の内容が上書きされる。  
インストールする前に、**routes/web.php**の内容をコピーして別、ファイルに保存しておくこと。  

- ComposerにLaravel Breezeを追加する
  - `composer require laravel/breeze --dev`
- Laravel Breezeをインストール
  - `php artisan breeze:install`
    - ![screen01](https://github.com/iruma-tea/laravel-base/wiki/assets/07-breeze/screen01.png)
    - ![screen02](https://github.com/iruma-tea/laravel-base/wiki/assets/07-breeze/screen02.png)
    - ![screen03](https://github.com/iruma-tea/laravel-base/wiki/assets/07-breeze/screen03.png)
  - 機能確認
    - ユーザー登録
      - http://localhost:8000/register
        - Name: laravelusr
        - Email: laravelusr@example.com
        - Password: laravelpass
        - ConfirmPassword: laravelpass
        - 以下、画面キャプチャー
          - ![register01](https://github.com/iruma-tea/laravel-base/wiki/assets/07-breeze/register01.png)
          - ![register02](https://github.com/iruma-tea/laravel-base/wiki/assets/07-breeze/register02.png)