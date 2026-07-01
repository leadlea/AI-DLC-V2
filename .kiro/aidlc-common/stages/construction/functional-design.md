---
slug: functional-design
phase: construction
execution: CONDITIONAL
condition: 新しいデータモデル、複雑なビジネスロジック、またはビジネスルールの設計が必要な場合に実行する。新しいビジネスロジックを伴わない単純なロジック変更のみの場合はスキップする。
lead_agent: aidlc-architect-agent
support_agents:
  - aidlc-developer-agent
mode: inline
reviewer: aidlc-architecture-reviewer-agent
reviewer_max_iterations: 2
for_each: unit-of-work
produces:
  - business-logic-model
  - business-rules
  - domain-entities
  - frontend-components
consumes:
  - artifact: unit-of-work
    required: true
  - artifact: unit-of-work-story-map
    required: false
  - artifact: requirements
    required: true
  - artifact: components
    required: true
  - artifact: component-methods
    required: true
  - artifact: services
    required: true
requires_stage:
  - units-generation
sensors:
  - required-sections
  - upstream-coverage
  - linter
  - type-check
scopes:
  - enterprise
  - feature
  - mvp
  - refactor
  - workshop
inputs: unit-of-work.md, unit-of-work-story-map.md, requirements.md, application design artifacts
outputs: "business-logic-model.md, business-rules.md, domain-entities.md, CONDITIONAL: frontend-components.md (under this stage's per-unit record dir, engine-resolved)"
---

# Functional Design（機能設計）

必須: 承認ゲート、質問フォーマット、完了メッセージについては stage-protocol.md に従うこと。

## 手順

### 実行モード

このステージは、オーケストレーターが制御する2つの実行モードをサポートする:

**QUESTION-ONLY モード**（Bolt の質問フェーズ中にオーケストレーターから呼び出される）:
Step 1〜4 のみを実行する（ペルソナの読み込み、コンテキストの読み込み、質問の生成、回答の収集）。
成果物の生成へは進まない。制御をオーケストレーターに返す。

**ARTIFACT-ONLY モード**（Bolt の設計フェーズ中にオーケストレーターから呼び出される）:
Step 1〜4 をスキップする（質問は既に収集・承認済み）。
ユニット単位のディレクトリから回答済みの質問ファイルを読む。
Step 5〜7 のみを実行する（成果物の生成、状態の更新、完了）。

**Full モード**（既定 — 単一ユニットプロジェクトまたは直接のステージ呼び出し）:
記載どおりすべてのステップを順番に実行する。

### Step 1: ペルソナの読み込み

aidlc-architect-agent（主担当）のペルソナを `agents/aidlc-architect-agent.md` から、知識を `.kiro/knowledge/aidlc-architect-agent/` から読み込む。aidlc-developer-agent のペルソナを `agents/aidlc-developer-agent.md` から、知識を `.kiro/knowledge/aidlc-developer-agent/` から読み込む（技術的な実装の入力用）。aidlc-architect-agent を主たる視点として適用し、aidlc-developer-agent が技術的な実現可能性の入力を提供する。

### Step 2: ユニットコンテキストの読み込み

ユニット定義を `<record>/inception/units-generation/unit-of-work.md` から、割り当てられたストーリーを `<record>/inception/units-generation/unit-of-work-story-map.md` から読む。`<record>/inception/requirements-analysis/requirements.md` と、アプリケーション設計成果物（`<record>/inception/application-design/`）があれば読む。

### Step 3: 機能設計プランの作成

ユニットのスコープを分析し、`<record>/construction/{unit-name}/functional-design/functional-design-questions.md` に、文脈に応じた質問を [Answer]: タグ形式で記述した質問ファイルを作成する。

重点領域:
- ビジネスロジックのワークフローとアルゴリズム
- ドメインモデルとエンティティの関係
- ビジネスルール、制約、バリデーションロジック
- データフローと変換
- 他ユニットや外部システムとの統合ポイント
- エラーハンドリングとエッジケース
- フロントエンドコンポーネント（コンポーネント階層、props/state、インタラクションフロー、フォームバリデーション）
- ビジネスシナリオ（エンドツーエンドのユーザージャーニー、ハッピー／アンハッピーパス、並行処理のエッジケース）

### Step 4: 回答の収集と分析

stage-protocol.md §3 の質問フローに従って回答を収集する（対話モードの選択を提示し、回答を集め、ファイルへ書き戻す）。回答の収集後、必須の曖昧性分析を行う:
- 曖昧な回答を特定する（"mix of"、"not sure"、"depends"、"probably"）
- 回答間の矛盾を確認する
- 成果物生成に必要な記述漏れを洗い出す

曖昧性が1つでもあれば: フォローアップ質問を作成し、先へ進む前に解消する。

### Step 5: 成果物の生成

`<record>/construction/{unit-name}/functional-design/` に次を生成する:

- **business-logic-model.md**: ユニットのビジネスロジックの詳細なアルゴリズム、ワークフロー、データ変換、処理シーケンス、決定木
- **business-rules.md**: 判断ルール、バリデーションロジック、制約、ポリシー、条件付きの振る舞い、ビジネス不変条件
- **domain-entities.md**: エンティティ、関係、データ構造、属性、ライフサイクル状態、エンティティ間の相互作用パターン
- **frontend-components.md**（CONDITIONAL — ユニットがフロントエンド／UIを含む場合のみ）: コンポーネント階層、props/state 設計、インタラクションフロー、フォームバリデーションルール、API統合ポイント

### Step 6: 状態の更新

`<record>/aidlc-state.md` を更新する: {unit-name} の Functional Design を `[x]` completed にし、"Current Status" を更新する。

### Step 7: 完了

完了メッセージと承認ゲートを提示する:

```
# :clipboard: Functional Design Complete — {unit-name}
```

生成した成果物のサマリー、その後:

```
**Review:** `<record>/construction/{unit-name}/functional-design/`
```

承認ゲート: 厳密に2択（Approve / Request Changes）。

## Sensors

このステージの出力は `<record>/construction/{unit-name}/functional-design/` 配下のmarkdown設計成果物である。一部のセクションにはコードサンプルが含まれ、コード形状センサーがそれらを指摘することもある。

インポートされたセンサーがそれらの出力を検査する:

- **`required-sections`** は、出力がレジストリ既定（H2見出し2個以上）を含むか検証する。
- **`upstream-coverage`** は、出力の散文がこのステージの `consumes:` frontmatter に宣言された各成果物を参照しているか検証する（このステージは `unit-of-work`、`unit-of-work-story-map`、`requirements`、`components`、`component-methods`、`services` を consume する）。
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
