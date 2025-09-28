# 📚 Laravel + Docker 学習ガイド

このガイドでは、**DockerとLaravelを別々に理解**しながら、段階的に学習を進められるように設計されています。

## 🎯 学習の目標

このプロジェクトを通じて、以下を理解できるようになります：

- **Docker**: コンテナ技術の基本概念と実践的な使い方
- **Laravel**: PHPフレームワークの基礎と開発フロー
- **統合**: DockerとLaravelがどう連携するか

---

## 📋 学習の前提条件

### 必要な基礎知識
- **HTML/CSS**: ウェブページの基本構造
- **基本的なコマンドライン操作**: ファイル移動、ディレクトリ作成など
- **プログラミング経験**: どの言語でも構いません

### あると良い知識（必須ではありません）
- PHP の基本文法
- データベースの概念
- ウェブサーバーの仕組み

---

## 🚀 Stage 1: Docker基礎理解

### 1.1 Dockerとは何か？

**🐋 Docker = アプリケーション実行環境を箱詰めする技術**

従来の問題：
```
開発者A: 「私のPCでは動くのに...」
開発者B: 「PHPのバージョンが違うからかな？」
開発者C: 「MySQLの設定も微妙に違うし...」
```

Dockerの解決策：
```
🐋 コンテナ: [PHP + MySQL + Apache + 設定ファイル]
→ どこでも同じ環境で動作！
```

### 1.2 基本概念の理解

| 概念 | 説明 | 身近な例え |
|------|------|------------|
| **イメージ** | アプリの設計図 | 料理のレシピ |
| **コンテナ** | 実際に動いているアプリ | 作られた料理 |
| **Dockerfile** | イメージの作り方 | レシピの詳細手順 |
| **docker-compose** | 複数のコンテナの管理 | コース料理の進行表 |

### 1.3 このプロジェクトのDocker構成

```
docker-laravel/
├── 🐋 php-apache (ウェブサーバー)
│   ├── PHP 8.x
│   ├── Apache
│   └── Composer
├── 🗄️ mysql (データベース)
│   ├── MySQL
│   └── sample データベース
└── 📧 mail (メールサーバー)
    └── MailHog（開発用）
```

**💡 なぜ3つに分けるの？**
- **責任分離**: 各サービスが独立して動作
- **スケーラビリティ**: 必要に応じて個別に増強可能
- **保守性**: 一つの問題が他に影響しない

### 1.4 Docker操作の実践

#### 基本コマンドを覚えよう

```bash
# 📋 状況確認
docker ps                    # 動いているコンテナ一覧
docker images                # 使用可能なイメージ一覧

# 🚀 コンテナ操作
docker-compose up            # 全サービス起動
docker-compose down          # 全サービス停止
docker-compose build         # イメージ再構築

# 🔧 トラブルシューティング
docker logs {コンテナ名}      # ログ確認
docker exec -it {コンテナ名} bash  # コンテナ内に入る
```

---

## 🎨 Stage 2: Laravel基礎理解

### 2.1 Laravelとは何か？

**⚡ Laravel = PHPでWebアプリを素早く作るフレームワーク**

フレームワークなし：
```php
// 全部自分で書く必要がある
- データベース接続処理
- ルーティング（URL処理）
- セキュリティ対策
- フォーム処理
- ...
```

Laravelあり：
```php
// 最小限のコードで高機能なアプリが作れる
Route::get('/users', [UserController::class, 'index']);
// ↑ この1行でユーザー一覧ページができる！
```

### 2.2 Laravel基本構成

```
laravel-project/
├── 📁 app/           # アプリケーションの核となるコード
│   ├── Models/       # データベースとやりとり
│   ├── Controllers/  # ビジネスロジック
│   └── ...
├── 📁 resources/     # フロントエンド関連
│   ├── views/        # HTMLテンプレート（Blade）
│   ├── css/          # スタイルシート
│   └── js/           # JavaScript
├── 📁 routes/        # URL設定
├── 📁 database/      # データベース設定・マイグレーション
├── 📁 public/        # ウェブに公開されるファイル
└── 📄 .env           # 環境設定（重要！）
```

