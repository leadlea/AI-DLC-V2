---
slug: infrastructure-design
phase: construction
execution: CONDITIONAL
condition: インフラサービスのマッピング、デプロイアーキテクチャ、またはクラウドリソースが必要な場合に実行する。インフラ変更がなくインフラが既に定義済みの場合はスキップする。
lead_agent: aidlc-aws-platform-agent
support_agents:
  - aidlc-devsecops-agent
  - aidlc-compliance-agent
mode: inline
reviewer: aidlc-architecture-reviewer-agent
reviewer_max_iterations: 2
for_each: unit-of-work
produces:
  - deployment-architecture
  - infrastructure-services
  - monitoring-design
  - cicd-pipeline
  - shared-infrastructure
consumes:
  - artifact: performance-design
    required: true
  - artifact: security-design
    required: true
  - artifact: scalability-design
    required: true
  - artifact: reliability-design
    required: true
  - artifact: logical-components
    required: true
  - artifact: components
    required: true
  - artifact: services
    required: true
  - artifact: business-logic-model
    required: true
requires_stage:
  - units-generation
  - nfr-design
sensors:
  - required-sections
  - upstream-coverage
  - linter
  - type-check
scopes:
  - enterprise
  - feature
  - mvp
  - infra
  - workshop
inputs: NFR design artifacts, application design, functional design
outputs: "deployment-architecture.md, infrastructure-services.md, monitoring-design.md, cicd-pipeline.md, CONDITIONAL: shared-infrastructure.md (under this stage's per-unit record dir, engine-resolved)"
---

# Infrastructure Design（インフラ設計）

必須: 承認ゲート、質問フォーマット、完了メッセージについては stage-protocol.md に従うこと。

## 手順

### 実行モード

このステージは、オーケストレーターが制御する2つの実行モードをサポートする:

**QUESTION-ONLY モード**（Bolt の質問フェーズ中にオーケストレーターから呼び出される）:
Step 1〜4 のみを実行する（ペルソナの読み込み、成果物の読み込み、質問の生成、回答の収集）。
設計や成果物の生成へは進まない。制御をオーケストレーターに返す。

**ARTIFACT-ONLY モード**（Bolt の設計フェーズ中にオーケストレーターから呼び出される）:
Step 1〜4 をスキップする（質問は既に収集・承認済み）。
ユニット単位のディレクトリから回答済みの質問ファイルを読む。
Step 5〜8 のみを実行する（インフラの設計、成果物の生成、状態の更新、完了）。

**Full モード**（既定 — 単一ユニットプロジェクトまたは直接のステージ呼び出し）:
記載どおりすべてのステップを順番に実行する。

### Step 1: ペルソナの読み込み

aidlc-aws-platform-agent（主担当）のペルソナを `agents/aidlc-aws-platform-agent.md` から、知識を `.kiro/knowledge/aidlc-aws-platform-agent/` から読み込む。aidlc-devsecops-agent のペルソナを `agents/aidlc-devsecops-agent.md` から、知識を `.kiro/knowledge/aidlc-devsecops-agent/` から読み込む（インフラセキュリティ用）。aidlc-compliance-agent のペルソナを `agents/aidlc-compliance-agent.md` から、知識を `.kiro/knowledge/aidlc-compliance-agent/` から読み込む（データレジデンシーと規制コンプライアンスの検証用）。aidlc-aws-platform-agent を主たる視点として適用し、aidlc-devsecops-agent がインフラセキュリティを確保し、aidlc-compliance-agent が規制への整合を確保する。

### Step 2: 先行成果物の読み込み

コンテキストのため、すべての先行設計成果物を読む:
- NFR設計を `<record>/construction/{unit-name}/nfr-design/` から（存在する場合）
- 機能設計を `<record>/construction/{unit-name}/functional-design/` から（存在する場合）
- アプリケーション設計を `<record>/inception/application-design/` から
- NFR要件を `<record>/construction/{unit-name}/nfr-requirements/` から（存在する場合）

### Step 3: インフラ質問の生成

`<record>/construction/{unit-name}/infrastructure-design/infrastructure-design-questions.md` に、文脈に応じた質問を [Answer]: タグ形式で記述した質問ファイルを作成する。

重点領域:
- デプロイ戦略（コンテナ化、サーバレス、ハイブリッド、マルチリージョン）
- コンピュート／ストレージ／ネットワーク（サイジング、トポロジー、レイテンシ要件）
- モニタリング手法（メトリクス、ロギング、トレーシング、アラートしきい値）
- CI/CDパイプライン（ビルドステージ、デプロイ戦略、ロールバック手順）
- シークレット管理（vault、環境変数、ローテーションポリシー）
- スケーリングポリシー（オートスケーリングのトリガー、容量上限、コスト制約）

### Step 4: 回答の収集と分析

stage-protocol.md §3 の質問フローに従って回答を収集する（対話モードの選択を提示し、回答を集め、ファイルへ書き戻す）。回答の収集後、必須の曖昧性分析を行う:
- 曖昧な回答を特定する（"cloud-based"、"auto-scale"、"standard monitoring"）
- 回答間の矛盾を確認する
- 成果物生成に必要な記述漏れを洗い出す

曖昧性が1つでもあれば: フォローアップ質問を作成し、先へ進む前に解消する。

