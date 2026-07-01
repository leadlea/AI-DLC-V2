---
slug: user-stories
phase: inception
execution: CONDITIONAL
condition: ユーザー向け機能、複数のペルソナ、複雑なビジネスロジック、または複数チームにまたがる作業が関わる場合に実行する。純粋なリファクタリング、独立したバグ修正、インフラのみの変更、または開発者向けツーリングの場合はスキップする。
lead_agent: aidlc-product-agent
support_agents:
  - aidlc-design-agent
mode: inline
reviewer: aidlc-product-lead-agent
reviewer_max_iterations: 2
produces:
  - stories
  - personas
  - user-stories-assessment
consumes:
  - artifact: requirements
    required: true
  - artifact: business-overview
    required: false
    conditional_on: brownfield
  - artifact: component-inventory
    required: false
    conditional_on: brownfield
  - artifact: team-practices
    required: false
requires_stage:
  - requirements-analysis
sensors:
  - required-sections
  - upstream-coverage
scopes:
  - enterprise
  - feature
  - mvp
  - workshop
inputs: <record>/inception/requirements-analysis/requirements.md, RE artifacts (if brownfield)
outputs: stories.md, personas.md, user-stories-assessment.md (under this stage's record dir, engine-resolved)
---

# User Stories（ユーザーストーリー）

必須: 承認ゲート、質問フォーマット、完了メッセージについては stage-protocol.md に従うこと。

## 手順

### Step 1: エージェントペルソナの読み込み

aidlc-product-agent のペルソナを `agents/aidlc-product-agent.md` から、知識を `.kiro/knowledge/aidlc-product-agent/` から読み込む。
ユーザー体験についての補助的な視点のために、aidlc-design-agent のペルソナを `agents/aidlc-design-agent.md` から、知識を `.kiro/knowledge/aidlc-design-agent/` から読み込む。

### Step 2: ユーザーストーリーが必要か検証する

このプロジェクトで user stories が価値を付加するか評価する。判断理由を提示する:
- **実行する条件**: ユーザー向け機能、複数のユーザーペルソナ、複雑なビジネスロジック、複数チーム間の調整が必要
- **スキップする条件**: 純粋なリファクタリング、独立したバグ修正、インフラのみ、開発者向けツーリング

`<record>/inception/user-stories/user-stories-assessment.md` を作成し、評価を文書化する:
- 判断: Execute または Skip
- 根拠: このプロジェクトで user stories が必要／不要である理由
- 考慮した要因: プロジェクト種別、ユーザー向けの範囲、複雑さのシグナル
- 実行する場合: stories が最も価値を生む主要領域
- スキップする場合: 代替となるカバレッジは何か（例: requirements 単体で十分）

スキップする場合は、aidlc-state.md にスキップ理由を記録して次ステージへ進む。

### Step 3: 先行コンテキストの読み込み

- `<record>/inception/requirements-analysis/requirements.md` を読む
- brownfield の場合: 関連する RE 成果物を `aidlc/spaces/<active-space>/codekb/<repo>/`（`codekb-path --repo <repo>` が出力するディレクトリ）から読む

---

## PART 1: Planning

### Step 4: 質問を含むストーリープランの作成

`<record>/inception/user-stories/user-stories-questions.md` にストーリープランを作成し、次を含める:
- **ペルソナ開発のアプローチ** — ユーザーは誰か。彼らのゴールは何か。
- **ストーリーフォーマット** — INVEST 基準（Independent、Negotiable、Valuable、Estimable、Small、Testable）を用いる
- **ストーリーの優先順位付け** — requirements 分析に基づき、各ストーリーに MoSCoW 優先度（Must Have / Should Have / Could Have / Won't Have）を割り当てる。MVP の境界は Delivery Planning で正式に決定される。ストーリー優先度はその決定に情報を与える。
- **分解アプローチの選択肢** — 機能別、ペルソナ別、ワークフロー別、ドメイン領域別、エピック別
- **埋め込み質問** — ペルソナやストーリー粒度についてのユーザー入力には [Answer]: タグ形式を用いる

### Step 5: 回答の収集

stage-protocol.md §3 の質問フローに従って回答を収集する（対話モードの選択を提示し、回答を集め、ファイルへ書き戻す）。

### Step 6: 回答の分析

必須の曖昧性分析:
- すべての回答を曖昧な表現（"mix of"、"not sure"、"depends"、"probably"）についてスキャンする
- 回答間の矛盾をチェックする
- 記述漏れを特定する
- 曖昧性が1つでもあればフォローアップ質問を作成する

### Step 7: プランの提示と生成

ストーリープランのサマリー（ペルソナ数、ストーリー数、分解アプローチ）をインラインで提示する。その後ただちに PART 2: Generation へ進む。ユーザーは結合された出力（プラン + 生成されたストーリー）を完了ゲートでレビューし承認する。

生成完了前にユーザーがフィードバックを差し込んだ場合は、修正リクエストとして扱う——生成を続行する前にプランを相応に更新する。

---

## PART 2: Generation

### Step 8: プランの実行 — ストーリーとペルソナの生成

承認されたプランに基づき、次を生成する:

**`<record>/inception/user-stories/personas.md`:**
- ユーザーペルソナの定義（名前、役割、ゴール、ペインポイント、文脈）
- ペルソナの関係と優先順位ランキング

**`<record>/inception/user-stories/stories.md`:**
- 標準フォーマットの user stories:「As a [persona], I want [goal], so that [benefit]」
- 各ストーリーの受け入れ基準
- ストーリー優先度（Must Have / Should Have / Could Have / Won't Have）
- ストーリーの依存関係と相互関係
- INVEST 準拠のノート

### Step 9: 状態の更新

`<record>/aidlc-state.md` を更新する:
- User Stories を `[x]` completed にする
- current stage と next stage を更新する

### Step 10: 完了の提示と承認の要求

stage-protocol.md の完了テンプレートを完了絵文字とともに使用する: :books:
- 生成したペルソナとストーリーのサマリー
- レビュー経路: `<record>/inception/user-stories/`
- 選択肢付きの構造化された承認質問: Approve（Delivery Planning へ進む）／ Request Changes

## Sensors

このステージの出力は `<record>/inception/user-stories/` 配下のmarkdown成果物である。

インポートされたセンサーがそれらの出力を検査する:

- **`required-sections`** は、出力がレジストリ既定（H2見出し2個以上）を含むか検証する。失敗時: 見出し不足で `SENSOR_FAILED` が発火し、詳細が `<record>/.aidlc-sensors/<stage-slug>/required-sections-<iso>.md` に書き出される。
- **`upstream-coverage`** は、出力の散文がこのステージの `consumes:` frontmatter に宣言された各成果物を参照しているか検証する。失敗時: 上流参照の不足で `SENSOR_FAILED` が発火し、参照されていない各成果物を列挙する（このステージは `requirements`、`team-practices` を consume する）。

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
