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