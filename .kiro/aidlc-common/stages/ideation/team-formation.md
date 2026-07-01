---
slug: team-formation
phase: ideation
execution: CONDITIONAL
condition: チーム編成、キャパシティ、またはモブ計画が関連する場合に実行する。単独開発者または小規模チームのプロジェクトの場合はスキップする。
lead_agent: aidlc-delivery-agent
support_agents: []
mode: inline
produces:
  - team-assessment
  - skill-matrix
  - mob-composition
  - team-formation-questions
consumes:
  - artifact: scope-document
    required: true
  - artifact: intent-backlog
    required: true
  - artifact: feasibility-assessment
    required: false
requires_stage:
  - scope-definition
sensors:
  - required-sections
  - upstream-coverage
scopes:
  - enterprise
  - feature
inputs: Scope definition, intent backlog, feasibility assessment
outputs: team-assessment.md, skill-matrix.md, mob-composition.md, team-formation-questions.md (under this stage's record dir, engine-resolved)
---

# Team Formation & Mob Planning（チーム編成とモブ計画）

必須: 承認ゲート、質問フォーマット、完了メッセージについては stage-protocol.md に従うこと。

## 手順

### Step 1: エージェントペルソナの読み込み

aidlc-delivery-agent のペルソナを `agents/aidlc-delivery-agent.md` から、知識を `.kiro/knowledge/aidlc-delivery-agent/` から読み込む。

### Step 2: 先行コンテキストの読み込み

- scope definition を `<record>/ideation/scope-definition/` から読む
- feasibility assessment と制約レジスタを読む（存在する場合）
- 作業量の見積もりのために intent backlog を読む

### Step 3: 明確化のための質問の生成

`<record>/ideation/team-formation/team-formation-questions.md` を作成し、次の質問を記述する:
- どのチームと個人が利用可能か？
- 現在のキャパシティと稼働率はどうか？
- 必要なスキルと利用可能なスキルは何か？
- 同じ人材プールから引き当てる競合イニシアチブはあるか？
- 望ましいチームトポロジーは何か？
- チームメンバーはどのタイムゾーンと拠点にいるか？
- 外部パートナー、コントラクター、または AWS Professional Services が必要か？
- 各フェーズの意思決定者は誰か？

stage-protocol.md の質問フローに従う。

### Step 4: 回答の収集と分析

必要スキルと利用可能スキルの間でギャップ分析を実行する。

### Step 5: 成果物の生成

チーム稼働可能性評価、スキルマトリクス（ギャップ分析付き）、モブ編成計画、RACI マトリクス、キャパシティ配分合意、スキルギャップ是正計画、オンボーディングチェックリストを作成する。

### Step 6: 状態の更新

`<record>/aidlc-state.md` で team-formation を `[x]` completed にする。

### Step 7: 完了の提示と承認の要求

完了絵文字: :people_holding_hands:
レビュー経路: `<record>/ideation/team-formation/`
標準の承認ゲート（Approve / Request Changes）。

## Sensors

このステージの出力は `<record>/ideation/team-formation/` 配下のmarkdown成果物である。

インポートされたセンサーがそれらの出力を検査する:

- **`required-sections`** は、出力がレジストリ既定（H2見出し2個以上）を含むか検証する。失敗時: 見出し不足で `SENSOR_FAILED` が発火し、詳細が `<record>/.aidlc-sensors/<stage-slug>/required-sections-<iso>.md` に書き出される。
- **`upstream-coverage`** は、出力の散文がこのステージの `consumes:` frontmatter に宣言された各成果物を参照しているか検証する。失敗時: 上流参照の不足で `SENSOR_FAILED` が発火し、参照されていない各成果物を列挙する（このステージは `scope-document`、`intent-backlog`、`feasibility-assessment` を consume する）。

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
