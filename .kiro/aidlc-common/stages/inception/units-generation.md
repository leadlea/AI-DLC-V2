---
slug: units-generation
phase: inception
execution: ALWAYS
condition: スコープ内では常に実行する。Stage 2.8 Delivery Planning が Bolt シーケンシングに消費する依存 DAG を生成する。コンパイル済みスコープグリッドでは 2.7 と 2.8 は一緒に動く——スコープごとに両方 EXECUTE か両方 SKIP。
lead_agent: aidlc-architect-agent
support_agents:
  - aidlc-delivery-agent
mode: inline
reviewer: aidlc-architecture-reviewer-agent
reviewer_max_iterations: 2
produces:
  - unit-of-work
  - unit-of-work-dependency
  - unit-of-work-story-map
consumes:
  - artifact: components
    required: true
  - artifact: component-methods
    required: true
  - artifact: services
    required: true
  - artifact: component-dependency
    required: true
  - artifact: decisions
    required: true
  - artifact: requirements
    required: true
  - artifact: stories
    required: false
requires_stage:
  - application-design
sensors:
  - required-sections
  - upstream-coverage
scopes:
  - enterprise
  - feature
  - mvp
  - workshop
inputs: <record>/inception/application-design/ (all design artifacts), <record>/inception/requirements-analysis/requirements.md, <record>/inception/user-stories/stories.md (if produced)
outputs: unit-of-work.md, unit-of-work-dependency.md, unit-of-work-story-map.md (under this stage's record dir, engine-resolved)
---

# Units Generation（作業単位の生成）

必須: 承認ゲート、質問フォーマット、完了メッセージについては stage-protocol.md に従うこと。

NOTE: **Stage 2.7 は依存 DAG（トポロジー）を生成する。Stage 2.8 はその中を通る経済的な経路（Bolt シーケンス）を選ぶ。** 2.7 は実装順序を推奨したりクリティカルパスを特定したりしてはならない——それらは 2.8 の経済的シーケンシングの決定である。このステージは何が何に依存しうるかを記述する。2.8 は何を先に出荷するか、その理由を決める。

---

## 手順

### PART 1: Planning

### Step 1: エージェントペルソナの読み込み

aidlc-architect-agent のペルソナを `agents/aidlc-architect-agent.md` から、知識を `.kiro/knowledge/aidlc-architect-agent/` から読み込む。
実現可能性の検証と優先順位付けのために、aidlc-delivery-agent のペルソナを `agents/aidlc-delivery-agent.md` から、知識を `.kiro/knowledge/aidlc-delivery-agent/` から読み込む。

### Step 2: 先行コンテキストの読み込み

- `<record>/inception/application-design/` のすべての成果物を読む（components.md、component-methods.md、services.md、component-dependency.md、decisions.md）
- `<record>/inception/requirements-analysis/requirements.md` を読む
- `<record>/inception/user-stories/stories.md` を読む（生成済みの場合）

### Step 3: 質問を含む分解プランの作成

`<record>/inception/units-generation/units-generation-questions.md` を [Answer]: タグ形式の質問とともに作成する:
- Unit の境界戦略（サービス別、機能別、ドメイン別、デプロイ対象別）
- Unit の粒度の選好（粗粒度 vs 細粒度）
- 依存関係の順序の選好（厳密にトポロジカルのみか、独立した Unit 間の並列性を許容するか）
- Unit 間の統合ポイントと契約（API、共有データ、イベント）
- デプロイモデル（モノリシックデプロイ、独立デプロイ、ハイブリッド）

NOTE: 実装順序の優先度（value-first、risk-first、walking-skeleton-first）について尋ねてはならない。それらは Stage 2.8 Delivery Planning に属する経済的シーケンシングの決定である。

### Step 4: 回答の収集と分析

stage-protocol.md §3 の質問フローに従って回答を収集する（対話モードの選択を提示し、回答を集め、ファイルへ書き戻す）。
- 必須の曖昧性分析: 曖昧な表現・矛盾・記述漏れをスキャンする
- 曖昧性が1つでもあればフォローアップ質問を作成する
- 先へ進む前にすべての曖昧性を解消する

### Step 5: プランの承認取得

分解プランを構造化された質問としてユーザーに提示する:
- アプローチを要約する: Unit の境界戦略、推定 Unit 数、依存構造
- 選択肢: Approve Plan / Revise Plan

---

### PART 2: Generation

### Step 6: プランの実行 — Unit 成果物の生成

承認されたプランに基づき、`<record>/inception/units-generation/` に3つの成果物を生成する:

**unit-of-work.md:**
- Unit の定義（名前、説明、境界）
- Unit の責務（各 Unit が何を所有し、何を提供するか）
- Unit ごとのデプロイモデル（スタンドアロン、共有、埋め込み）
- Unit ごとの相対的な複雑さ見積もり（S/M/L/XL）
- Unit ごとの実装ノートと制約

**unit-of-work-dependency.md:**
- Unit 間の依存 DAG（有向エッジ:「A は B に依存する」）。サイクルフリーでなければならない。
- Unit 間の統合ポイント（API、共有データ、イベント）
- 並列開発の機会（相互に依存のない Unit の集合——複数の妥当なトポロジカル順序が存在する）
- 必須の `yaml` フェンスブロック（下記）——散文 DAG の機械可読なミラー。下流のバッチファンアウトは散文ではなくこのブロックから計算されるため、存在し、整形式で、サイクルフリーでなければならない。`required-sections` センサーがこのステージのゲートでこれをチェックする。

このフェンスブロックは、各 Unit とその直接依存（依存先の Unit 名）を列挙する。独立した Unit は `depends_on: []` を持つ。各 Unit はちょうど1回だけ命名する。`depends_on` リスト内のすべての名前は宣言された Unit でなければならない。どの Unit も自身に依存してはならない。エッジは非循環でなければならない:

```yaml
units:
  - name: <unit-name>
    depends_on: []
  - name: <another-unit>
    depends_on: [<unit-name>]
```

NOTE: この成果物はトポロジーのみを記述する。単一の「推奨ビルド順序」を選んだりクリティカルパスを特定したりしない——それらはこの DAG を入力として 2.8 で行われる経済的決定である。

**unit-of-work-story-map.md:**
- 各 user story を、それを実装する Unit に対応付ける
- 複数の Unit にまたがる story（横断的関心事）
- 各 Unit 内での story 実装順序
- カバレッジ検証: すべての story が割り当てられ、すべての Unit が story を持つ

### Step 7: 状態の更新

`<record>/aidlc-state.md` を更新する:
- Units Generation を `[x]` completed にする
- current stage と next stage を更新する
- Construction フェーズ向けに Unit リストを記録する

### Step 8: 完了の提示と承認の要求

stage-protocol.md の完了テンプレートを完了絵文字とともに使用する: :wrench:
- 定義した Unit、対応付けた依存関係、割り当てた story のサマリー
- レビュー経路: `<record>/inception/units-generation/`
- 選択肢付きの構造化された承認質問: Approve（Construction フェーズへ進む）／ Request Changes

## Sensors

このステージの出力は `<record>/inception/units-generation/` 配下のmarkdown成果物である。

インポートされたセンサーがそれらの出力を検査する:

- **`required-sections`** は、出力がレジストリ既定（H2見出し2個以上）を含むか検証し、——`unit-of-work-dependency.md` に限っては——必須の `yaml` フェンスエッジブロックが存在し、整形式で、サイクルフリーであるかを検証する。失敗時: 見出し不足、またはエッジブロックの欠落／不正形式／循環で `SENSOR_FAILED` が発火し、詳細が `<record>/.aidlc-sensors/<stage-slug>/required-sections-<iso>.md` に書き出される。
- **`upstream-coverage`** は、出力の散文がこのステージの `consumes:` frontmatter に宣言された各成果物を参照しているか検証する。失敗時: 上流参照の不足で `SENSOR_FAILED` が発火し、参照されていない各成果物を列挙する（このステージは `components`、`component-methods`、`services`、`component-dependency`、`decisions`、`requirements`、`stories` を consume する）。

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
