---
slug: deployment-execution
phase: operation
execution: CONDITIONAL
condition: デプロイパイプラインと環境の準備が整った後に実行する。
lead_agent: aidlc-pipeline-deploy-agent
support_agents:
  - aidlc-developer-agent
mode: inline
produces:
  - deployment-log
  - smoke-test-results
  - health-check-report
  - deployment-execution-questions
consumes:
  - artifact: cd-config
    required: true
  - artifact: deployment-strategy
    required: true
  - artifact: environment-inventory
    required: true
  - artifact: build-test-results
    required: true
requires_stage:
  - deployment-pipeline
  - environment-provisioning
sensors:
  - required-sections
  - upstream-coverage
scopes:
  - enterprise
  - feature
  - infra
  - security-patch
  - workshop
inputs: CD pipeline config from deployment-pipeline stage, provisioned environments from environment-provisioning stage, built artifacts from Construction
outputs: deployment-log.md, smoke-test-results.md, health-check-report.md, deployment-execution-questions.md (under this stage's record dir, engine-resolved)
---

# Deployment Execution（デプロイ実行）

必須: 承認ゲート、質問フォーマット、完了メッセージについては stage-protocol.md に従うこと。

## 手順

### Step 1: エージェントペルソナの読み込み

aidlc-pipeline-deploy-agent のペルソナを `agents/aidlc-pipeline-deploy-agent.md` から、知識を `.kiro/knowledge/aidlc-pipeline-deploy-agent/` から読み込む。

### Step 2: 先行コンテキストの読み込み

- CDパイプライン設定を `<record>/operation/deployment-pipeline/` から読む
- 環境インベントリを `<record>/operation/environment-provisioning/` から読む
- ロールバックランブックを読む

### Step 3: デプロイ前チェック

次を扱う質問ファイルを作成する:
- デプロイ前チェックはすべてパスしているか?
- データベースマイグレーションは必要か、またテスト済みか?
- 依存サービスは利用可能かつ健全か?
- デプロイのウィンドウ（実施時間帯）はいつか?

stage-protocol.md の質問フローに従う。

### Step 4: デプロイの実行

成果物をパイプラインへ流す。スモークテストを実行する。ヘルスチェックを検証する。必要に応じてデータベースマイグレーションを実行する: マイグレーション実行は subagent_type="aidlc-developer-agent" で Task ツールへ委譲する。

### Step 5: 成果物の生成

デプロイ実行ログ、スモークテスト結果、ヘルスチェック検証レポート、（該当する場合）データベースマイグレーションログを作成する。

### Step 6: 状態の更新

`<record>/aidlc-state.md` で deployment-execution を `[x]` completed にする。

### Step 7: 完了の提示と承認の要求

完了絵文字: :package:
レビュー経路: `<record>/operation/deployment-execution/`
標準の2択承認（Approve / Request Changes）。

## Sensors

このステージの出力は `<record>/operation/deployment-execution/` 配下のmarkdown成果物である。

インポートされたセンサーがそれらの出力を検査する:

- **`required-sections`** は、出力がレジストリ既定（H2見出し2個以上）を含むか検証する。失敗時: 見出し不足で `SENSOR_FAILED` が発火し、詳細が `<record>/.aidlc-sensors/<stage-slug>/required-sections-<iso>.md` に書き出される。
- **`upstream-coverage`** は、出力の散文がこのステージの `consumes:` frontmatter に宣言された各成果物を参照しているか検証する。失敗時: 上流参照の不足で `SENSOR_FAILED` が発火し、参照されていない各成果物を列挙する（このステージは `cd-config`、`deployment-strategy`、`environment-inventory`、`build-test-results` を consume する）。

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
