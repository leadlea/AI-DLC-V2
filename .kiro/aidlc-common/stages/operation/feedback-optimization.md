---
slug: feedback-optimization
phase: operation
execution: CONDITIONAL
condition: 継続的な運用モニタリングと最適化が必要な場合に実行する。
lead_agent: aidlc-operations-agent
support_agents:
  - aidlc-aws-platform-agent
mode: inline
produces:
  - slo-report
  - cost-analysis
  - drift-report
  - feedback-loop
  - feedback-optimization-questions
consumes:
  - artifact: dashboards
    required: true
  - artifact: alarms
    required: true
  - artifact: slo-config
    required: true
  - artifact: deployment-log
    required: true
  - artifact: load-test-results
    required: false
  - artifact: incident-plan
    required: false
requires_stage:
  - observability-setup
  - deployment-execution
  - incident-response
  - performance-validation
sensors:
  - required-sections
  - upstream-coverage
scopes:
  - enterprise
  - feature
  - workshop
inputs: All Operation phase artifacts, production monitoring data
outputs: slo-report.md, cost-analysis.md, drift-report.md, feedback-loop.md, feedback-optimization-questions.md (under this stage's record dir, engine-resolved)
---

# Continuous Feedback & Optimization（継続的フィードバックと最適化）

必須: 承認ゲート、質問フォーマット、完了メッセージについては stage-protocol.md に従うこと。

## 手順

### Step 1: エージェントペルソナの読み込み

aidlc-operations-agent のペルソナを `agents/aidlc-operations-agent.md` から、知識を `.kiro/knowledge/aidlc-operations-agent/` から読み込む。

### Step 2: 先行コンテキストの読み込み

- 可観測性セットアップを `<record>/operation/observability-setup/` から読む
- 性能検証結果を `<record>/operation/performance-validation/` から読む
- SLO/SLI 設定を読む
- ドリフト比較のためインフラ設計を読む

### Step 3: 質問の生成

次を扱う質問ファイルを作成する:
- SLO は達成されているか? エラーバジェットの消費率はどうか?
- コスト最適化の機会はあるか?
- 設定またはインフラのドリフトはあるか?
- ユーザー行動のどのパターンが新機能や課題を示唆しているか?
- 自動化できる運用上の手作業（toil）は何か?

stage-protocol.md の質問フローに従う。

### Step 4: 成果物の生成

SLO遵守レポート、AWS Cost Explorer 分析＆最適化提言、AWS Config ドリフト検知レポート、Trusted Advisor 提言レビュー、運用インサイト＆改善提案、フィードバックループ文書（次の Ideation サイクルへの入力）を作成する。

### Step 5: 状態の更新

`<record>/aidlc-state.md` で feedback-optimization を `[x]` completed にする。
OPERATION フェーズを完了としてマークする。

### Step 6: 完了の提示と承認の要求

完了絵文字: :recycle:
レビュー経路: `<record>/operation/feedback-optimization/`
承認ゲート: Approve（ワークフロー完了）/ Request Changes / Start New Ideation Cycle。

これは最終ステージである。承認をもって AI-DLC ワークフロー全体が完了する。ユーザーが反復継続を選んだ場合、フィードバックループ文書はインサイトを次の Ideation サイクルへ還元する。

## Sensors

このステージの出力は `<record>/operation/feedback-optimization/` 配下のmarkdown成果物である。

インポートされたセンサーがそれらの出力を検査する:

- **`required-sections`** は、出力がレジストリ既定（H2見出し2個以上）を含むか検証する。失敗時: 見出し不足で `SENSOR_FAILED` が発火し、詳細が `<record>/.aidlc-sensors/<stage-slug>/required-sections-<iso>.md` に書き出される。
- **`upstream-coverage`** は、出力の散文がこのステージの `consumes:` frontmatter に宣言された各成果物を参照しているか検証する。失敗時: 上流参照の不足で `SENSOR_FAILED` が発火し、参照されていない各成果物を列挙する（このステージは `dashboards`、`alarms`、`slo-config`、`deployment-log`、`load-test-results`、`incident-plan` を consume する）。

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
