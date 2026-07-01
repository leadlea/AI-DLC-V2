---
slug: performance-validation
phase: operation
execution: CONDITIONAL
condition: NFRの性能目標を負荷下で検証する必要がある場合に実行する。
lead_agent: aidlc-quality-agent
support_agents: []
mode: inline
produces:
  - load-test-plan
  - load-test-results
  - nfr-validation-matrix
  - performance-validation-questions
consumes:
  - artifact: performance-requirements
    required: true
  - artifact: scalability-requirements
    required: true
  - artifact: performance-design
    required: true
  - artifact: scalability-design
    required: true
  - artifact: dashboards
    required: true
requires_stage:
  - nfr-requirements
  - nfr-design
  - observability-setup
sensors:
  - required-sections
  - upstream-coverage
scopes:
  - enterprise
  - feature
  - workshop
inputs: NFR requirements from nfr-requirements stage, NFR design from nfr-design stage, deployed application, observability data from observability-setup stage
outputs: load-test-plan.md, test-results.md, nfr-validation-matrix.md, performance-validation-questions.md (under this stage's record dir, engine-resolved)
---

# Performance Validation & Load Testing（性能検証と負荷テスト）

必須: 承認ゲート、質問フォーマット、完了メッセージについては stage-protocol.md に従うこと。

## 手順

### Step 1: エージェントペルソナの読み込み

aidlc-quality-agent のペルソナを `agents/aidlc-quality-agent.md` から、知識を `.kiro/knowledge/aidlc-quality-agent/` から読み込む。

### Step 2: 先行コンテキストの読み込み

- NFR要件を `<record>/construction/nfr-requirements/` から読む
- NFR設計を `<record>/construction/nfr-design/` から読む
- 可観測性設定を `<record>/operation/observability-setup/` から読む

### Step 3: 明確化のための質問の生成

次を扱う質問ファイルを作成する:
- 想定されるトラフィックパターンは何か（定常状態、ピーク、バースト）?
- 目標とするレイテンシのパーセンタイルは何か（p50、p95、p99）?
- システムが維持すべきスループットは何か?
- ボトルネックになりそうな箇所はどこか?

stage-protocol.md の質問フローに従う。

### Step 4: テストの設計と実行

負荷テスト計画を設計し、本番相当環境に対して性能テストを実行し、CloudWatch/X-Ray のエビデンスを用いて結果を分析する。

### Step 5: 成果物の生成

負荷テスト計画、性能テスト結果（レイテンシ、スループット、エラー率）、ボトルネック分析、オートスケーリング検証レポート、キャパシティプランニング提言、NFR検証マトリクス（目標値 vs 実測値）を作成する。

### Step 6: 状態の更新

`<record>/aidlc-state.md` で performance-validation を `[x]` completed にする。

### Step 7: 完了の提示と承認の要求

完了絵文字: :zap:
レビュー経路: `<record>/operation/performance-validation/`
標準の2択承認（Approve / Request Changes）。

## Sensors

このステージの出力は `<record>/operation/performance-validation/` 配下のmarkdown成果物である。

インポートされたセンサーがそれらの出力を検査する:

- **`required-sections`** は、出力がレジストリ既定（H2見出し2個以上）を含むか検証する。失敗時: 見出し不足で `SENSOR_FAILED` が発火し、詳細が `<record>/.aidlc-sensors/<stage-slug>/required-sections-<iso>.md` に書き出される。
- **`upstream-coverage`** は、出力の散文がこのステージの `consumes:` frontmatter に宣言された各成果物を参照しているか検証する。失敗時: 上流参照の不足で `SENSOR_FAILED` が発火し、参照されていない各成果物を列挙する（このステージは `performance-requirements`、`scalability-requirements`、`performance-design`、`scalability-design`、`dashboards` を consume する）。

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
