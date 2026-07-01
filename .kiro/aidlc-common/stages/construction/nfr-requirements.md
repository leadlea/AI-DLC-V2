---
slug: nfr-requirements
phase: construction
execution: CONDITIONAL
condition: パフォーマンス要件、セキュリティ上の考慮、スケーラビリティの懸念、または技術スタックの選定が必要な場合に実行する。NFR要件がなく技術スタックが既に決定済みの場合はスキップする。
lead_agent: aidlc-architect-agent
support_agents:
  - aidlc-devsecops-agent
  - aidlc-compliance-agent
  - aidlc-quality-agent
mode: inline
reviewer: aidlc-architecture-reviewer-agent
reviewer_max_iterations: 2
for_each: unit-of-work
produces:
  - performance-requirements
  - security-requirements
  - scalability-requirements
  - reliability-requirements
  - tech-stack-decisions
consumes:
  - artifact: business-logic-model
    required: true
  - artifact: business-rules
    required: true
  - artifact: requirements
    required: true
  - artifact: technology-stack
    required: false
    conditional_on: brownfield
requires_stage:
  - units-generation
  - functional-design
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
  - security-patch
  - workshop
inputs: functional design artifacts, requirements.md, RE artifacts
outputs: performance-requirements.md, security-requirements.md, scalability-requirements.md, reliability-requirements.md, tech-stack-decisions.md (under this stage's per-unit record dir, engine-resolved)
---

# NFR Requirements（NFR要件）

必須: 承認ゲート、質問フォーマット、完了メッセージについては stage-protocol.md に従うこと。

## 手順

### 実行モード

このステージは、オーケストレーターが制御する2つの実行モードをサポートする:

**QUESTION-ONLY モード**（Bolt の質問フェーズ中にオーケストレーターから呼び出される）:
Step 1〜5 のみを実行する（ペルソナの読み込み、成果物の読み込み、カテゴリの評価、質問の生成、回答の収集）。
成果物の生成へは進まない。制御をオーケストレーターに返す。

**ARTIFACT-ONLY モード**（Bolt の設計フェーズ中にオーケストレーターから呼び出される）:
Step 1〜5 をスキップする（質問は既に収集・承認済み）。
ユニット単位のディレクトリから回答済みの質問ファイルを読む。
Step 6〜8 のみを実行する（成果物の生成、状態の更新、完了）。

**Full モード**（既定 — 単一ユニットプロジェクトまたは直接のステージ呼び出し）:
記載どおりすべてのステップを順番に実行する。

### Step 1: ペルソナの読み込み

aidlc-architect-agent（主担当）のペルソナを `agents/aidlc-architect-agent.md` から、知識を `.kiro/knowledge/aidlc-architect-agent/` から読み込む。aidlc-devsecops-agent のペルソナを `agents/aidlc-devsecops-agent.md` から、知識を `.kiro/knowledge/aidlc-devsecops-agent/` から読み込む（セキュリティ要件の入力用）。aidlc-compliance-agent のペルソナを `agents/aidlc-compliance-agent.md` から、知識を `.kiro/knowledge/aidlc-compliance-agent/` から読み込む（規制上の制約のマッピング用）。aidlc-quality-agent のペルソナを `agents/aidlc-quality-agent.md` から、知識を `.kiro/knowledge/aidlc-quality-agent/` から読み込む（テスト可能な品質特性シナリオ用）。aidlc-architect-agent を主たる視点として適用し、aidlc-devsecops-agent、aidlc-compliance-agent、aidlc-quality-agent が専門的な入力を提供する。

### Step 2: 先行成果物の読み込み

機能設計成果物を `<record>/construction/{unit-name}/functional-design/` から読む（存在する場合）。`<record>/inception/requirements-analysis/requirements.md` と、リバースエンジニアリング成果物（`aidlc/spaces/<active-space>/codekb/<repo>/`。これは `codekb-path --repo <repo>` が出力するディレクトリ）があれば読む。

### Step 3: NFRカテゴリの評価

ユニットを各NFRカテゴリにわたって分析する:
- **Performance**: 応答時間、スループット、レイテンシ目標、リソース使用率
- **Security**: 認証、認可、データ保護、コンプライアンス要件
- **Scalability**: 負荷の処理、成長予測、スケーリング戦略
- **Reliability**: 可用性目標、フォールトトレランス、災害復旧、データ耐久性
- **Observability**: モニタリング、ロギング、アラート、トレーシングの要件

### Step 4: 質問の生成

不明確なNFR領域について、`<record>/construction/{unit-name}/nfr-requirements/nfr-requirements-questions.md` に [Answer]: タグ形式の質問ファイルを作成する。定量化可能な目標と具体的な制約に焦点を当てる。

### Step 5: 回答の収集と分析

stage-protocol.md §3 の質問フローに従って回答を収集する（対話モードの選択を提示し、回答を集め、ファイルへ書き戻す）。必須の曖昧性分析を行う:
- 曖昧な回答を特定する（"fast enough"、"highly available"、"secure"）
- NFR目標間の矛盾を確認する
- 定量的な目標の欠落を洗い出す

曖昧性が1つでもあれば: フォローアップ質問を作成し、先へ進む前に解消する。

### Step 6: 成果物の生成

`<record>/construction/{unit-name}/nfr-requirements/` に次を生成する:

- **performance-requirements.md**: 応答時間目標、スループット要件、レイテンシ予算、リソース制約、ベンチマーク
- **security-requirements.md**: 認証要件、認可モデル、データ保護、コンプライアンス、脅威に関する考慮
- **scalability-requirements.md**: 負荷予測、スケーリングのトリガー、容量計画、データ成長、並行数の目標
- **reliability-requirements.md**: 可用性目標（SLA/SLO）、フォールトトレランス要件、バックアップ／リカバリ、グレースフルデグラデーション
- **tech-stack-decisions.md**: 技術選定とその根拠 — 言語、フレームワーク、データベース、インフラツール、および各選択の正当化

### Step 7: 状態の更新

`<record>/aidlc-state.md` を更新する: {unit-name} の NFR Requirements を `[x]` completed にし、"Current Status" を更新する。

### Step 8: 完了

完了メッセージと承認ゲートを提示する:

```
# :bar_chart: NFR Requirements Complete — {unit-name}
```

対応したNFRカテゴリと主要な目標のサマリー、その後:

```
**Review:** `<record>/construction/{unit-name}/nfr-requirements/`
```

承認ゲート: 厳密に2択（Approve / Request Changes）。

## Sensors

このステージの出力は `<record>/construction/{unit-name}/nfr-requirements/` 配下のmarkdown設計成果物である。一部のセクションにはコードサンプルが含まれ、コード形状センサーがそれらを指摘することもある。

インポートされたセンサーがそれらの出力を検査する:

- **`required-sections`** は、出力がレジストリ既定（H2見出し2個以上）を含むか検証する。
- **`upstream-coverage`** は、出力の散文がこのステージの `consumes:` frontmatter に宣言された各成果物を参照しているか検証する（このステージは `business-logic-model`、`business-rules`、`requirements` を consume する）。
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
