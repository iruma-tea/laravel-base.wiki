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

### 7.2.4. ユーザー情報をデータベースへ登録

`        $user = User::create([`  
`            'name' => $request->name,`  
`            'email' => $request->email,`  
`            'password' => Hash::make($request->password),`  
`        ]);`  

**Hash::make($request->password)**は入力されたパスワードの**ハッシュ化**を行ったいる。  
ハッシュ化とは文字列を不規則で推測不可能な文字列へ変換する処理のことを言う。  
パスワードを平文で保持していた場合、何らかの理由でテーブルの情報が流出した際の被害は  
計り知れない。パスワードのような重要な情報には不可逆なハッシュ化を行うことで、少しでもリスクを小さくすることをお試みます。


### 7.2.5. ユーザー登録イベントの発火
ユーザー登録イベントの発火部分コードは以下の通り。   
`event(new Registered($user));`  
Laravelでは**イベント**と**リスナ**の仕組みが用意されている。  
どこかのプログラムでイベントクラスを呼び出す(発火させる)と、リスナクラスの処理が実行される仕組みです。
上記の例では、**Registered**(登録した)というイベントを発火させています。  
イベントとリスナの設定は**app/Providers/EventServieProvider.php**でされています。

`    protected $listen = [`  
`        Registered::class => [`  
`            SendEmailVerificationNotification::class,`  
`        ],`  
`    ];`  


Registeredに対して、**SendEmailVerificationNotification**リスナが設定されています。  
**SendEmailVerificationNotification**は名前の通り、確認メールを送るリスナです。

### 7.2.6. ユーザー情報をセッションに保存
ユーザー情報をセッション情報に保存する  

`Auth::login($user)`  

Authクラスは認証の核となるクラスです。Auth::login($user);は$userを認証済みとしてセッションに保管する。  
IDとパスワードが一致しているかは確認しない。  
loginメソッドはすでに認証済みとして扱うので注意が必要。IDとパスワードを確認する場合、別のメソッド(**attempt**)を使用する。  
**attempt**メソッドも後ほど紹介しますが、***Auth**クラスの主なメソッドを一覧に示す。  

|メソッド|説明|
|:---|:---|
|Auth::login($user)|$userを認証済みとして保管する|
|Auth::attempt(['email' => $email, 'password' => $password])|$emailと$passwordをデータベースと照合、一致すればtrue、しなければfalseを返す|
|Auth::check()|認証済みの場合はtrue、未認証の場合falseを返す|
|Auth::id()|認証済みの場合、IDを返す|
|Auth::user()|認証済みの場合、ユーザーオブジェクトを返す|


### 7.2.7. ホーム画面にリダイレクト
ホーム画面にリダイレクト部分コードは以下の通りです。  

`return redirect(RouteServiceProvider::HOME);`  
リダイレクトに設定されている**RouteServiceProvider::HOME**はapp/Providers/RouteServiceProvider.phpの次の設定を参照している。   
`public const HOME = '/dashboard';`


### 7.2.8. 認証処理
認証処理はapp/Http/Controllers/Auth/AuthenticatedSessionController.phpで実装されている。  

`    public function store(LoginRequest $request): RedirectResponse`  
`    {`  
`        $request->authenticate();`  

`        $request->session()->regenerate();`  

`        return redirect()->intended(RouteServiceProvider::HOME);`  
`    }`  

**store**メソッドはログインボタンをクリックしたときのリクエストを受付ます。   
最初に記述されている **$request->authenticate();** の処理で認証しています。  
**$request**は **app/Http/Requests/Auth/LoginRequest.php**なので、その中から　　
**authenticate**メソッドを探す。　　

`    public function authenticate(): void`  
`    {`  
`        $this->ensureIsNotRateLimited();`  

`        if (! Auth::attempt($this->only('email', 'password'), $this->boolean('remember'))) {`  
`            RateLimiter::hit($this->throttleKey());`  