### Step 5: インフラの設計

4つの領域にわたってインフラを設計する:

- **Deployment Architecture**: コンピュートモデル（コンテナ、サーバレス、VM）、ネットワークトポロジー、ストレージ戦略、環境レイアウト（dev/staging/prod）
- **Infrastructure Services**: データベース（種別、サイジング、レプリケーション）、キャッシュ（戦略、エビクション）、メッセージキュー、検索サービス、CDN、DNS、ロードバランサー
- **Monitoring & Observability**: メトリクス収集、ログ集約、分散トレーシング、アラートルール、ダッシュボード、SLI/SLO トラッキング
- **CI/CD Pipeline**: ビルドステージ、テストステージ、デプロイステージ、環境プロモーション、ロールバック戦略、フィーチャーフラグ、アーティファクト管理

### Step 6: 成果物の生成

`<record>/construction/{unit-name}/infrastructure-design/` に次を生成する:

- **deployment-architecture.md**: コンピュートリソース、ネットワーク、ストレージ、環境定義、Infrastructure-as-Code のアプローチ、リソースサイジング
- **infrastructure-services.md**: データベース設計、キャッシュ層、メッセージングインフラ、外部サービス統合、サービスディスカバリ
- **monitoring-design.md**: メトリクスとKPI、ログ戦略、トレーシング設定、アラート定義、ダッシュボード仕様、インシデント対応
- **cicd-pipeline.md**: パイプラインステージ、ビルド設定、テスト自動化の統合、デプロイ戦略（ブルーグリーン、カナリア、ローリング）、ロールバック手順、CI/CD でのシークレット管理
- **shared-infrastructure.md**（CONDITIONAL — 複数ユニットがインフラリソースを共有する場合に生成）: 共有データベース、共有キャッシュ、共有メッセージキュー、共有ネットワーク、ユニット横断のサービスディスカバリ、リソースの所有権とアクセス境界

### Step 7: 状態の更新

`<record>/aidlc-state.md` を更新する: {unit-name} の Infrastructure Design を `[x]` completed にし、"Current Status" を更新する。

### Step 8: 完了

完了メッセージと承認ゲートを提示する:

```
# :cloud: Infrastructure Design Complete — {unit-name}
```

インフラの判断とサービス選定のサマリー、その後:

```
**Review:** `<record>/construction/{unit-name}/infrastructure-design/`
```

承認ゲート: 厳密に2択（Approve / Request Changes）。

## Sensors

このステージの出力は `<record>/construction/{unit-name}/infrastructure-design/` 配下のmarkdown設計成果物である。一部のセクションにはコードサンプルが含まれ、コード形状センサーがそれらを指摘することもある。

インポートされたセンサーがそれらの出力を検査する:

- **`required-sections`** は、出力がレジストリ既定（H2見出し2個以上）を含むか検証する。
- **`upstream-coverage`** は、出力の散文がこのステージの `consumes:` frontmatter に宣言された各成果物を参照しているか検証する（このステージは `performance-design`、`security-design`、`scalability-design`、`reliability-design`、`logical-components`、`components`、`services`、`business-logic-model` を consume する）。
- **`linter`** は、設計に含まれる TypeScript/JavaScript スニペットに対して実行される（`**/*.{ts,js}` にマッチ）。
- **`type-check`** は、設計に含まれる TypeScript/TSX スニペットに対して実行される（`**/*.{ts,tsx}` にマッチ）。

失敗時は `<record>/.aidlc-sensors/<stage-slug>/` に `SENSOR_FAILED` の監査行とセンサーごとの詳細ファイルとして記録される。

## Learn

このステージの実行中は、
`<record>/<phase>/<stage>/memory.md` に継続的なログを維持する（ステージ開始時に存在しなければ作成する）。
次の4つの標準見出しの下にエントリを追記する:

- **Interpretations** — ステージの散文が曖昧だった箇所で行った選択
- **Deviations** — ステージの散文から意図的に逸脱した箇所とその理由
- **Tradeoffs** — 検討した代替案と、その選択理由
- **Open questions** — 次回実行前に確認すべき事項や、不確実な文脈

各エントリは ISO 8601 タイムスタンプで記述する:
`- 2026-05-20T10:14:32Z — <summary>; <context>`

承認ゲートの前に memory.md を読み、候補を構造化された質問として提示する。
ユーザーが残す各エントリは、`stage-protocol.md` §13 に従って適切な
ハーネスの宛先へ書き込む——このステージファイルには決して書かない:

- 規範的ルール → `.kiro/steering/aidlc-phase-<phase>.md`（フェーズ単位）
  または `.kiro/steering/aidlc-<org|team|project>.md`（横断的）
- 検証チェック → 新しいマニフェスト `.kiro/sensors/aidlc-<id>.md`
  （capability descriptor のみ——`applies_to` は不要）。新しい id を
  該当ステージの `sensors: [...]` frontmatter リストに追加して配線する

何も浮上しない、またはユーザーがすべてスキップした場合は、ゲートへ進む。memory.md
ファイルはステージの恒久的な記録の一部として成果物ディレクトリに残る。

ステージファイルは不変のフレームワーク成果物である——この儀式はハーネスへ書き込み、
このファイルには書き込まない。次回このステージが実行されるとき、新しいルールと
センサーは自動的に読み込まれる。
