---
slug: feasibility
phase: ideation
execution: CONDITIONAL
condition: 統合上の制約、規制要件、または重大な技術的不確実性がある場合に実行する。技術的リスクのない些末な変更の場合はスキップする。
lead_agent: aidlc-architect-agent
support_agents:
  - aidlc-aws-platform-agent
  - aidlc-compliance-agent
mode: inline
produces:
  - feasibility-assessment
  - constraint-register
  - raid-log
  - feasibility-questions
consumes:
  - artifact: intent-statement
    required: true
  - artifact: competitive-analysis
    required: false
  - artifact: market-trends
    required: false
  - artifact: build-vs-buy
    required: false
requires_stage:
  - intent-capture
  - market-research
sensors:
  - required-sections
  - upstream-coverage
scopes:
  - enterprise
  - feature
  - mvp
inputs: Intent statement from intent-capture stage, market research from market-research stage (if executed)
outputs: feasibility-assessment.md, constraint-register.md, raid-log.md, feasibility-questions.md (under this stage's record dir, engine-resolved)
---

# Feasibility & Constraint Analysis（実現可能性と制約の分析）

必須: 承認ゲート、質問フォーマット、完了メッセージについては stage-protocol.md に従うこと。

## 手順

### Step 1: エージェントペルソナの読み込み

aidlc-architect-agent のペルソナを `agents/aidlc-architect-agent.md` から、知識を `.kiro/knowledge/aidlc-architect-agent/` から読み込む。
オーケストレーターは aidlc-aws-platform-agent と aidlc-compliance-agent をそれぞれ別途呼び出し、各々の観点を得る。

### Step 2: 先行コンテキストの読み込み

- intent statement を `<record>/ideation/intent-capture/` から読む
- market research を `<record>/ideation/market-research/` から読む（存在する場合）
- ガードレールを `.kiro/steering/` から読み込む

### Step 3: 明確化のための質問の生成

`<record>/ideation/feasibility/feasibility-questions.md` を作成し、次の質問を記述する:
- これはどの既存システムと統合する必要があるか？
- 規制／コンプライアンス要件はあるか（PCI, HIPAA, SOC2, データレジデンシー）？
- チームの現在の技術スタックとスキルプロファイルはどうか？
- 予算とスケジュールの制約は何か？
- 組織的なブロッカーはあるか（変更凍結、優先度の競合）？
- 現在使用している AWS サービスとアカウントは何か？

stage-protocol.md の質問フローに従う。

### Step 4: 回答の収集と分析

曖昧性検出と矛盾分析を実行する。

### Step 5: 成果物の生成

実現可能性評価（技術的成立性、リスク分析）、制約レジスタ（技術的・組織的・規制的）、RAIDログ（Risks, Assumptions, Issues, Dependencies）を作成する。

オーケストレーターはこれらの成果物を aidlc-aws-platform-agent（AWS ランドスケープ評価用）と aidlc-compliance-agent（規制スキャン用）へ渡し、その後すべての入力を統合する。

### Step 6: 状態の更新

`<record>/aidlc-state.md` で feasibility を `[x]` completed にする。

### Step 7: 完了の提示と承認の要求

完了絵文字: :test_tube:
レビュー経路: `<record>/ideation/feasibility/`
標準の承認ゲート（Approve / Request Changes）。

## Sensors

このステージの出力は `<record>/ideation/feasibility/` 配下のmarkdown成果物である。

インポートされたセンサーがそれらの出力を検査する:

- **`required-sections`** は、出力がレジストリ既定（H2見出し2個以上）を含むか検証する。失敗時: 見出し不足で `SENSOR_FAILED` が発火し、詳細が `<record>/.aidlc-sensors/<stage-slug>/required-sections-<iso>.md` に書き出される。
- **`upstream-coverage`** は、出力の散文がこのステージの `consumes:` frontmatter に宣言された各成果物を参照しているか検証する。失敗時: 上流参照の不足で `SENSOR_FAILED` が発火し、参照されていない各成果物を列挙する（このステージは `intent-statement`、`competitive-analysis`、`market-trends`、`build-vs-buy` を consume する）。

## Learn

このステージの実行中は、
`<record>/<phase>/<stage>/memory.md` に継続的なログを維持する（ステージ開始時に存在しなければ作成する）。
次の4つの標準見出しの下にエントリを追記する:

- **Interpretations** — ステージの散文が曖昧だった箇所で行った選択
- **Deviations** — ステージの散文から意図的に逸脱した箇所とその理由
- **Tradeoffs** — 検討した代替案と、その選択理由
- **Open questions** — 次回実行前に確認すべき事項や、不確実な文脈

各エントリは ISO 8601 タイムスタンプで記述する:
`- 2026-05-20T10:14:32Z — <要約>; <文脈>`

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
