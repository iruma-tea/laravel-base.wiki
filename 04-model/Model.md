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
     4. 中間テーブルにレコードを追加する場合は「**attach**」メソッドを利用する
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


### 4.5.1. Fakerでよく使用されるメソッド(住所)
|メソッド|生成データ|
|:---|:---|
|fake()->country()|国|
|fake()->postcode()|郵便番号|
|fake()->postcode1()|郵便番号上桁(3桁)|
|fake()->postcode2()|郵便番号下桁(4桁)|
|fake()->address()|住所|
|fake()->prefecture()|都道府県|
|fake()->ward()|区|
|fake()->city()|市|
|fake()->streetName()|町|
|fake()->areaNumber()|番地|
|fake()->secondaryAddress()|建物名など|
|fake()->streetAddress()|町以降|
|fake()->company()|会社名|
|fake()->phoneNumber()|電話番号|

### 4.5.2. Fakerでよく使用されるメソッド(ユーザー)
|メソッド|生成データ|
|:---|:---|
|fake()->name()|名前|
|fake()->lastName()|姓|
|fake()->firstName()|名|
|fake()->lastKanaName()|姓(カナ)|
|fake()->firstKanaName()|名(カナ)|
|fake()->safeEmail()|安全なメールアドレス(exampleドメイン)|

### 4.5.3. Fakerでよく使用されるメソッド(日付)
|メソッド|生成データ|
|:---|:---|
|fake()->year()|年(1970年以降)|
|fake()->month()|月|
|fake()->dayOfMonth()|日|
|fake()->time()|時：分：秒|
|fake()->date()|年・月・日|
|fake()->dateTime()|年・月・日 時：分：秒|

### 4.5.4. Fakerでよく使用されるメソッド(文章)
|メソッド|生成データ|
|:---|:---|
|fake()->word()|単語|
|fake()->realText()|10～200文字の文章|
|fake()->realText(50)|10～50文字の文章|
|fake()->paragraph()|複数の文章|
|fake()->paragraph(3, true)|3文の間に改行を挟む文章|


### 4.5.5. Fakerでよく使用されるメソッド(数値)
|メソッド|生成データ|
|:---|:---|
|fake()->randomDigit()|0～9のランダムな変数|
|fake()->numberBetween(0, 9)|0～9のランダムな変数|
|fake()->randomFloat(1, 0, 9)|少数1桁の0～9のランダムな実数|

## 4.6. リレーション
リレーショナルデータベースでは、テーブル同士は以下のリレーション(関係性)を持っている。

### 4.6.1. 一対多(One to Many)
One to Manyの関係は、以下となる。  
- Aテーブルのレコード1件に対して、Bテーブルのレコードが複数件紐づく。
- Bテーブルのレコード1件に対して、Aテーブルのレコードが1件のみ紐づく。

![One to Many](https://github.com/iruma-tea/laravel-base/wiki/assets/04-model/one_to_many.svg)  

### 4.6.2. 多対多(Many to Many)
Many to Manyの関係は、以下となる。  
- Aテーブルのレコード1件に対してBテーブルのレコードが複数件紐づく。
- Bテーブルのレコード1件に対してAテーブルのレコードが複数件紐づく。

![Many to Many](https://github.com/iruma-tea/laravel-base/wiki/assets/04-model/many_to_many.svg)


### 4.6.3. 一対一(One to One)
One to Oneの関係は、以下となる。  
- Aテーブルのレコード1件に対してBテーブルのレコードが1件のみ紐づく。
- Bテーブルのレコード1件に対してAテーブルのレコードが1件のみ紐づく。

![One to One](https://github.com/iruma-tea/laravel-base/wiki/assets/04-model/one_to_one.svg)
