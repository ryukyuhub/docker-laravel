# DockerでLaravel環境構築 📚 初心者向け学習リソース

![Laravel](https://img.shields.io/badge/Laravel-FF2D20?style=for-the-badge&logo=laravel&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![PHP](https://img.shields.io/badge/PHP-777BB4?style=for-the-badge&logo=php&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white)

## 🎯 このプロジェクトについて

このリポジトリは **Laravel初心者** のための学習リソースです。DockerとLaravelを**別々に理解**しながら、段階的に学習できるように設計されています。

### ✨ 特徴

- **📚 学習重視**: 各ステップの「なぜ」を理解できる
- **🔧 分離理解**: DockerとLaravelの役割を別々に学習
- **⚡ 簡単セットアップ**: 複雑な環境構築を一発解決
- **📖 丁寧な解説**: 初心者でも迷わない詳細ガイド

### 🚨 重要な注意事項

⚠️ **このプロジェクトは学習・開発環境専用です**
⚠️ **本番環境では使用しないでください**（セキュリティ設定が学習用のため）

---

## 📋 前提条件

このプロジェクトを始める前に、以下をインストールしてください：

- [Docker Desktop](https://www.docker.com/products/docker-desktop/)
- [Git](https://git-scm.com/)

### 💡 Docker初心者の方へ

Dockerが初めての方は、まず[学習ガイド（LEARNING.md）](./LEARNING.md)をご覧ください。基本概念から丁寧に解説しています。

---

## 🚀 クイックスタート

### 1️⃣ リポジトリのクローン
```bash
git clone https://github.com/ryukyuhub/docker-laravel
cd docker-laravel
```

**💡 なぜこのステップが必要？**
プロジェクトファイル（Docker設定、PHP設定など）をローカルにダウンロードします。

### 2️⃣ 環境の起動（最初の1回だけ時間がかかります）
```bash
docker-compose up
```

**💡 このコマンドで何が起こる？**
- 🔧 **Docker環境の構築**: PHP、MySQL、メールサーバーのコンテナを作成
- 🌐 **サービス起動**: 各サービスが起動し、相互に連携開始
- 📁 **ボリューム作成**: データベースデータの永続化領域を作成

**⏰ 初回は10-15分かかります**（Docker imageのダウンロードのため）

### 3️⃣ ブラウザで確認
```bash
http://localhost:8080
```

Apache の初期画面が表示されれば、Docker環境の構築は成功です！

---

## 🔧 詳細設定（カスタマイズしたい方向け）

バージョンやポート番号をカスタマイズしたい場合は、以下のファイルを編集できます：

<details>
<summary>📁 設定ファイル一覧（クリックで展開）</summary>

**全体設定**
- `docker-compose.yml` - コンテナ構成とポート設定

**MySQL（データベース）設定**
- `config/mysql/Dockerfile` - MySQLバージョン
- `config/mysql/my.cnf` - MySQL詳細設定

**PHP+Apache（ウェブサーバー）設定**
- `config/php/Dockerfile` - PHPバージョン
- `config/php/php.ini` - PHP設定
- `config/php/apache2.conf` - Apache基本設定
- `config/php/sites/000-default.conf` - バーチャルホスト設定

</details>

## 🐋 Dockerコンテナの操作方法

### 実行中のコンテナを確認
```bash
docker ps
```

**💡 何が表示される？**
現在動いているコンテナの一覧が表示されます。通常は以下の3つが動作しています：
- `php-apache` - ウェブサーバー
- `mysql` - データベース
- `mail` - メールサーバー

### PHPコンテナに入る（Laravel作業用）
```bash
docker container exec -it {コンテナ名} bash
```

**💡 コンテナに入ると何ができる？**
Laravelプロジェクトの作成や、artisanコマンドの実行が可能になります。

### 現在位置の確認
```bash
pwd
# 結果: /var/www/html
```

この場所が、ブラウザからアクセスできるWebサイトのルートディレクトリです。

## 🎨 Laravel プロジェクト作成

### 1️⃣ 初期ファイルのクリア
```bash
rm -rf public
```

**💡 なぜpublicディレクトリを削除？**
- Laravel は空のディレクトリにインストールする必要があります
- 初期状態でApache用のサンプルファイルが置かれているため、これを削除します

### 2️⃣ Laravelプロジェクトのインストール
⏰ **この処理は15～30分かかります**（初回のみ）

```bash
# 最新版Laravel（推奨）
composer create-project laravel/laravel --prefer-dist ./

# 特定バージョンを指定したい場合
# composer create-project laravel/laravel:^10.0 ./
```

**💡 Composerとは？**
PHPのパッケージ管理ツールです。Laravelや必要なライブラリを自動でダウンロード・インストールしてくれます。

### .envファイルを下記のように編集する
```diff
- APP_NAME=Laravel
+ APP_NAME={任意のプロジェクト名}

- DB_HOST=127.0.0.1
- DB_DATABASE=laravel
- DB_USERNAME=root
- DB_PASSWORD=
+ DB_HOST=mysql # docker-compose.ymlより
+ DB_DATABASE=sample # デフォルトで存在しているDB、変更してもOK
+ DB_USERNAME=root # docker-compose.ymlより
+ DB_PASSWORD=root # docker-compose.ymlより

- MAIL_HOST=mailhog
+ MAIL_HOST=mail
+ MAIL_PORT=1025
+ MAIL_FROM_ADDRESS=info@mail.com
```
<br>

### コンテナを再起動する
コンソールで起動中コンテナをキャンセルして、もう一度すぐに起動させる

```bash
docker-compose up
```
<br>

### ブラウザからアクセスして表示確認をする

```bash
http://localhost:8080 # docker-compose.ymlで指定しているポート
```
<br>

### 権限エラー（パーミッションエラー）が発生したら下記で解決するかも

```bash
chmod -R 777 storage && chmod -R 777 bootstrap
```
<br>

### artisanコマンドでマイグレーションを行う
```
php artisan migrate
```
<br>

---
<br>

## 日本語モードにするために、config/app.php を下記のように編集する

```diff
- 'timezone' => 'UTC',
+ 'timezone' => 'Asia/Tokyo',

- 'locale' => 'en',
+ 'locale' => 'ja',

- 'faker_locale' => 'en_US',
+ 'faker_locale' => 'ja_JP',

```
<br><br>

# メール確認

## Laravel の tinker を使ってメール送信テスト
コンテナに入ってから行う

```bash
php artisan tinker
Mail::raw('test mail',function($message){$message->to('test@example.com')->subject('test');});
```
<br>

## mailhog UI にアクセスし受信確認をする

```bash
http://localhost:8025/
```
<br><br>

# Laravel の再インストール

## 下記の中を空にする
```bash
/var/www/html
```
<br>

## コンポーザーを使って Laravel をインストールする
```bash
# バージョン指定なしで最新版となる
composer create-project laravel/laravel --prefer-dist ./

# バージョン指定あり
composer create-project laravel/laravel:^8.0 ./
composer create-project "laravel/laravel=9.*" ./
```
<br><br>

# Laravel を削除する

## 下記の中を空にする
```bash
/var/www/html
```
<br>

## ドキュメントルートを変更する

### apache2.conf の調整
```diff
- DocumentRoot /var/www/html/public
+ DocumentRoot /var/www/html
```

## 000-default.conf の調整
```diff
- DocumentRoot /var/www/html/public
+ DocumentRoot /var/www/html
```
<br>

## Docker を再ビルドする
```
docker-compose down
```

```
docker-compose build
```

```
docker-compose up
```
<br>

## 確認する

### ドキュメントルートとなった /var/www/html になにかファイルを置いて、ブラウザからアクセスする

```bash
http://localhost:8080
```
<br><br>

# クライアントソフトでデータベースの確認

## データベース操作するクライアントソフトをインストール

### いくつか存在するが、下記がおすすめ

- DBeaver
  - https://dbeaver.io/download/
- TablePlus
  - https://tableplus.com/

## クライアントソフトの設定を下記のようにしてリモート接続する

### docker-compose.yml に設定している内容

```bash
Host: localhost
Port: 3307 # docker-compose.ymlより
User: root # docker-compose.ymlより
Password: root # docker-compose.ymlより
```
<br>

## 「sample」というデータベースの中に「samples」というテーブルがあれば、Docker ビルドで
```
/config/mysql/initdb.d/init.sql
```
が実行されていてビルド時にデータベースを構築することも成功しているので、「init.sql」も利用できる
「sample」というデータベースはテストなので削除しても構わない
<br><br>

# CLI でデータベース操作

## mysql コンテナ内に入って mysql コンソール状態にする

下記コマンドを実行  
パスワードを求められるので、そのユーザーのものを入力する
```
docker exec -it {コンテナ名} mysql -u {ユーザー名} -p
```
<br><br>

# MySQLコマンド

#### データベース一覧表示
```
show databases;
```

#### データベース選択
```
use {データベース名};
```

#### テーブル一覧表示
```
show tables;
```

#### テーブル構造確認
```
desc {テーブル名};
```
<br><br>

# Docker コマンド
<br>

## コンテナに入る
```
docker container exec -it docker-rails-web-1 bash
```

## コンテナ起動・作成
```
docker-compose up
```

## コンテナ停止
```
docker-compose stop
```

## コンテナ・イメージ構築
```
docker-compose build
```

## コンテナ削除
```
docker-compose down
```

## コンテナ・イメージ・ボリューム削除
```
docker-compose down --rmi all --volumes --remove-orphans
```

## 未使用イメージ一括削除
```
docker image prune -a
```

---

## 📄 ライセンス

このプロジェクトは [MIT License](./LICENSE) の下で公開されています。

## 🤝 コントリビューション

学習リソースの改善提案は Issue でお気軽にお知らせください。

## 📚 関連リンク

- [Laravel公式ドキュメント](https://laravel.com/docs)
- [Docker公式ドキュメント](https://docs.docker.com/)
- [学習ガイド](./LEARNING.md)

---

**🎉 Laravel開発を楽しんでください！**

# npm が使えなかったら

## node と npm を消す
```bash
rm -rf /usr/local/bin/npm /usr/local/share/man/man1/node* ~/.npm
rm -rf /usr/local/lib/node*
rm -rf /usr/local/bin/node*
rm -rf /usr/local/include/node*

apt-get purge nodejs npm
apt autoremove
```
<br>

## node と npm をインストールする
```bash
curl -sL https://deb.nodesource.com/setup_lts.x | bash - # LTS
curl -sL https://deb.nodesource.com/setup_18.x | bash - # バージョン指定
apt install -y nodejs
```