### 2.3 Laravel開発フロー

#### 典型的な開発手順
```
1. 🗄️ モデル作成 (データ構造定義)
   ↓
2. 📄 マイグレーション実行 (データベース構築)
   ↓
3. 🎮 コントローラー作成 (ビジネスロジック)
   ↓
4. 🛣️ ルート定義 (URL設定)
   ↓
5. 👁️ ビュー作成 (画面デザイン)
   ↓
6. 🧪 テスト (動作確認)
```

### 2.4 重要なartisanコマンド

```bash
# 🏗️ プロジェクト構築
php artisan key:generate     # アプリケーションキー生成
php artisan migrate          # データベース構築

# 📁 ファイル生成
php artisan make:model User      # モデル作成
php artisan make:controller UserController  # コントローラー作成
php artisan make:migration create_users_table  # マイグレーション作成

# 🔧 開発支援
php artisan tinker           # 対話型コンソール
php artisan route:list       # ルート一覧表示
php artisan serve            # 開発サーバー起動
```

---

## 🔗 Stage 3: Docker + Laravel統合理解

### 3.1 なぜDockerでLaravelを動かすのか？

#### 従来の問題
```
😵 開発者の悩み：
- PHPのバージョン管理が面倒
- MySQLのインストールでつまずく
- 新しいメンバーの環境構築に半日かかる
- 「私の環境では動くのに...」問題
```

#### Dockerによる解決
```
😊 Dockerの恩恵：
- 設定済み環境を5分で構築
- チーム全員が同一環境
- 本番環境との差異を最小化
- 環境破壊の心配なし
```

### 3.2 このプロジェクトでの統合ポイント

#### ファイル共有の仕組み
```
ホストPC          Docker コンテナ
┌─────────────┐    ┌─────────────────┐
│ ./html/     │ ←→ │ /var/www/html   │
│ (Laravelコード)│    │ (実行環境)        │
└─────────────┘    └─────────────────┘
```

**💡 これにより**：
- ホストPCでコード編集
- コンテナ内で即座に反映
- 環境構築不要でLaravel開発

#### 環境設定の分離
```
Docker側 (docker-compose.yml):
  MYSQL_ROOT_PASSWORD: root

Laravel側 (.env):
  DB_HOST=mysql
  DB_PASSWORD=root
```

**💡 この設計により**：
- Laravel設定とDocker設定が明確に分離
- それぞれの役割を理解しやすい

### 3.3 開発ワークフロー実践

#### 1. 環境起動 → 2. Laravel作業 → 3. 確認
```bash
# 🐋 Docker環境起動
docker-compose up

# 🎨 Laravelコンテナに入る
docker exec -it {php-apache-container} bash

# ⚡ Laravel作業
composer create-project laravel/laravel .
php artisan migrate
php artisan make:controller WelcomeController

# 👁️ ブラウザで確認
# http://localhost:8080
```

---

## 🛠️ Stage 4: 実践プロジェクト

### 4.1 チュートリアル：簡単なブログシステム

#### Goal: 記事の投稿・表示ができるシンプルなブログ

#### Step 1: 環境準備
```bash
# Docker起動
docker-compose up

# Laravelコンテナに入る
docker exec -it {container-name} bash

# Laravel新規作成
composer create-project laravel/laravel .
```

#### Step 2: データベース設計
```bash
# マイグレーション作成
php artisan make:migration create_posts_table

# postsテーブル設計
Schema::create('posts', function (Blueprint $table) {
    $table->id();
    $table->string('title');
    $table->text('content');
    $table->timestamps();
});

# マイグレーション実行
php artisan migrate
```

#### Step 3: モデル作成
```bash
php artisan make:model Post
```

#### Step 4: コントローラー作成
```bash
php artisan make:controller PostController --resource
```

#### Step 5: ルート定義
```php
// routes/web.php
Route::resource('posts', PostController::class);
```

