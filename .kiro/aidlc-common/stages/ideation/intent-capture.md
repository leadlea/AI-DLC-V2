---
slug: intent-capture
phase: ideation
execution: ALWAYS
condition: すべてのワークフローの最初のステージ——イニシアチブの土台を確立する
lead_agent: aidlc-product-agent
support_agents:
  - aidlc-architect-agent
mode: inline
produces:
  - intent-statement
  - stakeholder-map
  - intent-capture-questions
consumes: []
requires_stage: []
sensors:
  - required-sections
  - upstream-coverage
scopes:
  - enterprise
  - feature
  - mvp
  - poc
inputs: User's project description ($ARGUMENTS), scope selection
outputs: intent-statement.md, stakeholder-map.md, intent-capture-questions.md (under this stage's record dir, engine-resolved)
---

# Intent Capture & Framing（インテント把握とフレーミング）

必須: 承認ゲート、質問フォーマット、完了メッセージについては stage-protocol.md に従うこと。

## 手順

### Step 1: エージェントペルソナの読み込み

aidlc-product-agent のペルソナを `agents/aidlc-product-agent.md` から、知識を `.kiro/knowledge/aidlc-product-agent/` から読み込む。
aidlc-architect-agent のペルソナを `agents/aidlc-architect-agent.md` から読み込む（技術的文脈の観点用）。

### Step 2: 先行コンテキストの読み込み

- ユーザーのプロジェクト記述を $ARGUMENTS または `<record>/audit/<host>-<clone>.md` から読む
- 過去のセッションで生成された `<record>/` 成果物がないか確認する
- ガードレールを `.kiro/steering/` から読み込む

### Step 3: 明確化のための質問の生成

`<record>/ideation/intent-capture/intent-capture-questions.md` を作成し、次の質問を記述する:
- 解決しようとしているビジネス課題は何か？
- 顧客は誰か（社内／社外）？彼らはどのような痛みを抱えているか？
- 成功とはどのような状態か？どの指標が重要か？
- このイニシアチブのトリガーは何か（市場圧力、技術的負債、規制、機会）？

stage-protocol.md の [Answer]: タグ形式を使用する。A〜E の選択肢に加え、最終選択肢として X（その他）を含める。すべての [Answer]: タグは空欄のままにする。

その後、stage-protocol.md セクション3 の統一質問フローに従う: Guide Me / Edit File / Chat モードを提示する。

### Step 4: 回答の収集と分析

すべての回答を収集した後:
1. すべての [Answer]: タグが埋まっていることを確認する
2. 曖昧性検出と矛盾分析を実行する
3. 必要に応じてフォローアップ質問を作成する

### Step 5: 成果物の生成

`<record>/ideation/intent-capture/intent-statement.md` を作成し、次を含める:
- **Problem Statement** — 解決するビジネス課題
- **Target Customer** — 誰がどのように恩恵を受けるか
- **Success Metrics** — 測定可能な成果
- **Initiative Trigger** — なぜ今なのか
- **Initial Scope Signal** — スコープの早期の兆候（enterprise, feature, mvp, poc など）

`<record>/ideation/intent-capture/stakeholder-map.md` を作成し、次を含める:
- 主要なステークホルダーとその関心事
- 意思決定者と影響者の区別
- コミュニケーション要件

### Step 6: 状態の更新

`<record>/aidlc-state.md` を更新する:
- intent-capture を `[x]` completed にする
- current stage と next stage を更新する

### Step 7: 完了の提示と承認の要求

stage-protocol.md の完了テンプレートを完了絵文字とともに使用する: :bulb:
- intent statement と stakeholder map のサマリー
- レビュー経路: `<record>/ideation/intent-capture/`
- 標準の承認ゲート（Approve / Request Changes）

## Sensors

このステージの出力は `<record>/ideation/intent-capture/` 配下のmarkdown成果物である。

インポートされたセンサーがそれらの出力を検査する:

- **`required-sections`** は、出力がレジストリ既定（H2見出し2個以上）を含むか検証する。失敗時: 見出し不足で `SENSOR_FAILED` が発火し、詳細が `<record>/.aidlc-sensors/<stage-slug>/required-sections-<iso>.md` に書き出される。
- **`upstream-coverage`** は、出力の散文がこのステージの `consumes:` frontmatter に宣言された各成果物を参照しているか検証する。このステージは上流成果物を宣言していないため、センサーは実行されるが既定で参照漏れ入力ゼロと報告する。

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
