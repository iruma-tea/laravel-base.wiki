# 3. マイグレーションについて

## 3.1. マイグレーションファイルの作成

- 書籍のカテゴリ情報を扱うカテゴリテーブルのマイグレーションファイルの作成
  - `php artisan make:migration create_categories_table --create=categories`
- 書籍テーブルのマイグレーションファイルの作成
  - `php artisan make:migration create_books_table --create=books`
- 下記2つのマイグレーションファイルが作成される
  - database/migrations/(作成日時)_create_categories_table.php
  - database/migrations/(作成日時)_create_books_table.php

### 3.1.1 categories テーブルのレイアウト

|名前|型|制約など|
|:---|:---|:---|
|id|BIGINT UNSIGNED|AUTO_INCREMENT(自動採番)、主キー|
|title|VARCHAR(100)|NOT NULL|
|created_at|TIMESTAMP|NOT NULL|
|updated_at|TIMESTAMP|NOT NULL|

### 3.1.2 books テーブルのレイアウト

|名前|型|制約など|
|:---|:---|:---|
|id|BIGINT UNSIGNED|AUTO_INCREMENT(自動採番)、主キー|
|title|VARCHAR(100)|NOT NULL|
|author|VACHAR(50)|NOT NULL|
|price|INT|NOT NULL|
|category_id|INT|NOT NULL, FOREIGN KEY(categories_id)|
|created_at|TIMESTAMP|NOT NULL|
|updated_at|TIMESTAMP|NOT NULL|

### 3.1.3 テーブル定義のメソッド

#### 3.1.3.1. テーブル定義の主なメソッド  
|メソッド|説明|制約など|
|:---|:---|:---|
|$table->id()|BIGINT UNSIGNED型のid列を作成する|PRIMARY KEY, AUTO_INCREMENT|
|$table->integer('name')|INT型のname列を作成する|NOT NULL|
|$table->float('name', 3, 2)|実数型(整数部3桁、小数部2桁)のname列を作成する|NOT NULL|
|$table->foreignId('name_id')->constrained()|BIGINT UNSIGNED型のname_id列を作成する|FOREING KEY, NOT NULL|
|$table->boolean('name')|BOOLEAN型のname列を作成する|NOT NULL|
|$table->string('name', 100)|VARCHAR(100)型のname列を作成する|NOT NULL|
|$table->date('name')|DATE型のname列を作成する|NOT NULL|
|$table->timestamp('name')|TIMESTAMP型のname列を作成する|NOT NULL|
|$table->timestamp()|TIMESTAMP型のcreated_at列、update_at列を作成する||

#### 3.1.3.2. インデックス制約
|メソッド|説明|
|:---|:---|  
|index()|インデックスを作成する|  
|nullable|NULLを許可する|  
|default(value)|引数に指定した値をデフォルト値にする|  
|unique()|ユニーク制約を付与する|  

### 3.1.4 マイグレートとロールバック

- マイグレートしてデータベースに定義を反映する
  - `php artisan migrate`  
- マイグレートのロールバック
  - `php artisan migrate:rollback`
- 全てのマイグレートをロールバック
  - `php artisan migrate:reset`