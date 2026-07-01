---
slug: ci-pipeline
phase: construction
execution: CONDITIONAL
condition: CIパイプラインの新規作成または大幅な修正が必要な場合に実行する。CIが既に存在し十分であればスキップする。
lead_agent: aidlc-pipeline-deploy-agent
support_agents: []
mode: inline
produces:
  - ci-config
  - quality-gates
  - ci-pipeline-questions
consumes:
  - artifact: code-summary
    required: true
  - artifact: build-and-test-summary
    required: true
  - artifact: build-test-results
    required: true
requires_stage:
  - build-and-test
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
  - workshop
inputs: Code generation output from code-generation stage, build/test results from build-and-test stage
outputs: ci-config.md, quality-gates.md, ci-pipeline-questions.md (under this stage's record dir, engine-resolved)
---

# CI Pipeline（CIパイプライン）

必須: 承認ゲート、質問フォーマット、完了メッセージについては stage-protocol.md に従うこと。

## 手順

### Step 1: エージェントペルソナの読み込み

aidlc-pipeline-deploy-agent のペルソナを `agents/aidlc-pipeline-deploy-agent.md` から、知識を `.kiro/knowledge/aidlc-pipeline-deploy-agent/` から読み込む。

### Step 2: 先行コンテキストの読み込み

- ビルド／テスト結果を `<record>/construction/build-and-test/` から読む
- インフラ設計を `<record>/construction/infrastructure-design/` から読む（存在する場合）
- 既存のCI設定についてワークスペースプロファイルを読む

### Step 3: 明確化のための質問の生成

`<record>/construction/ci-pipeline/ci-pipeline-questions.md` を作成し、次の質問を記述する:
- どのCIツールを使用しているか（CodePipeline、CodeBuild、GitHub Actions、Jenkins）？
- ブランチ戦略は何か？
- マージ前に必要な品質ゲートは何か？
- どのアーティファクトリポジトリを使用しているか（ECR、CodeArtifact、S3）？

stage-protocol.md の質問フローに従う。

### Step 4: 回答の収集と分析

CIの選択を既存インフラとチームの能力に照らして検証する。

### Step 5: 成果物の生成

CIパイプライン設定（buildspec.yml、ワークフローYAML、または同等のもの）、品質ゲートの定義、アーティファクトリポジトリ設定を作成する。

### Step 6: フェーズ境界の検証

Construction → Operation の検証チェックを実行する:
- アーキテクチャ → コード → テストの整合
- すべてのコードが設計に遡れること
- 受け入れ基準に対するテストカバレッジ
- 結果を `<record>/verification/phase-check-construction.md` に書き出す

### Step 7: 状態の更新

`<record>/aidlc-state.md` で ci-pipeline を `[x]` completed にする。

### Step 8: 完了の提示と承認の要求

完了絵文字: :gear:
レビュー経路: `<record>/construction/ci-pipeline/`
標準の2択承認（Approve / Request Changes）。

## Sensors

このステージの出力は `<record>/construction/ci-pipeline/` 配下のmarkdown設計成果物である。一部のセクションにはコードサンプルが含まれ、コード形状センサーがそれらを指摘することもある。

インポートされたセンサーがそれらの出力を検査する:

- **`required-sections`** は、出力がレジストリ既定（H2見出し2個以上）を含むか検証する。
- **`upstream-coverage`** は、出力の散文がこのステージの `consumes:` frontmatter に宣言された各成果物を参照しているか検証する（このステージは `code-summary`、`build-and-test-summary`、`build-test-results` を consume する）。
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
