# コード解析ガイド

## パッケージ・ビルドシステムの検出

プロジェクトルートと一般的なサブディレクトリを走査し、以下のマーカーを探す:

| ファイル | ビルドシステム | 言語/ランタイム |
|------|-------------|-----------------|
| `package.json` | npm/yarn/pnpm | JavaScript/TypeScript |
| `tsconfig.json` | TypeScript compiler | TypeScript |
| `requirements.txt` / `pyproject.toml` / `setup.py` | pip/poetry/setuptools | Python |
| `Cargo.toml` | Cargo | Rust |
| `go.mod` | Go modules | Go |
| `pom.xml` | Maven | Java/Kotlin |
| `build.gradle` / `build.gradle.kts` | Gradle | Java/Kotlin |
| `Gemfile` | Bundler | Ruby |
| `*.csproj` / `*.sln` | dotnet/MSBuild | C# |
| `Makefile` | Make | Any |
| `Dockerfile` / `docker-compose.yml` | Docker | Containerized |
| `serverless.yml` / `template.yaml` | Serverless/SAM | Cloud functions |
| `cdk.json` / `cdktf.json` | CDK/CDKTF | Infrastructure |

## フレームワーク検出のパターン

インポートと設定を走査してフレームワークを特定する:
- **React**: `import React`, `jsx`/`tsx` ファイル, `react-dom`
- **Next.js**: `next.config.js`, `pages/` または `app/` のディレクトリ構造
- **Express**: `require('express')`, `app.get/post/use` のパターン
- **FastAPI**: `from fastapi import`, `@app.get` デコレータ
- **Django**: `INSTALLED_APPS` を持つ `settings.py`, `urls.py`, `models.py`
- **Spring Boot**: `@SpringBootApplication`, `application.properties/yml`
- **Rails**: `config/routes.rb`, `app/controllers/`, `ActiveRecord`

## ソースファイルの分類

すべてのソースファイルを次のいずれかのカテゴリに分類する:
- **Model/Entity**: データ構造、データベースモデル、DTO、スキーマ
- **Controller/Handler**: リクエストのルーティング、入力パース、レスポンス整形
- **Service/UseCase**: ビジネスロジック、オーケストレーション、ドメイン操作
- **Repository/DAO**: データアクセス、クエリ、永続化の抽象化
- **Utility/Helper**: 横断的な関数、フォーマッタ、バリデータ
- **Configuration**: アプリ設定、環境セットアップ、依存性注入
- **Middleware**: リクエスト/レスポンスのパイプライン（認証、ロギング、エラー処理）
- **Test**: 単体テスト、統合テスト、フィクスチャ、ファクトリ
- **Migration**: データベーススキーマ変更、データマイグレーション
- **Static/Asset**: テンプレート、スタイルシート、画像、静的コンテンツ

## 依存グラフの抽出

各ソースファイルについて、以下を抽出する:
1. **直接インポート** -- このファイルが依存するモジュール/パッケージ
2. **エクスポートされたシンボル** -- このファイルが提供する関数/クラス/定数
3. **外部依存** -- 使用しているサードパーティパッケージ
4. **循環参照** -- 互いにインポートし合うファイル（これらにフラグを立てる）

依存の隣接リストを構築する: `file -> [dependency1, dependency2, ...]`

## コード品質の簡易評価

以下の各項目を 3 段階（良い/普通/悪い）で評価する:
- **命名の明確さ**: 変数・関数・ファイルは自己説明的か?
- **関数のサイズ**: 関数は単一責務で 30 行未満か?
- **エラー処理**: エラーは適切に捕捉・記録・伝播されているか?
- **テストの有無**: 重要な経路に対応するテストファイルがあるか?
- **重複**: 抽象化すべきコピペのパターンはないか?
- **デッドコード**: 未使用のインポート、到達不能な分岐、コメントアウトされたブロックはないか?

## API エンドポイントの棚卸し

発見した各エンドポイントについて、以下を記録する:
- HTTP メソッドとパス（または GraphQL の操作名）
- リクエストパラメータ（path, query, body, headers）
- レスポンスの形状とステータスコード
- 認証/認可の要件
- レート制限やスロットリングの設定
- 関連するミドルウェアチェーン

## 技術的負債の指標

コードスキャン中に以下のパターンにフラグを立てる:
- TODO/FIXME/HACK コメント（件数を数え、分類する）
- 抑制されたリンター警告（`// eslint-disable`, `# noqa`, `@SuppressWarnings`）
- ハードコードされた資格情報、URL、マジックナンバー
- 深くネストした条件分岐（3 階層超）
- 神クラス/神ファイル（複数の責務を持つ 500 行超）
- I/O 操作でのエラー処理の欠落
- 古くなった依存（メジャーバージョン遅れ）