`            throw ValidationException::withMessages([`  
`                'email' => trans('auth.failed'),`  
`            ]);`  
`        }`  

`        RateLimiter::clear($this->throttleKey());`  
`    }`  

if文の条件の中で、**Auth**クラスの**attempt**メソッドが呼び出される。  
**attempt**メソッドで認証処理が行われる。   
**attempt**メソッドの第一引数$this->only('email', 'password')はリクエストの中から、**email**と**password**だけを
取り出す。この二つの情報をユーザーテーブルと照会して認証を行う。  
第二引数にはリクエストからrememberをbooleanに変換して取り出している。**remember**はログイン情報を記録するか否かのチェックボックスです。  
**true**を渡すとユーザーを無制限、または、ログアウトするまで認証状態を維持するようになる。   


### 7.2.9. ルーティングとミドルウェア
routes/web.phpを確認する。

`Route::get('/dashboard', function () {`  
`    return view('dashboard');`  
`})->middleware(['auth', 'verified'])->name('dashboard');`  

**middleware**。ミドルウェアとは、リクエストをコントローラーで処理する前後に、別の処理を挟み込む仕組みのこと。  
**meiddleware**メソッドに **'auth'** を指定すると、「ユーザーが未認証だった場合、ログイン画面にリダイレクトする。」  
ミドルウェアがコントローラーでの処理の前に挟み込まれる。  

ミドルウェアの設定は`app/Http/Kernel.php`に記載がある。  

`    protected $middlewareAliases = [`  
`        'auth' => \App\Http\Middleware\Authenticate::class,`  
`        'auth.basic' => \Illuminate\Auth\Middleware\AuthenticateWithBasicAuth::class,`  
`        'auth.session' => \Illuminate\Session\Middleware\AuthenticateSession::class,`  
`        'cache.headers' => \Illuminate\Http\Middleware\SetCacheHeaders::class,`  
`        'can' => \Illuminate\Auth\Middleware\Authorize::class,`  
`        'guest' => \App\Http\Middleware\RedirectIfAuthenticated::class,`  
`        'password.confirm' => \Illuminate\Auth\Middleware\RequirePassword::class,`  
`        'precognitive' => \Illuminate\Foundation\Http\Middleware\HandlePrecognitiveRequests::class,`  
`        'signed' => \App\Http\Middleware\ValidateSignature::class,`  
`        'throttle' => \Illuminate\Routing\Middleware\ThrottleRequests::class,`  
`        'verified' => \Illuminate\Auth\Middleware\EnsureEmailIsVerified::class,`  
`    ];`  

'auth'に\App\Http\Middleware\Authenticate::classが指定されているのが分かる。  
以下、\App\Http\Middleware\Authenticate::classの内容を転記。  

`<?php`  

`namespace App\Http\Middleware;`  

`use Illuminate\Auth\Middleware\Authenticate as Middleware;`  
`use Illuminate\Http\Request;`  

`class Authenticate extends Middleware`  
`{`  
`    protected function redirectTo(Request $request): ?string`  
`    {`  
`        return $request->expectsJson() ? null : route('login');`  
`    }`  
`}`  

ミドルウェアでは、**handle**メソッドがコントローラーの処理の前に実行されるメソッドですが、  
このクラスには **handle**メソッドが定義されていない。  
**handle**メソッドは親クラスである **Illuminate\Auth\Middleware\Authenticate**クラスに定義される。  
その中で認証の確認をしており、認証がされていない場合はApp\Http\Middleware\AuthenticateのredirectToメソッドが呼び出され、  
ログイン画面にリダイレクトする仕組みになっている。  

### 7.2.10. メール確認
認証処理の実装の前に、ユーザー登録時のメール確認について、  
初期設定ではユーザー登録時、メールアドレスの確認メールは送信されない。  
送信されるようにするには、Userモデルに「**MustVerifyEmail**」を実装する。  

