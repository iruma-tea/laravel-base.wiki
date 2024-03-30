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

## 7.2. 認証機能の全体像

### 7.2.1. ガードプロバイダ
Laravelの認証機能はガードとプロバイダーによって構成される。  

- ガード(config/auth.php)
  - 認証方法の種類を指定する。
  - セッションによる認証やトークンによる認証などが指定できる。
- プロバイダ(config/auth.php)
  - ユーザー情報の永続化方法の種類を指定する。
  - Eloqumentやクエリビルダなどが指定できる。

### 7.2.2. バリデーション
リクエストオブジェクトの**validate**メソッドを利用。  
**valudate**に配列でルールを渡す。  

### 7.2.3. パスワードルール
パスワードルールにある`Rules\Password::defaults()`はデフォルトパスワードルールの  
制御をかけます。特に何も設定しない場合は「8文字以上」のルールのみ適用される。  
パスワードルールを変更するには、`Password::defaults()`を書き換えることで実現する。  
パスワードルールには次のようなメソッドが指定できる。


|メソッド|説明|
|:---|:---|
|min($num)|$num以上であること|
|letters()|1文字以上の文字(アルファベット)を含むこと|
|mixedCase()|1文字以上の大文字、小文字を含むこと|
|numbers()|1文字以上の数字を含むこと|
|symbols()|1文字以上の記号を含むこと|
|uncompromised()|漏えい済みのパスワードでないこと|