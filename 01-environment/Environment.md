# 1.開発環境の構築

## 1.1 Laravel 10.xのインストール
`composer create-project "laravel/laravel:^10.0" laravel-base`

## 1.2 MariaDB(mysql)の準備

- データベースの作成
  - `CREATE DATABASE laravel_base CHARACTER SET utf8;` 
- ユーザーの作成
  - `GRANT ALL PRIVILEGES ON laravel_base.* TO laravelusr@"%" IDENTIFIED BY 'laravelpass';`
  