- 「.env」にメール送信設定
  - [Gmailを利用したLaravelのメール送信設定](https://qiita.com/hiro5963/items/df062ab19e8ceba4573f)
    - Gmailの設定内容
      - MAIL_MAILER=smtp
      - MAIL_HOST=smtp.gmail.com
      - MAIL_PORT=587
      - MAIL_USERNAME=xxxx@gmail.com // gmailのアドレス
      - MAIL_PASSWORD=xxxxxxxx  // アプリパスワード
      - MAIL_ENCRYPTION=        // 何も設定しない
      - MAIL_FROM_ADDRESS=xxxx@gmail.com // MAIL_USERNAMEと同じ
      - MAIL_FROM_NAME="laravel便り"  // メール送信元名
    - Gmail送信/受信の確認
      - ![Gmail受信](https://github.com/iruma-tea/laravel-base/wiki/assets/07-breeze/mail01.png)


## 7.3. 認証処理を自作する
1. ガードとプロバイダで、認証方式とモデル(テーブル)を指定する。
2. authミドルウェアで、認証が必要なリクエストを保護する。
3. guestミドルウェアで、認証が不要なリクエストを保護する。
4. Authクラスを使用して、ログインなどの認証に関する処理を実装する。

Laravelに最初から用意されているユーザーとは別のユーザー(管理者)を追加し書籍関連の  
処理は管理ユーザーのみが閲覧、操作できるようにする。  

### 7.3.1. 作成手順  
1. ガードとプロバイダの設定
   1. 新しく管理ユーザー(Admin)用のガードとプロバイダを用意する。 
   2. 既存のユーザーテーブルとは分けて管理したいため、ガードとプロバイダを追加する。
      1. ガードの追加  
    `'guards' => [`  
    `    'web' => [`  
    `        'driver' => 'session',`  
    `        'provider' => 'users',`  
    `    ],`  
    `    'admin' => [`  
    `        'driver' => 'session',`  
    `        'provider' => 'admins',`  
    `    ],`  
    `],`  

      2. プロバイダの追加  
    ` 'providers' => [`  
    `    'users' => [`  
    `        'driver' => 'eloquent',`  
    `        'model' => App\Models\User::class,`  
    `    ],`  
    `    'admins' => [`  
    `        'driver' => 'eloquent',`  
    `        'model' => App\Models\Admin::class,`  
    `    ],`  
    ` ],`  

2. モデルの作成とマイグレーション
   1. 管理ユーザーとしてApp\Models\Adminを参照するように指定しました。指定したモデルがはまだ存在しない為、以下のコマンドで新規に作成する。  
      1. `php artisan make:model Admin -m`
         1. -mオプションはマイグレーションファイルも作成される。
      2. マイグレーションファイルの編集
         1. 以下の項目を追加する  
            `$table->string('name');`  
            `$table->string('login_id')->unique();`  
            `$table->string('password');`  
      3. マイグレーションの実行
         1. `php artisan migrate`  
      4. Adminモデルの変更
         1. 認証に使用するモデルはAuthenticatable(Illuminate\Foundation\Auth\User)を継承する
         2. パスワードは$hiddenに設定する。
      5. 管理者(Admin)のファクトリを作成
         1. php artisan make:factory Admin
      6. 管理者(Admin)のシーダーファイルを作成する
         1. php artisan make:seeder AdminsTableSeeder
      7. シーダーを実行する
         1. php artisan db:seed --class=AdminsTableSeeder
3. ビューとコントローラーの作成
   1. ログイン画面の作成
      1. resources/auth/adminフォルダにlogin.blade.phpを作成する
   2. 認証処理を実装する。Laravel Breezeにならって、リクエストオブジェクト内で認証処理を実装する。
      1. `php artisan make:request Auth/Admin/LoginRequest`
   3. 管理者ユーザー用のコントローラを作成する
      1. `php artisan make:controller Auth/Admin/AuthenticatedSessionController`
4. ミドルウェアの設定

