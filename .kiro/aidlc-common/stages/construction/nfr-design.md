---
slug: nfr-design
phase: construction
execution: CONDITIONAL
condition: NFR Requirements が実行され、NFRパターンの設計が必要な場合に実行する。NFR Requirements がスキップされた場合はスキップする。
lead_agent: aidlc-architect-agent
support_agents:
  - aidlc-aws-platform-agent
mode: inline
reviewer: aidlc-architecture-reviewer-agent
reviewer_max_iterations: 2
for_each: unit-of-work
produces:
  - performance-design
  - security-design
  - scalability-design
  - reliability-design
  - logical-components
consumes:
  - artifact: performance-requirements
    required: true
  - artifact: security-requirements
    required: true
  - artifact: scalability-requirements
    required: true
  - artifact: reliability-requirements
    required: true
  - artifact: tech-stack-decisions
    required: true
  - artifact: business-logic-model
    required: true
requires_stage:
  - units-generation
  - nfr-requirements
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
inputs: NFR requirements artifacts, functional design artifacts
outputs: performance-design.md, security-design.md, scalability-design.md, reliability-design.md, logical-components.md (under this stage's per-unit record dir, engine-resolved)
---

# NFR Design（NFR設計）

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
Step 5〜8 のみを実行する（ソリューションの設計、成果物の生成、状態の更新、完了）。

**Full モード**（既定 — 単一ユニットプロジェクトまたは直接のステージ呼び出し）:
記載どおりすべてのステップを順番に実行する。

### Step 1: ペルソナの読み込み

aidlc-architect-agent（主担当）のペルソナを `agents/aidlc-architect-agent.md` から、知識を `.kiro/knowledge/aidlc-architect-agent/` から読み込む。aidlc-aws-platform-agent のペルソナを `agents/aidlc-aws-platform-agent.md` から、知識を `.kiro/knowledge/aidlc-aws-platform-agent/` から読み込む（インフラとプラットフォームの入力用）。aidlc-architect-agent を主たる視点として適用し、aidlc-aws-platform-agent がドメイン固有の入力を提供する。

### Step 2: 先行成果物の読み込み

NFR要件を `<record>/construction/{unit-name}/nfr-requirements/` から読む。機能設計成果物を `<record>/construction/{unit-name}/functional-design/` から読む（存在する場合）。アーキテクチャ上のコンテキストのため、アプリケーション設計を `<record>/inception/application-design/` から読む。

### Step 3: 設計質問の生成

`<record>/construction/{unit-name}/nfr-design/nfr-design-questions.md` に、文脈に応じた質問を [Answer]: タグ形式で記述した質問ファイルを作成する。

重点領域:
- レジリエンスパターン（サーキットブレーカー、バルクヘッド、フォールバック戦略）
- スケーラビリティパターン（水平 vs 垂直、データパーティショニング、キャッシュ階層）
- パフォーマンス最適化（レイテンシ予算、スループット目標、リソースプーリング）
- セキュリティ手法（多層防御、ゼロトラスト、暗号化標準）
- 論理コンポーネント境界（サービス分離、障害ドメイン、影響範囲）

### Step 4: 回答の収集と分析

stage-protocol.md §3 の質問フローに従って回答を収集する（対話モードの選択を提示し、回答を集め、ファイルへ書き戻す）。回答の収集後、必須の曖昧性分析を行う:
- 曖昧な回答を特定する（"mix of"、"not sure"、"depends"、"probably"）
- 回答間の矛盾を確認する
- 成果物生成に必要な記述漏れを洗い出す

曖昧性が1つでもあれば: フォローアップ質問を作成し、先へ進む前に解消する。

### Step 5: NFRソリューションの設計

各NFRカテゴリについて具体的なソリューションを設計する:

- **Performance**: キャッシュ戦略、クエリ最適化、コネクションプーリング、非同期処理、CDN利用、遅延ロード、ページネーション
- **Security**: 認証フロー、認可モデル、暗号化（保存時および転送時）、入力バリデーション、CSRF/XSS 保護、シークレット管理、監査ロギング
- **Scalability**: 水平／垂直スケーリングの手法、ロードバランシング、データパーティショニング／シャーディング、キューによる疎結合化、ステートレス設計
- **Reliability**: サーキットブレーカー、バックオフ付きリトライポリシー、ヘルスチェック、グレースフルデグラデーション、フェイルオーバー戦略、データレプリケーション

### Step 6: 成果物の生成

`<record>/construction/{unit-name}/nfr-design/` に次を生成する:

- **performance-design.md**: キャッシュアーキテクチャ、最適化戦略、リソースプーリング、非同期パターン、パフォーマンス予算
- **security-design.md**: 認証／認可アーキテクチャ、暗号化設計、入力バリデーション戦略、セキュリティヘッダー、コンプライアンス統制
- **scalability-design.md**: スケーリングアーキテクチャ、負荷分散、データパーティショニング戦略、容量しきい値、オートスケーリングルール
- **reliability-design.md**: レジリエンスパターン、サーキットブレーカー設定、リトライポリシー、ヘルスチェック設計、フェイルオーバー手順、バックアップ戦略
- **logical-components.md**: 論理インフラコンポーネントの一覧 — サービス境界、障害ドメイン、影響範囲のマッピング、コンポーネント分離戦略、共有リソースの特定。NFRパターンが適用される箇所をコンポーネントレベルで示し、NFR設計判断と Infrastructure Design を橋渡しする。

### Step 7: 状態の更新

`<record>/aidlc-state.md` を更新する: {unit-name} の NFR Design を `[x]` completed にし、"Current Status" を更新する。

### Step 8: 完了

完了メッセージと承認ゲートを提示する:

```
# :shield: NFR Design Complete — {unit-name}
```

NFRカテゴリごとの設計判断のサマリー、その後:

```
**Review:** `<record>/construction/{unit-name}/nfr-design/`
```

承認ゲート: 厳密に2択（Approve / Request Changes）。

## Sensors

このステージの出力は `<record>/construction/{unit-name}/nfr-design/` 配下のmarkdown設計成果物である。一部のセクションにはコードサンプルが含まれ、コード形状センサーがそれらを指摘することもある。

インポートされたセンサーがそれらの出力を検査する:

- **`required-sections`** は、出力がレジストリ既定（H2見出し2個以上）を含むか検証する。
- **`upstream-coverage`** は、出力の散文がこのステージの `consumes:` frontmatter に宣言された各成果物を参照しているか検証する（このステージは `performance-requirements`、`security-requirements`、`scalability-requirements`、`reliability-requirements`、`tech-stack-decisions`、`business-logic-model` を consume する）。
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
