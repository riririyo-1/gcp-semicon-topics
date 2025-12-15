# gcp-semicon-topics

![Status](https://img.shields.io/badge/Status-Development-blue?style=flat-square)
![Python](https://img.shields.io/badge/Python-3.12-3776AB?style=flat-square&logo=python&logoColor=white)
![GCP](https://img.shields.io/badge/Google_Cloud-4285F4?style=flat-square&logo=google-cloud&logoColor=white)
![Terraform](https://img.shields.io/badge/Terraform-7B42BC?style=flat-square&logo=terraform&logoColor=white)

<br>

## 概要

### 要件

下記の 2 プロジェクトで収集した記事群から、半導体関連記事のみを一元管理し、可視化・配信したい。

- A 手動記事収集：https://github.com/riririyo-1/gcp-notion-automation
- B 自動記事収集：https://github.com/riririyo-1/gcp-semicon-survey-automation

### 機能

- **A 手動記事収集**

  - スマホで閲覧した記事を notion DB に登録
  - 日付・要約・ラベル・出典を、毎日定時に自動で付与（notion API・openAI API）

- **B 自動記事収集**

  - RSS フィードで、指定した関連サイトから記事を収集し、GCP 上の DB に保存
  - 日付・要約・ラベル・出典を、毎日定時に自動で付与（openAI API）

- **今回作成アプリ**

  - A, B で得られた記事から、"半導体"のタグが付与された記事を抽出して DB へ保存
  - 半導体カテゴリ（大項目・小項目）を毎日定時に自動で付与（openAI API）
  - 簡単な web アプリで記事を閲覧できるようにする
    - Google アカウントでログイン認証
    - 表形式で記事を一覧表示
      - フィルタリング機能（日付範囲・出典・ラベル・収集方法・半導体カテゴリ）
      - カテゴリをプルダウンで UI から更新できるようにする
      - ユーザーがコメント列にコメントを追加できるようにする（ユーザー識別は不要）

<br>

## 開発環境

### コーディング環境

- **OS:** Ubuntu 22.04
- **Editor:** VS Code / Google Antigravity IDE

### LLM 活用・開発フロー

自然言語中心の開発スタイルを採用。

- **Coding:** Claude Code / GitHub Copilot / Gemini
- **Infra:** Terraform (GCP 状態を CLI で確認しながら宣言的に記述)

### モダン開発プラクティス

運用の手間を極小化し、本質的なロジック（プロンプト調整など）に集中するための構成。

- **CI/CD (GitHub Actions):**
  - `main` ブランチへの Push をトリガーに、変更検出 → Docker ビルド → Artifact Registry への Push → Cloud Run へのデプロイを完全自動化。
  - **変更検出ベース:** `dorny/paths-filter` を使用し、変更のあったコンポーネントのみビルド・デプロイ（高速化・コスト削減）。
  - Terraform の `plan` / `apply` もワークフローに統合済み（`infra/` 変更時のみ実行）。
  - **OIDC (OpenID Connect):** サービスアカウントキー（JSON）を発行・保存せず、セキュアに GCP 認証を行う。

<br>

## 技術スタック

### フロントエンド

- **フレームワーク**: Next.js 15 (App Router)
- **言語**: TypeScript
- **UI**: Tailwind CSS, shadcn/ui
- **認証**: NextAuth.js (Google OAuth)
- **状態管理**: React Server Components 中心
- **パッケージマネージャー**: pnpm

### バックエンド（バッチ処理）

- **言語**: Python 3.12
- **外部 API**:
  - Notion API（Manual Source 連携）
  - OpenAI API（カテゴリ生成）

### データベース

- **DB**: Cloud SQL for PostgreSQL 14+
- **起動ポリシー**: ON_DEMAND（コスト最適化）
  - アクセス時に自動起動、アイドル時に自動停止
  - 1 日 2 回のバッチ処理と低頻度の Web アクセスに最適
  - 常時稼働と比較して約 80%のコスト削減を実現
- **スキーマ管理**: マイグレーションスクリプト（`scripts/init_db.sql`）

### インフラストラクチャ

- **IaC**: Terraform
- **コンテナレジストリ**: Artifact Registry
- **CI/CD**: GitHub Actions
- **認証**: Workload Identity（OIDC）
- **シークレット管理**: Secret Manager
- **スケジューラー**: Cloud Scheduler

<br>

## アーキテクチャ

### 全体構成図

```mermaid
graph TB
    subgraph "手動記事収集（既存）"
        A1[スマホで記事閲覧] --> A2[Notion DB]
        A2 --> A3[Cloud Run Jobs<br/>メタデータ付与]
        A3 --> A2
    end

    subgraph "自動記事収集（既存）"
        B1[RSS Feed] --> B2[Cloud Run Jobs<br/>RSS Collector]
        B2 --> B3[Cloud SQL<br/>PostgreSQL]
        B3 --> B4[Cloud Run Jobs<br/>Metadata Generator]
        B4 --> B3
    end

    subgraph "半導体TOPICS管理（新規）"
        C1[Cloud Run Jobs<br/>Article Collector] --> C2[Cloud SQL<br/>PostgreSQL<br/>半導体記事DB]
        C2 --> C3[Cloud Run Jobs<br/>Metadata Generator]
        C3 --> C2
        C2 --> C4[Cloud Run<br/>Next.js Frontend]
        C5[Google OAuth] --> C4
        C6[ユーザー] --> C4
        C7[Cloud Scheduler] --> C1
        C7 --> C3
    end

    A2 -.半導体タグ記事.-> C1
    B3 -.半導体タグ記事.-> C1

    style A2 fill:#fff3e0
    style B3 fill:#fff3e0
    style C2 fill:#c8e6c9
    style C4 fill:#e1f5ff
```

### GCP リソース構成

```mermaid
graph TB
    subgraph "GitHub"
        GH[GitHub Actions<br/>CI/CD Pipeline]
    end

    subgraph "GCP Project"
        subgraph "Compute"
            CR1[Cloud Run Jobs<br/>Article Collector<br/>timeout: 3600s]
            CR2[Cloud Run Jobs<br/>Metadata Generator<br/>timeout: 3600s]
            CR3[Cloud Run<br/>Frontend]
        end

        subgraph "Storage"
            SQL[Cloud SQL<br/>PostgreSQL<br/>半導体記事DB]
            AR[Artifact Registry<br/>Container Images]
        end

        subgraph "Automation"
            CS[Cloud Scheduler<br/>定時実行トリガー]
        end

        subgraph "Security"
            SM[Secret Manager<br/>API Keys & Credentials]
            IAM[IAM & OIDC<br/>Workload Identity]
            OAUTH[Google OAuth<br/>ユーザー認証]
        end

        subgraph "External Data Sources"
            MANUAL_COLLECTED_DB[Notion API<br/>Manual Source]
            AUTO_COLLECTED_DB[Cloud SQL<br/>RSS Source]
        end
    end

    subgraph "External Services"
        OPENAI[OpenAI API<br/>カテゴリ付与]
    end

    GH -->|OIDC認証| IAM
    GH -->|Push Image| AR
    GH -->|Deploy| CR1
    GH -->|Deploy| CR2
    GH -->|Deploy| CR3

    CS -->|HTTP POST| CR1
    CS -->|HTTP POST| CR2

    MANUAL_COLLECTED_DB -->|半導体タグ記事取得| CR1
    AUTO_COLLECTED_DB -->|半導体タグ記事取得| CR1

    CR1 -->|記事保存| SQL
    CR2 -->|カテゴリ更新| SQL
    CR3 -->|記事取得・更新| SQL

    CR1 -.読み取り.-> SM
    CR2 -.読み取り.-> SM
    CR3 -.読み取り.-> SM

    CR2 -->|カテゴリ生成| OPENAI
    CR3 -->|認証| OAUTH

    AR -.Image Pull.-> CR1
    AR -.Image Pull.-> CR2
    AR -.Image Pull.-> CR3

    style SQL fill:#c8e6c9
    style CR3 fill:#e1f5ff
    style SM fill:#ffb74d
    style IAM fill:#ffb74d
    style OAUTH fill:#ffb74d
```

#### Cloud Run Jobs 設定

- タイムアウト: 3600 秒（1 時間）
- リトライ: 最大 1 回
- メモリ: 1GB
- CPU: 1

#### 実行スケジュール

- **Article Collector**: 毎日 4:00 実行
- **Metadata Generator**: 毎日 6:00 実行

※Cloud Scheduler で定義（Cron 式: `0 4 * * *`、`0 6 * * *`）

<br>

### DB メタデータ構成

#### A 手動収集記事 DB のテーブル（既存）

| カラム  | 型     | 説明                       |
| ------- | ------ | -------------------------- |
| ID      | UUID   | 識別子                     |
| Date    | DATE   | 記事の公開日               |
| Title   | TEXT   | 記事のタイトル             |
| URL     | TEXT   | 記事の URL                 |
| Tags    | TEXT[] | 記事のカテゴリやキーワード |
| Summary | TEXT   | 記事の要約                 |
| Source  | TEXT   | 記事の出典元               |
| 作成者  | TEXT   | 記事を登録したユーザー     |

#### B 自動収集記事 DB のテーブル（既存）

| カラム             | 型           | 説明                                     |
| ------------------ | ------------ | ---------------------------------------- |
| id                 | UUID         | プライマリキー                           |
| title              | VARCHAR(500) | 記事タイトル                             |
| url                | TEXT         | 記事 URL（ユニーク）                     |
| source             | VARCHAR(200) | 記事出典元                               |
| image_url          | TEXT         | 記事トップ画像 URL                       |
| content            | TEXT         | 記事本文（Beautiful Soup で抽出）        |
| published_date     | TIMESTAMP    | 記事公開日（AI 自動付与）                |
| summary            | TEXT         | 記事要約（AI 自動付与）                  |
| tags               | TEXT[]       | タグ（AI 自動付与）                      |
| created_at         | TIMESTAMP    | 作成日時                                 |
| updated_at         | TIMESTAMP    | 更新日時                                 |
| metadata_generated | BOOLEAN      | メタデータ付与済みフラグ                 |
| INDEX              | -            | idx_published_date, idx_source, idx_tags |

**クロスプロジェクトアクセスの注意事項:**

B 自動収集記事 DB は別 GCP プロジェクト([gcp-semicon-survey-automation](https://github.com/riririyo-1/gcp-semicon-survey-automation))で運用されているため、以下の点を確認する必要がある。

1. **ネットワーク接続の確認**

   - Cloud SQL の Private IP または Public IP 設定
   - VPC Peering またはパブリックアクセスの許可設定
   - ファイアウォールルールの確認

2. **IAM 権限の設定**

   - CI/CD で使用するサービスアカウント(GCP_SERVICE_ACCOUNT)に対して、**両方のプロジェクト**で以下の権限が必要:
     - 本プロジェクト: Cloud SQL Client, Secret Manager Admin
     - B 自動収集プロジェクト: Cloud SQL Client, IAM Role Admin(接続権限付与用)
   - B 自動収集 DB 側で、本プロジェクトのサービスアカウントに対して Cloud SQL 接続権限を付与

3. **接続情報の管理**
   - `AUTO_COLLECTED_DB_HOST`: B の Cloud SQL インスタンスの IP アドレス
   - `AUTO_COLLECTED_DB_PASSWORD`: 別プロジェクトの DB パスワードを Secret Manager で安全に管理

#### 半導体記事 DB のテーブル（今回作成）

| カラム              | 型           | 説明                                                                      |
| ------------------- | ------------ | ------------------------------------------------------------------------- |
| id                  | UUID         | プライマリキー                                                            |
| registrant          | VARCHAR(200) | 記事を登録したユーザー（auto の場合は、"System"）                         |
| title               | VARCHAR(500) | 記事タイトル                                                              |
| url                 | TEXT         | 記事 URL（ユニーク）                                                      |
| image_url           | TEXT         | 記事トップ画像 URL                                                        |
| published_date      | TIMESTAMP    | 記事公開日                                                                |
| summary             | TEXT         | 記事要約                                                                  |
| tags                | TEXT[]       | タグ（記事のカテゴリやキーワード）                                        |
| source              | VARCHAR(200) | 記事出典元                                                                |
| collection_method   | VARCHAR(50)  | ☆ 収集方法（'manual' or 'auto'）                                          |
| major_category      | VARCHAR(100) | ☆ 半導体カテゴリ（大項目）                                                |
| minor_category      | VARCHAR(100) | ☆ 半導体カテゴリ（小項目）                                                |
| comment             | TEXT         | ☆ ユーザーコメント                                                        |
| distribution_status | TEXT[]       | ☆ TOPICS 配信ステータス（例：["2025 年 11 月号"]）                        |
| created_at          | TIMESTAMP    | 作成日時                                                                  |
| updated_at          | TIMESTAMP    | 更新日時                                                                  |
| category_generated  | BOOLEAN      | カテゴリ付与済みフラグ                                                    |
| INDEX               | -            | idx_published_date, idx_source, idx_collection_method, idx_major_category |

☆ は半導体記事 DB 特有のカラム

<br>

## CI/CD フロー

変更検出ベースの効率的なデプロイワークフローを実装。

```mermaid
graph TB
    A[Push to main] --> B[変更検出<br/>dorny/paths-filter]

    B --> C{変更されたコンポーネント}

    C -->|frontend/| D[Frontend<br/>Build & Deploy]
    C -->|jobs/article-collector/| E[Article Collector<br/>Build & Deploy]
    C -->|jobs/metadata-generator/| F[Metadata Generator<br/>Build & Deploy]
    C -->|infra/| G[Terraform<br/>Plan & Apply]

    D --> H[Deployment Summary]
    E --> H
    F --> H
    G --> H

    style A fill:#e1f5ff
    style B fill:#fff3e0
    style C fill:#fff3e0
    style D fill:#c8e6c9
    style E fill:#c8e6c9
    style F fill:#c8e6c9
    style G fill:#ffb74d
    style H fill:#f3e5f5
```

### ワークフローの特徴

- **変更検出:** `dorny/paths-filter` で変更されたディレクトリを検出
- **条件付き実行:** 変更のあったコンポーネントのみビルド・デプロイ
- **並列実行:** 複数のビルドジョブが同時実行（高速化）
- **コスト削減:** 不要なビルド・デプロイをスキップ
- **OIDC 認証:** サービスアカウントキー不要のセキュアな認証方式

## アーキテクチャ設計原則

### クリーンアーキテクチャの採用

本プロジェクトでは、保守性と拡張性を重視し、**クリーンアーキテクチャ**を採用する。

#### レイヤー構成

```text
┌─────────────────────────────────────┐
│   プレゼンテーション層               │  ← UI、API、コントローラー
│   (app/, components/)               │
├─────────────────────────────────────┤
│   ドメイン層                         │  ← ビジネスロジック（依存なし）
│   (domain/entities/, usecases/)    │
├─────────────────────────────────────┤
│   インフラストラクチャ層             │  ← DB、外部API、フレームワーク
│   (infrastructure/)                │
└─────────────────────────────────────┘
```

#### 依存関係のルール

- **外側の層は内側の層に依存できる**が、**内側の層は外側の層に依存してはならない**
- ドメイン層は、データベースや外部 API の実装詳細を知らない（リポジトリインターフェースのみ定義）
- インフラストラクチャ層が、ドメイン層のインターフェースを実装する（依存性逆転の原則）

#### DB 変更時の影響範囲

例：PostgreSQL → MySQL、Firestore への変更時

- **変更が必要な箇所**: `infrastructure/database/` 配下のみ
  - `PostgreSQLClient.ts` → `MySQLClient.ts` or `FirestoreClient.ts`
  - `ArticleRepository.ts` の実装部分のみ
- **変更不要な箇所**:
  - ドメイン層（`domain/entities/`, `domain/usecases/`）
  - プレゼンテーション層（`app/`, `components/`）
  - リポジトリインターフェース（`domain/repositories/`）

この設計により、DB の変更が最小限の修正で済み、ビジネスロジックへの影響を防ぐ。

<br>

## Folder Structure

```text
gcp-semicon-topics/
├── jobs/
│   ├── article-collector/           # 半導体記事収集バッチ
│   │   ├── main.py                  # エントリーポイント
│   │   ├── domain/                  # ドメイン層
│   │   │   ├── entities/
│   │   │   │   └── Article.py
│   │   │   ├── repositories/        # リポジトリインターフェース
│   │   │   │   ├── IManualCollectedRepository.py
│   │   │   │   ├── IAutoCollectedRepository.py
│   │   │   │   └── IArticleRepository.py
│   │   │   └── usecases/
│   │   │       └── CollectSemiconductorArticles.py
│   │   ├── infrastructure/          # インフラストラクチャ層
│   │   │   ├── manual_collected/
│   │   │   │   └── ManualCollectedDbClient.py  # Notion API実装
│   │   │   ├── database/
│   │   │   │   ├── PostgreSQLClient.py
│   │   │   │   └── repositories/
│   │   │   │       └── ArticleRepository.py
│   │   │   └── auto_collected/
│   │   │       └── AutoCollectedDbClient.py # 自動収集DB接続
│   │   ├── requirements.txt
│   │   └── Dockerfile
│   ├── metadata-generator/          # 半導体カテゴリ付与バッチ
│   │   ├── main.py                  # エントリーポイント
│   │   ├── domain/                  # ドメイン層
│   │   │   ├── entities/
│   │   │   │   └── Article.py
│   │   │   ├── repositories/        # リポジトリインターフェース
│   │   │   │   └── IArticleRepository.py
│   │   │   └── usecases/
│   │   │       └── GenerateCategories.py
│   │   ├── infrastructure/          # インフラストラクチャ層
│   │   │   ├── database/
│   │   │   │   ├── PostgreSQLClient.py
│   │   │   │   └── repositories/
│   │   │   │       └── ArticleRepository.py
│   │   │   └── ai/
│   │   │       └── OpenAIClient.py  # OpenAI API実装
│   │   ├── requirements.txt
│   │   └── Dockerfile
│   └── config/
│       └── category_definitions.yaml # カテゴリ定義ファイル
│
├── frontend/                        # Next.js Webアプリ
│   ├── src/
│   │   ├── app/                     # App Router（プレゼンテーション層）
│   │   │   ├── page.tsx             # トップページ（記事一覧）
│   │   │   ├── layout.tsx           # 共通レイアウト
│   │   │   ├── login/
│   │   │   │   └── page.tsx         # Google OAuth ログインページ
│   │   │   └── api/
│   │   │       ├── articles/
│   │   │       │   ├── route.ts     # 記事一覧取得API
│   │   │       │   └── [id]/
│   │   │       │       └── route.ts # 記事更新API（カテゴリ・コメント）
│   │   │       └── auth/
│   │   │           └── [...nextauth]/
│   │   │               └── route.ts # NextAuth設定
│   │   ├── components/              # UIコンポーネント（プレゼンテーション層）
│   │   │   ├── ArticleTable.tsx     # 記事一覧テーブル
│   │   │   ├── FilterBar.tsx        # フィルタリングUI
│   │   │   ├── CategorySelector.tsx # カテゴリプルダウン
│   │   │   ├── CommentEditor.tsx    # コメント編集
│   │   │   └── Header.tsx           # ヘッダー（ログイン状態表示）
│   │   ├── domain/                  # ドメイン層（ビジネスロジック）
│   │   │   ├── entities/            # エンティティ
│   │   │   │   └── Article.ts       # 記事エンティティ
│   │   │   ├── repositories/        # リポジトリインターフェース
│   │   │   │   └── IArticleRepository.ts
│   │   │   └── usecases/            # ユースケース
│   │   │       ├── GetArticles.ts   # 記事一覧取得
│   │   │       ├── UpdateArticleCategory.ts # カテゴリ更新
│   │   │       └── AddComment.ts    # コメント追加
│   │   ├── infrastructure/          # インフラストラクチャ層
│   │   │   ├── database/            # データベース実装
│   │   │   │   ├── PostgreSQLClient.ts # PostgreSQL接続
│   │   │   │   └── repositories/
│   │   │   │       └── ArticleRepository.ts # リポジトリ実装
│   │   │   └── auth/
│   │   │       └── NextAuthProvider.ts # 認証プロバイダー
│   │   └── types/                   # 共通型定義
│   │       ├── article.ts           # 記事型定義
│   │       └── filter.ts            # フィルタ型定義
│   ├── package.json
│   ├── next.config.js
│   ├── tsconfig.json
│   └── Dockerfile
│
├── infra/                           # Terraform IaC
│   ├── main.tf                      # メインリソース定義
│   ├── variables.tf                 # 変数定義
│   ├── outputs.tf                   # 出力定義
│   ├── backend.tf                   # バックエンド設定（GCS）
│   ├── provider.tf                  # プロバイダー設定
│   └── modules/                     # Terraformモジュール
│       ├── cloud_run/
│       ├── cloud_sql/
│       ├── cloud_scheduler/
│       └── secret_manager/
│
├── .github/
│   └── workflows/
│       └── deploy.yml               # CI/CDパイプライン
│
├── scripts/
│   └── init_db.sql                  # DB初期化スクリプト
│
├── docs/                            # ドキュメント
│
├── .gitignore
├── CLAUDE.md
└── README.md
```

<br>

## 環境変数

### GitHub Secrets（手動設定）

以下のシークレットを GitHub リポジトリに設定する。
CI/CD パイプライン実行時に、これらのシークレットが GCP Secret Manager へ自動的に登録される。

```bash
# GCP認証
GCP_PROJECT_ID=your-project-id
GCP_WORKLOAD_IDENTITY_PROVIDER=projects/xxx/locations/global/workloadIdentityPools/xxx/providers/xxx
GCP_SERVICE_ACCOUNT=your-sa@your-project.iam.gserviceaccount.com

# Notion API
NOTION_API_KEY=secret_xxx
NOTION_DATABASE_ID=xxx

# Auto Collected Database
AUTO_COLLECTED_DB_HOST=xxx
AUTO_COLLECTED_DB_NAME=xxx
AUTO_COLLECTED_DB_USER=xxx
AUTO_COLLECTED_DB_PASSWORD=xxx

# OpenAI API
OPENAI_API_KEY=sk-xxx

# Cloud SQL
DB_NAME=semiconductor_articles
DB_USER=postgres
DB_PASSWORD=xxx

# NextAuth（フロントエンド）
NEXTAUTH_SECRET=your-secret-key
GOOGLE_CLIENT_ID=your-google-client-id
GOOGLE_CLIENT_SECRET=your-google-client-secret
```

### Secret Manager（自動登録）

GitHub Actions のデプロイワークフローが GitHub Secrets の値を Secret Manager へ自動登録する。
各 Cloud Run サービス・ジョブは、Secret Manager から環境変数として値を取得する。

**登録されるシークレット:**

- `notion-api-key`
- `notion-database-id`
- `auto-collected-db-host`
- `auto-collected-db-name`
- `auto-collected-db-user`
- `auto-collected-db-password`
- `openai-api-key`
- `db-password`
- `nextauth-secret`
- `google-oauth-client-id`
- `google-oauth-client-secret`

<br>

## 構築手順

### 事前準備

#### 0. ツールの準備

##### Homebrew のインストール

```bash
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"

echo >> /home/{user name}/.bashrc
echo 'eval "$(/home/linuxbrew/.linuxbrew/bin/brew shellenv)"' >> /home/{user name}/.bashrc
eval "$(/home/linuxbrew/.linuxbrew/bin/brew shellenv)"

brew --version
```

##### 必要なツールのインストール

```bash
# Terraform
brew install hashicorp/tap/terraform

# Google Cloud SDK (Linux)
sudo snap install google-cloud-cli --classic

# Google Cloud SDK (macOS)
brew install --cask google-cloud-sdk

# GitHub CLI
brew install gh

# PostgreSQL クライアント
brew install postgresql@15
```

#### 1. GCP プロジェクトの準備

- GCP プロジェクトの作成
- GCP プロジェクト 支払いアカウントの設定

#### 2. GCP ログインとプロジェクト設定

```bash
# 環境変数設定
export PROJECT_ID="gcp-semicon-topics"
export REGION="asia-northeast1"

# GCPログイン（Terraform実行に必要）
gcloud auth login
gcloud auth application-default login

# プロジェクトIDを設定
gcloud config set project $PROJECT_ID
gcloud auth application-default set-quota-project $PROJECT_ID
```

#### 3. 必要な GCP API を有効化

```bash
# Terraform実行に必要なAPIを一括有効化
gcloud services enable \
  compute.googleapis.com \
  cloudresourcemanager.googleapis.com \
  sqladmin.googleapis.com \
  run.googleapis.com \
  artifactregistry.googleapis.com \
  cloudscheduler.googleapis.com \
  secretmanager.googleapis.com \
  iam.googleapis.com \
  iamcredentials.googleapis.com \
  sts.googleapis.com \
  cloudbuild.googleapis.com \
  servicenetworking.googleapis.com
```

※ API の有効化には数分かかる場合がある

#### 4. env ファイルの作成

プロジェクトルートに `.env` ファイルを作成し、以下の内容を手動で記載する。

```bash
# GCP認証
GCP_PROJECT_ID=your-project-id
GCP_WORKLOAD_IDENTITY_PROVIDER=projects/xxx/locations/global/workloadIdentityPools/xxx/providers/xxx
GCP_SERVICE_ACCOUNT=your-sa@your-project.iam.gserviceaccount.com

# Notion API
NOTION_API_KEY=secret_xxx
NOTION_DATABASE_ID=xxx

# Auto Collected Database
AUTO_COLLECTED_DB_HOST=xxx
AUTO_COLLECTED_DB_NAME=xxx
AUTO_COLLECTED_DB_USER=xxx
AUTO_COLLECTED_DB_PASSWORD=xxx

# OpenAI API
OPENAI_API_KEY=sk-xxx

# Cloud SQL
DB_NAME=semiconductor_articles
DB_USER=postgres
DB_PASSWORD=xxx

# NextAuth（フロントエンド）
NEXTAUTH_SECRET=your-secret-key
GOOGLE_CLIENT_ID=your-google-client-id
GOOGLE_CLIENT_SECRET=your-google-client-secret
```

### アプリケーションファイルの作成

### Terraform Setup

### CI/CD 自動デプロイ

#### 1. Github Secrets の登録

| Secret 名      | 設定値             | 説明                |
| -------------- | ------------------ | ------------------- |
| GCP_PROJECT_ID | gcp-semicon-topics | GCP プロジェクト ID |

#### 2. GitHub Actions ワークフローの作成

`.github/workflows/deploy.yml` を作成。

### 動作確認
