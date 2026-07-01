---
slug: refined-mockups
phase: inception
execution: CONDITIONAL
condition: ユーザー向けUIが存在し、Ideation で rough mockups が生成された場合に実行する。API の場合はインタラクション図を精緻化する
lead_agent: aidlc-design-agent
support_agents:
  - aidlc-product-agent
mode: inline
reviewer: aidlc-product-lead-agent
reviewer_max_iterations: 2
produces:
  - mockups
  - interaction-spec
  - design-system-mapping
  - accessibility-checklist
  - refined-mockups-questions
consumes:
  - artifact: wireframes
    required: true
  - artifact: user-flow
    required: true
  - artifact: stories
    required: false
  - artifact: requirements
    required: true
  - artifact: team-practices
    required: false
requires_stage:
  - user-stories
sensors:
  - required-sections
  - upstream-coverage
scopes:
  - enterprise
  - feature
  - mvp
  - workshop
inputs: Rough mockups from rough-mockups stage, user stories from user-stories stage, requirements from requirements-analysis stage
outputs: mockups.md, interaction-spec.md, design-system-mapping.md, accessibility-checklist.md, refined-mockups-questions.md (under this stage's record dir, engine-resolved)
---

# Refined Mockups & UX Design（精緻化モックアップとUXデザイン）

必須: 承認ゲート、質問フォーマット、完了メッセージについては stage-protocol.md に従うこと。

## 手順

### Step 1: エージェントペルソナの読み込み

aidlc-design-agent のペルソナを `agents/aidlc-design-agent.md` から、知識を `.kiro/knowledge/aidlc-design-agent/` から読み込む。

### Step 2: 先行コンテキストの読み込み

- rough mockups を `<record>/ideation/rough-mockups/` から読む（存在する場合）
- user stories を `<record>/inception/user-stories/` から読む
- requirements を `<record>/inception/requirements-analysis/` から読む

### Step 3: 明確化のための質問の生成

`<record>/inception/refined-mockups/refined-mockups-questions.md` を質問とともに作成する:
- 各 user story を UI でどう表現すべきか。
- どのインタラクションパターンが必要か（モーダル、インライン編集、ウィザード、漸進的開示）。
- 各画面が扱うべき状態は何か（ローディング、空、エラー、成功、部分的）。
- デザインは既存のデザインシステム／コンポーネントライブラリと整合しているか。
- どのアクセシビリティ要件が適用されるか（WCAG レベル）。
- どのレスポンシブブレークポイントが必要か。
- API の場合: 開発者体験はどのようなものか。

stage-protocol.md の質問フローに従う。

### Step 4: 回答の収集と分析

デザイン判断を user stories と requirements に照らして一貫性を検証する。

### Step 5: 成果物の生成

中〜高忠実度のモックアップ（user story／画面ごと）、インタラクション仕様書（コンポーネントレベルの仕様には `.kiro/knowledge/aidlc-design-agent/component-spec-template.md` をフォーマットとして用いる）、デザインシステムマッピング、レスポンシブ挙動仕様、アクセシビリティ準拠チェックリストを作成する。

非UIの場合: API 開発者体験仕様を作成する。

### Step 6: 状態の更新

`<record>/aidlc-state.md` で refined-mockups を `[x]` completed にする。

### Step 7: 完了の提示と承認の要求

完了絵文字: :art:
レビュー経路: `<record>/inception/refined-mockups/`
標準の承認ゲート（Approve ／ Request Changes）。

## Sensors

このステージの出力は `<record>/inception/refined-mockups/` 配下のmarkdown成果物である。

インポートされたセンサーがそれらの出力を検査する:

- **`required-sections`** は、出力がレジストリ既定（H2見出し2個以上）を含むか検証する。失敗時: 見出し不足で `SENSOR_FAILED` が発火し、詳細が `<record>/.aidlc-sensors/<stage-slug>/required-sections-<iso>.md` に書き出される。
- **`upstream-coverage`** は、出力の散文がこのステージの `consumes:` frontmatter に宣言された各成果物を参照しているか検証する。失敗時: 上流参照の不足で `SENSOR_FAILED` が発火し、参照されていない各成果物を列挙する（このステージは `wireframes`、`user-flow`、`stories`、`requirements`、`team-practices` を consume する）。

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
