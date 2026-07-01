---
slug: application-design
phase: inception
execution: CONDITIONAL
condition: 新しいコンポーネントやサービスが必要な場合、またはサービス層の設計が必要な場合に実行する。変更が既存コンポーネントの修正のみの場合はスキップする。
lead_agent: aidlc-architect-agent
support_agents:
  - aidlc-aws-platform-agent
  - aidlc-design-agent
mode: inline
reviewer: aidlc-architecture-reviewer-agent
reviewer_max_iterations: 2
produces:
  - components
  - component-methods
  - services
  - component-dependency
  - decisions
consumes:
  - artifact: requirements
    required: true
  - artifact: stories
    required: false
  - artifact: architecture
    required: false
    conditional_on: brownfield
  - artifact: component-inventory
    required: false
    conditional_on: brownfield
  - artifact: team-practices
    required: false
requires_stage:
  - requirements-analysis
  - refined-mockups
sensors:
  - required-sections
  - upstream-coverage
scopes:
  - enterprise
  - feature
  - mvp
  - workshop
inputs: <record>/inception/requirements-analysis/requirements.md, <record>/inception/user-stories/stories.md (if produced), RE artifacts (if brownfield)
outputs: components.md, component-methods.md, services.md, component-dependency.md, decisions.md (under this stage's record dir, engine-resolved)
---

# Application Design（アプリケーション設計）

必須: 承認ゲート、質問フォーマット、完了メッセージについては stage-protocol.md に従うこと。

## 手順

### Step 1: エージェントペルソナの読み込み

aidlc-architect-agent のペルソナを `agents/aidlc-architect-agent.md` から、知識を `.kiro/knowledge/aidlc-architect-agent/` から読み込む。
aidlc-aws-platform-agent のペルソナを `agents/aidlc-aws-platform-agent.md` から、知識を `.kiro/knowledge/aidlc-aws-platform-agent/` から読み込む（AWSサービスマッピング用）。
aidlc-design-agent のペルソナを `agents/aidlc-design-agent.md` から、知識を `.kiro/knowledge/aidlc-design-agent/` から読み込む（UIコンポーネント仕様とUXに基づく設計制約用）。

### Step 2: 先行コンテキストの読み込み

- `<record>/inception/requirements-analysis/requirements.md` を読む
- `<record>/inception/user-stories/stories.md` を読む（生成済みの場合）
- brownfield（既存改修）の場合: 関連する RE 成果物を読む（特に architecture.md、component-inventory.md、dependencies.md）

### Step 3: 質問を含む設計プランの作成

`<record>/inception/application-design/application-design-questions.md` を作成し、文脈に応じた質問を [Answer]: タグ形式で記述する:
- コンポーネント境界の決定
- アーキテクチャスタイルの選好（未決定の場合）
- サービス間通信パターン（同期 vs 非同期、REST vs gRPC vs イベント）
- データの所有権と保存戦略
- 既存コンポーネントとの統合方針（brownfield）
- UIコンポーネント構造（ユーザー向けの場合、UXデザイナー視点に基づく）

### Step 4: 回答の収集と分析

stage-protocol.md §3 の質問フローに従って回答を収集する（対話モードの選択を提示し、回答を集め、ファイルへ書き戻す）。
- 必須の曖昧性分析: 曖昧な表現・矛盾・記述漏れをスキャンする
- 曖昧性が1つでもあればフォローアップ質問を作成する
- 先へ進む前にすべての曖昧性を解消する

### Step 5: 設計成果物の生成

`<record>/inception/application-design/` に5つの設計成果物を作成する:

**components.md:**
- コンポーネント名と目的
- コンポーネントの責務（各コンポーネントが何を所有するか）
- コンポーネントのインターフェース（公開API面）
- コンポーネントの境界と所有権

**component-methods.md:**
- 各コンポーネントの公開インターフェースのメソッドシグネチャ
- メソッドの概要レベルの目的（詳細なビジネスルールは Functional Design に属する）
- 入力／出力の型
- メソッドごとのエラーハンドリング方針

**services.md:**
- サービスの定義と責務
- オーケストレーションパターン（コレオグラフィ vs オーケストレーション）
- サービス間通信の契約
- サービスのライフサイクルとスケーリング特性

**component-dependency.md:**
- 依存関係マトリクス（どのコンポーネントがどれに依存するか）
- コンポーネント間の通信パターン（同期、非同期、イベント駆動）
- コンポーネント間のデータフロー
- 共有リソースの特定

**decisions.md:**
- 重要な設計判断ごとのアーキテクチャ決定記録（ADR）
- 各ADRには次を含める: 背景（Context）、決定（Decision）、影響（Consequences）、検討した代替案（Alternatives Considered）
- 主要な決定のトレードオフ分析
- 可逆性の評価（変更容易 vs 固定済み）

#### アーキテクチャの選択肢（実行可能な手法が複数ある場合）

設計判断に実行可能な手法が複数ある場合は、決定を記録する前にトレードオフを提示する:

- Option A — <名称>: 利点／欠点／可逆性
- Option B — <名称>: 利点／欠点／可逆性
- 推奨: <選択肢> （理由: <NFRに紐づくトレードオフ>）

チームがゲートで選択し（所有権はチームに残る）、その後、選んだ選択肢と
**却下した代替案（Alternatives Rejected）** セクションを decisions.md の ADR に追記する。

実行可能な選択肢が1つだけの場合は、その理由を述べてこのブロックを省略する。

### Step 6: 状態の更新

`<record>/aidlc-state.md` を更新する:
- Application Design を `[x]` completed にする
- current stage と next stage を更新する

### Step 7: 完了の提示と承認の要求

stage-protocol.md の完了テンプレートを完了絵文字とともに使用する: :building_construction:
- 生成した設計成果物のサマリー
- 主要なアーキテクチャ決定のハイライト
- レビュー経路: `<record>/inception/application-design/`
- 選択肢付きの構造化された承認質問:
  - Approve（次ステージへ進む）
  - Request Changes（修正フィードバックを提供）
  - Add Units Generation（実行プランで省略されていた場合）

## Sensors

このステージの出力は `<record>/inception/application-design/` 配下のmarkdown成果物である。

インポートされたセンサーがそれらの出力を検査する:

- **`required-sections`** は、出力がレジストリ既定（H2見出し2個以上）を含むか検証する。失敗時: 見出し不足で `SENSOR_FAILED` が発火し、詳細が `<record>/.aidlc-sensors/<stage-slug>/required-sections-<iso>.md` に書き出される。
- **`upstream-coverage`** は、出力の散文がこのステージの `consumes:` frontmatter に宣言された各成果物を参照しているか検証する。失敗時: 上流参照の不足で `SENSOR_FAILED` が発火し、参照されていない各成果物を列挙する（このステージは `requirements`、`stories`、`team-practices` を consume する）。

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
