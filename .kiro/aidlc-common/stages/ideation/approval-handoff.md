---
slug: approval-handoff
phase: ideation
execution: ALWAYS
condition: 常に実行する——Ideation のすべての成果物を承認用の initiative brief（イニシアチブ概要）にまとめる
lead_agent: aidlc-delivery-agent
support_agents:
  - aidlc-product-agent
mode: inline
produces:
  - initiative-brief
  - decision-log
  - approval-handoff-questions
consumes:
  - artifact: intent-statement
    required: true
  - artifact: scope-document
    required: true
  - artifact: intent-backlog
    required: true
  - artifact: competitive-analysis
    required: false
  - artifact: feasibility-assessment
    required: false
  - artifact: constraint-register
    required: false
  - artifact: team-assessment
    required: false
  - artifact: wireframes
    required: false
requires_stage:
  - intent-capture
  - feasibility
  - scope-definition
  - team-formation
  - rough-mockups
sensors:
  - required-sections
  - upstream-coverage
scopes:
  - enterprise
  - feature
inputs: All Ideation phase artifacts (intent, market research, feasibility, scope, team, mockups)
outputs: initiative-brief.md, decision-log.md, approval-handoff-questions.md (under this stage's record dir, engine-resolved)
---

# Initiative Approval & Handoff（イニシアチブの承認と引き継ぎ）

必須: 承認ゲート、質問フォーマット、完了メッセージについては stage-protocol.md に従うこと。

## 手順

### Step 1: エージェントペルソナの読み込み

aidlc-delivery-agent のペルソナを `agents/aidlc-delivery-agent.md` から、知識を `.kiro/knowledge/aidlc-delivery-agent/` から読み込む。

### Step 2: 先行コンテキストの読み込み

Ideation フェーズのすべての成果物を読む:
- intent statement と stakeholder map を `<record>/ideation/intent-capture/` から
- market research を `<record>/ideation/market-research/` から（存在する場合）
- feasibility assessment、制約レジスタ、RAIDログを `<record>/ideation/feasibility/` から（存在する場合）
- scope definition と intent backlog を `<record>/ideation/scope-definition/` から
- チーム編成成果物を `<record>/ideation/team-formation/` から（存在する場合）
- モックアップ／ワイヤーフレームを `<record>/ideation/rough-mockups/` から（存在する場合）

### Step 3: 承認用質問の生成

`<record>/ideation/approval-handoff/approval-handoff-questions.md` を作成し、次の質問を記述する:
- すべてのステークホルダーがインテントとスコープに合意しているか？
- すべての重大なリスクが緩和策とともに認識されているか？
- 予算／リソースのコミットメントはあるか？
- ラフモックアップは共有されたビジョンを反映しているか？
- 市場調査は投資を裏付けているか？
- モブは人員配置とスケジュールが整っているか？

stage-protocol.md の質問フローに従う。

### Step 4: イニシアチブ概要のまとめ

`<record>/ideation/approval-handoff/initiative-brief.md` を作成する——次を統合した1ページ概要:
- インテントと課題提起
- 市場検証のサマリー
- 実現可能性とリスクのハイライト
- スコープ境界
- コンセプトビジュアル
- チーム計画
- Go/no-go 推奨

`<record>/ideation/approval-handoff/decision-log.md` を作成する——Ideation 中に下したすべての決定の記録。

### Step 5: フェーズ境界の検証

Ideation → Inception の検証チェックを実行する:
- Intent → Scope → Intent Backlog の整合性
- すべてのスコープ項目に実現可能性の裏付けがあること
- 結果を `<record>/verification/phase-check-ideation.md` に書き出す

### Step 6: 状態の更新

`<record>/aidlc-state.md` で approval-handoff を `[x]` completed にする。
Lifecycle Phase を INCEPTION に更新する。

### Step 7: 完了の提示と承認の要求

完了絵文字: :white_check_mark:
レビュー経路: `<record>/ideation/approval-handoff/`
承認ゲート: Approve（Inception へ進む）/ Request Changes / Reject Initiative（ワークフローを終了）。

## Sensors

このステージの出力は `<record>/ideation/approval-handoff/` 配下のmarkdown成果物である。

インポートされたセンサーがそれらの出力を検査する:

- **`required-sections`** は、出力がレジストリ既定（H2見出し2個以上）を含むか検証する。失敗時: 見出し不足で `SENSOR_FAILED` が発火し、詳細が `<record>/.aidlc-sensors/<stage-slug>/required-sections-<iso>.md` に書き出される。
- **`upstream-coverage`** は、出力の散文がこのステージの `consumes:` frontmatter に宣言された各成果物を参照しているか検証する。失敗時: 上流参照の不足で `SENSOR_FAILED` が発火し、参照されていない各成果物を列挙する（このステージは `intent-statement`、`scope-document`、`intent-backlog`、`competitive-analysis`、`feasibility-assessment`、`constraint-register`、`team-assessment`、`wireframes` を consume する）。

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
