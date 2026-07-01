---
slug: scope-definition
phase: ideation
execution: ALWAYS
condition: 常に実行する——スコープ境界と優先順位付けされたバックログを定義する
lead_agent: aidlc-product-agent
support_agents:
  - aidlc-delivery-agent
mode: inline
produces:
  - scope-document
  - intent-backlog
  - scope-definition-questions
consumes:
  - artifact: intent-statement
    required: true
  - artifact: feasibility-assessment
    required: false
  - artifact: constraint-register
    required: false
requires_stage:
  - intent-capture
  - feasibility
sensors:
  - required-sections
  - upstream-coverage
scopes:
  - enterprise
  - feature
  - mvp
inputs: Intent statement, feasibility assessment, constraint register
outputs: scope-document.md, intent-backlog.md, scope-definition-questions.md (under this stage's record dir, engine-resolved)
---

# Scope Definition & Prioritization（スコープ定義と優先順位付け）

必須: 承認ゲート、質問フォーマット、完了メッセージについては stage-protocol.md に従うこと。

## 手順

### Step 1: エージェントペルソナの読み込み

aidlc-product-agent のペルソナを `agents/aidlc-product-agent.md` から、知識を `.kiro/knowledge/aidlc-product-agent/` から読み込む。

### Step 2: 先行コンテキストの読み込み

- intent statement を `<record>/ideation/intent-capture/` から読む
- feasibility assessment を `<record>/ideation/feasibility/` から読む（存在する場合）
- 制約レジスタと RAIDログを読む（存在する場合）

### Step 3: 明確化のための質問の生成

`<record>/ideation/scope-definition/scope-definition-questions.md` を作成し、次の質問を記述する:
- 価値を届ける最小限の実用スコープは何か？
- どの機能が必須（must-have）で、どれがあると望ましい（nice-to-have）か？
- 機能間の依存関係は何か？
- シーケンスの選好はどれか（リスク優先、価値優先、依存関係優先）？
- 特定の機能に紐づく厳格な期限はあるか？

stage-protocol.md の質問フローに従う。

### Step 4: 回答の収集と分析

曖昧性検出、矛盾分析、スコープとスケジュールの整合性検証を実行する。

### Step 5: 成果物の生成

スコープ定義文書（in/out 境界）、優先順位付けされた intent backlog（MoSCoW/WSJF/RICE を用いた proto-Units）、バリューストリームマップを作成する。

### Step 6: 状態の更新

`<record>/aidlc-state.md` で scope-definition を `[x]` completed にする。

### Step 7: 完了の提示と承認の要求

完了絵文字: :dart:
レビュー経路: `<record>/ideation/scope-definition/`
標準の承認ゲート（Approve / Request Changes）。

## Sensors

このステージの出力は `<record>/ideation/scope-definition/` 配下のmarkdown成果物である。

インポートされたセンサーがそれらの出力を検査する:

- **`required-sections`** は、出力がレジストリ既定（H2見出し2個以上）を含むか検証する。失敗時: 見出し不足で `SENSOR_FAILED` が発火し、詳細が `<record>/.aidlc-sensors/<stage-slug>/required-sections-<iso>.md` に書き出される。
- **`upstream-coverage`** は、出力の散文がこのステージの `consumes:` frontmatter に宣言された各成果物を参照しているか検証する。失敗時: 上流参照の不足で `SENSOR_FAILED` が発火し、参照されていない各成果物を列挙する（このステージは `intent-statement`、`feasibility-assessment`、`constraint-register` を consume する）。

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
