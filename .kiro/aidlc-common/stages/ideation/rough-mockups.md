---
slug: rough-mockups
phase: ideation
execution: CONDITIONAL
condition: ユーザー向けの UI がイニシアチブの一部である場合に実行する。API／バックエンドの場合はシステム相互作用図を作成する。非UI、APIのみ、またはインフラのみのイニシアチブの場合はスキップする。
lead_agent: aidlc-design-agent
support_agents:
  - aidlc-product-agent
mode: inline
reviewer: aidlc-product-lead-agent
reviewer_max_iterations: 2
produces:
  - wireframes
  - user-flow
  - rough-mockups-questions
consumes:
  - artifact: intent-statement
    required: true
  - artifact: scope-document
    required: true
  - artifact: intent-backlog
    required: true
requires_stage:
  - scope-definition
  - team-formation
sensors:
  - required-sections
  - upstream-coverage
scopes:
  - enterprise
  - feature
  - mvp
inputs: Intent statement, scope definition, intent backlog
outputs: wireframes.md, user-flow.md, rough-mockups-questions.md (under this stage's record dir, engine-resolved)
---

# Rough Mockups & Concept Visualization（ラフモックアップとコンセプト可視化）

必須: 承認ゲート、質問フォーマット、完了メッセージについては stage-protocol.md に従うこと。

## 手順

### Step 1: エージェントペルソナの読み込み

aidlc-design-agent のペルソナを `agents/aidlc-design-agent.md` から、知識を `.kiro/knowledge/aidlc-design-agent/` から読み込む。

### Step 2: 先行コンテキストの読み込み

- intent statement を `<record>/ideation/intent-capture/` から読む
- scope definition と intent backlog を `<record>/ideation/scope-definition/` から読む

### Step 3: 明確化のための質問の生成

`<record>/ideation/rough-mockups/rough-mockups-questions.md` を作成し、次の質問を記述する:
- 主要なユーザーのエントリポイントと、主要な画面／ビューは何か？
- 中核となるユーザーフロー（ハッピーパス）は何か？
- 情報の階層構造はどのようなものか？
- 従うべき既存のブランドガイドライン、デザインシステム、UIパターンはあるか？
- どのデバイス／フォームファクターをサポートする必要があるか？
- 既知のアクセシビリティ要件はあるか（WCAG レベル、スクリーンリーダー対応、キーボードのみのナビゲーション）？
- 非UIイニシアチブの場合: 主要なシステム相互作用とデータフローは何か？

stage-protocol.md の質問フローに従う。

### Step 4: 回答の収集と分析

UX上の期待とスコープ制約の間で矛盾分析を実行する。

### Step 5: 成果物の生成

UIイニシアチブの場合: 低忠実度のワイヤーフレーム（ASCIIアートまたは構造化された記述）、中核となるユーザーフロー図、情報アーキテクチャの概要を作成する。各画面につき1行のアクセシビリティ注記を含める: 見出しレベル（h1〜h3）、主要なランドマーク領域（header/main/nav/footer）、キーボードのエントリポイント。

非UIイニシアチブの場合: システムコンテキスト図、主要な相互作用フローのスケッチを作成する。

すべての図は stage-protocol.md の ASCII 図表標準に従う。

### Step 6: 状態の更新

`<record>/aidlc-state.md` で rough-mockups を `[x]` completed にする。

### Step 7: 完了の提示と承認の要求

完了絵文字: :pencil2:
レビュー経路: `<record>/ideation/rough-mockups/`
標準の承認ゲート（Approve / Request Changes）。

## Sensors

このステージの出力は `<record>/ideation/rough-mockups/` 配下のmarkdown成果物である。

インポートされたセンサーがそれらの出力を検査する:

- **`required-sections`** は、出力がレジストリ既定（H2見出し2個以上）を含むか検証する。失敗時: 見出し不足で `SENSOR_FAILED` が発火し、詳細が `<record>/.aidlc-sensors/<stage-slug>/required-sections-<iso>.md` に書き出される。
- **`upstream-coverage`** は、出力の散文がこのステージの `consumes:` frontmatter に宣言された各成果物を参照しているか検証する。失敗時: 上流参照の不足で `SENSOR_FAILED` が発火し、参照されていない各成果物を列挙する（このステージは `intent-statement`、`scope-document`、`intent-backlog` を consume する）。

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