#### Step 6: ビュー作成
```php
<!-- resources/views/posts/index.blade.php -->
@extends('layouts.app')

@section('content')
    <h1>ブログ記事一覧</h1>
    @foreach($posts as $post)
        <article>
            <h2>{{ $post->title }}</h2>
            <p>{{ $post->content }}</p>
        </article>
    @endforeach
@endsection
```

### 4.2 学習ポイントの確認

このチュートリアルを通じて以下を確認できます：

#### Docker面
- ✅ コンテナの起動・停止
- ✅ コンテナ内でのコマンド実行
- ✅ ホストとコンテナ間のファイル共有

#### Laravel面
- ✅ プロジェクト作成からデプロイまでの流れ
- ✅ MVC アーキテクチャの理解
- ✅ Eloquent ORM の基本使用

#### 統合面
- ✅ Docker環境でのLaravel開発フロー
- ✅ データベース接続の設定
- ✅ 開発効率の向上

---

## 🎓 Stage 5: 次のステップ

### 5.1 スキルアップの方向性

#### Laravel深掘り
- **認証システム**: Laravel Breeze, Jetstream
- **API開発**: RESTful API, Laravel Passport
- **テスト**: PHPUnit, Feature Test
- **パフォーマンス**: キューシステム, キャッシュ戦略

#### Docker/インフラ深掘り
- **本番環境構築**: Nginx, Redis追加
- **CI/CD**: GitHub Actions との連携
- **監視・ログ**: 本格的な運用体制
- **セキュリティ**: コンテナセキュリティベストプラクティス

#### フルスタック開発
- **フロントエンド**: Vue.js, React とのSPA構築
- **モバイル**: Flutter, React Native連携
- **クラウド**: AWS, GCP でのコンテナデプロイ

### 5.2 学習リソース

#### 公式ドキュメント
- [Laravel公式ドキュメント](https://laravel.com/docs)
- [Docker公式ドキュメント](https://docs.docker.com/)

#### 実践的学習
- Laravel公式チュートリアル
- Docker Hub での様々なイメージ探索
- GitHub での実際のプロジェクト分析

#### コミュニティ
- Laravel日本ユーザーグループ
- Docker Community
- Qiita, Zenn での技術記事

---

## 🎯 学習チェックリスト

### Docker基礎 ✅
- [ ] コンテナとイメージの違いを説明できる
- [ ] docker-compose.yml の役割を理解している
- [ ] 基本的なDockerコマンドを使える
- [ ] コンテナ間の通信方法を理解している

### Laravel基礎 ✅
- [ ] MVCアーキテクチャを説明できる
- [ ] Eloquent ORM の基本的な使い方を知っている
- [ ] マイグレーションの目的と使い方を理解している
- [ ] Bladeテンプレートエンジンを使える

### 統合理解 ✅
- [ ] Docker環境でLaravel開発ができる
- [ ] 環境設定ファイルの役割分担を理解している
- [ ] トラブルシューティングの基本ができる
- [ ] 開発フローを一通り実行できる

---

## 🤝 学習サポート

### 困った時は

1. **エラーメッセージを読む**: 大抵の解決方法はエラーメッセージに書いてあります
2. **ログを確認**: `docker logs {container-name}` でトラブル箇所を特定
3. **公式ドキュメント**: 最も正確で最新の情報源
4. **コミュニティ**: Stack Overflow, Qiita で似た問題を検索

### よくある問題と解決方法

#### Docker関連
```bash
# ポート衝突
Error: Port 8080 is already in use
→ Solution: 他のアプリを停止するか、ポート番号変更

# 権限エラー
Permission denied
→ Solution: chmod -R 777 storage bootstrap
```

#### Laravel関連
```bash
# .env not found
Please create application key
→ Solution: php artisan key:generate

# Migration error
Database connection error
→ Solution: .envファイルのDB設定確認
```

---

**🎉 学習の旅を楽しんでください！**

段階的に進めていけば、必ずDockerとLaravelの両方をマスターできます。