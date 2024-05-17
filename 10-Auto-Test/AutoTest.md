# 10. 自動テスト
テストの種類  
- フィーチャーテスト
- ユニットテスト

**フィーチャーテスト**は機能ごとのテストを言う。  
**ユニットテスト**は主にクラスなどのモジュール単位のテストを言う。  


## 10.1. フィーチャーテスト
テストを作成するには次のコマンドを実行する。   
```
php artisan make:test MessageTest
```
**MessageTest**はテスト名。ファイルはtests/Featureフォルダに作成される。

### 10.1.1. テストの実行
```
php artisan test // すべてのテストが実行される。
php artisan test tests/Feature/MessageTest.php // 特定のテストを実行する。
```

### 10.1.2. テスト用データベースの作成
- テスト用データベースの作成
```
CREATE DATABASE laravel_base_testing CHARACTER SET utf8; // テスト用データベースの作成
GRANT ALL ON laravel_base_testing.* TO laravelusr@"%";   // ユーザーに権限を付与
```

- 「.env.testing」の作成
  - 「.env」のコピーし「.env.testing」を作成
  - 2行目: APP_ENV=testing
  - 14行目： DB_DATABASE=laravel_base_testing

- マイグレーション
  - php artisan migrate:fresh --seed --env=testing

## 10.2. ユニットテスト
ユニットテストを作成するには、--unitオプションを付与する
```
php artisan make:test BookTest --unit
```
(※) ファクトリを使用する場合、TestCaseの継承を変更する  
PHPUnit → Tests\TestCase