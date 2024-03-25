# 4. Modelについて

## 4.1. Eloquent ORMapper
 ORMapperとは、ObjectとRelationをMappingする仕組みのこと。
LaravelではEloquentというライブラリがORMapperを実現している。

## 4.2. モデルの作成
　カテゴリモデルを作成するには次のコマンドを実行する  
続いて書籍、著者、著者詳細モデルを作成する  
- `php artisan make:model Category`
- `php artisan make:model Book`
- `php artisan make:model Author`
- `php artisan make:model AuthorDetail`

### 4.2.1 モデルの操作確認(CLI)
 **Tinker**を利用してモデルによるレコードのCRUD操作を確認する
- Tinkerの起動
  - `php artisan tinker`

### 4.2.2. マスアサインメント脆弱性
クライアントから更新されてくない値を渡され、更新されてしまう脆弱性。  
モデルの更新許可は以下のメンバー変数を定義することで更新を可能とする。

|メンバー変数名|説明|
|:---|:---|
|protected $fillable|変更を許可する列名を配列で渡す(ホワイトリスト方式)|
|protected $guarded|変更を許可しない列名を配列で渡す(ブラックリスト方式)|

## 4.3. モデルの操作

|メソッド|説明|使用例|
|:---|:---|:---|
|save|レコードを登録する|$category = new Category();<br /> $category->title = 'programming';<br /> $category->save()|
|create|レコードを登録する|Category::create(['title' => 'design',]);|
|find|主キーを条件に1件レコードを取得する|Category::find(1);|
|findOrFail|データが存在しないとき、エラーを返却する|Category::findOrFail(3);|
|all|テーブルのレコードを全件取得する|Category::all();|
|where|条件付きでレコードを取得する|Category::where('title', '=', 'programming')->get();|
|update|レコードを更新するさいにはupdateメソッドを使用する|$category->title = 'management'; <br /> $category->update();|
|delete|レコードを削除する|$category = Category::find(1); <br /> $category->delete();|
|destroy|主キーを渡すことでレコードを削除する|Category::destroy(2)|

## 4.4. シーディング
Laravelにはデータベースのレコードをまとめて登録する機能があり、**シーディング**と呼ばれる。
マスターデータやテストデータの登録など、開発時に登録されていてほしいデータの準備に便利

- シーディングの手順
  1. シーダーファイルを作成する
     1. `php artisan make:seeder CategoryTableSeeder`
     2. CategoryTableSeederはシーダーファイル名。シーダーファイルはdatabase/seedersフォルダに格納される。
     3. **run** メソッドにレコードを登録する処理を追加する
  2. シーダーファイルを実行対象にする
     1. database/sedders/DatabaseSeeder.phpで作成したシーダーファイルをシーディングの対象になるように追記する
     2. `$this->call(CategoriesTableSeeder::class);`
  3. シーディングを実行する 
     1. `php artisan db:seed`

## 4.5. ファクトリによるデータ作成
**ファクトリ** という機能を使うと、テストデータやダミーデータなどを簡単に作成できる。
著者情報(Authors)ファクトリを作成する

- `php artisan make:factory AuthorFactory`
  - `'name' => fake()->name(), // ランダムに人名を生成`
- シーダーファイルの作成
  - `php artisan make:seeder AuthorsTableSeeder`
  - `Author::factory(5)->create();`
- ファイルを実行対象にする
  - `$this->call(AuthorsTableSeeder::class);`
- シーディングを実行する
  - `php artisan db:seed --class=AuthorsTableSeeder`