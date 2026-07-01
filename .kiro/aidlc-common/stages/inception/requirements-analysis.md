---
slug: requirements-analysis
phase: inception
execution: ALWAYS
condition: 常に実行する — 深度はプロジェクトの複雑さに応じてスケールする
lead_agent: aidlc-product-agent
support_agents: []
mode: inline
reviewer: aidlc-product-lead-agent
reviewer_max_iterations: 2
produces:
  - requirements
  - requirements-analysis-questions
consumes:
  - artifact: intent-statement
    required: false
  - artifact: scope-document
    required: false
  - artifact: business-overview
    required: false
    conditional_on: brownfield
  - artifact: architecture
    required: false
    conditional_on: brownfield
  - artifact: code-structure
    required: false
    conditional_on: brownfield
  - artifact: team-practices
    required: false
requires_stage:
  - approval-handoff
  - reverse-engineering
sensors:
  - required-sections
  - upstream-coverage
scopes:
  - enterprise
  - feature
  - mvp
  - poc
  - bugfix
  - refactor
  - infra
  - workshop
inputs: RE artifacts (if brownfield), user's project description (from <record>/audit/<host>-<clone>.md)
outputs: requirements.md, requirements-analysis-questions.md (under this stage's record dir, engine-resolved)
---

# Requirements Analysis（要件分析）

必須: 承認ゲート、質問フォーマット、完了メッセージについては stage-protocol.md に従うこと。

## 手順

### Step 1: エージェントペルソナの読み込み

aidlc-product-agent のペルソナを `agents/aidlc-product-agent.md` から、知識を `.kiro/knowledge/aidlc-product-agent/` から読み込む。

### Step 2: 先行コンテキストの読み込み

- brownfield の場合: RE 成果物を `aidlc/spaces/<active-space>/codekb/<repo>/`（`codekb-path --repo <repo>` が出力するディレクトリ）から読む
- ユーザーのプロジェクト記述を `<record>/audit/<host>-<clone>.md` から読む

### Step 3: ユーザーリクエストの分析

ユーザーのリクエストを次の観点で評価する:
- **明確さ（Clarity）**: リクエストはどの程度よく定義されているか。
- **種別（Type）**: 新機能、機能拡張、リファクタリング、バグ修正、マイグレーション
- **範囲（Scope）**: 単一コンポーネント、複数コンポーネント、システム全体
- **複雑さ（Complexity）**: 単純、標準、複雑

### Step 4: 深度の決定

複雑さの評価に基づく:
- **Minimal**: 明確なリクエスト、狭い範囲、十分に理解されたドメイン
- **Standard**: 中程度の範囲、いくつかの未知、複数のステークホルダー
- **Comprehensive**: 大きな範囲、重大な未知、複雑なドメイン

### Step 5: 現状の要件の評価

ユーザー入力から既知の事柄を抽出し整理する:
- 明示的な機能要件
- 暗黙の非機能要件
- 制約と前提
- ビジネス文脈とゴール

### Step 6: 網羅性の分析

6つの次元でカバレッジを評価する:
1. **機能要件** — コア挙動、機能、ユースケース
2. **非機能要件** — パフォーマンス、セキュリティ、スケーラビリティ、信頼性
3. **ユーザーシナリオ** — ユーザーのワークフロー、エッジケース、エラーシナリオ
4. **ビジネス文脈** — ゴール、成功指標、ステークホルダー、制約
5. **技術的文脈** — 統合ポイント、プラットフォーム要件、技術的制約
6. **品質特性** — 保守性、テスト容易性、アクセシビリティ、ユーザビリティ

各次元のギャップを特定する。

### Step 7: 明確化のための質問の生成

PROACTIVE: 6つの次元すべてにわたって要件が例外的に明確かつ完全でない限り、常に明確化のための質問を生成する。

`<record>/inception/requirements-analysis/requirements-analysis-questions.md` を、stage-protocol.md の [Answer]: タグ形式を用いて作成する。A〜E の選択肢を持つ文脈に応じた質問を含める。すべての質問は最後の選択肢として `X. Other (please specify)` で終わらなければならない。すべての [Answer]: タグは空のままにする。

その後、stage-protocol.md セクション3 の統一質問フローに従う: ガイド付き（対話）モードとセルフガイド（ファイル編集）モードのいずれかをユーザーに選んでもらう。いずれの場合も、先へ進む前にすべての回答がファイルに書き込まれていることを確認する。

### Step 8: 回答の収集と分析

すべての回答が集まった後:
1. `<record>/inception/requirements-analysis/requirements-analysis-questions.md` を読む
2. すべての `[Answer]:` タグが埋まっていることを確認する。空のものがあれば、未回答の質問を構造化された質問として提示し、回答を書き戻す。部分的な回答で先へ進んではならない。
3. その後、完全な回答セットに対して曖昧性検出と矛盾分析を行う。

- 必須の曖昧性検出: すべての回答を曖昧な表現（"mix of"、"not sure"、"depends"、"probably"、"maybe"）についてスキャンする
- 回答間の矛盾をチェックする
- 要件生成に必要な記述漏れを特定する

### Step 9: フォローアップ質問

Step 8 で曖昧性・あいまいさ・矛盾が1つでも見つかった場合:
- 特定の曖昧性をターゲットにしたフォローアップ質問を作成する
- 先へ進む前にすべての曖昧性を解消する
- 迷ったら質問する。不完全な回答は質の低い設計につながる。

### Step 10: 要件の生成

`<record>/inception/requirements-analysis/requirements.md` を作成し、次を含める:
- **意図分析（Intent analysis）** — ユーザーが達成しようとしていること（機能だけでなくゴール）
- **機能要件** — 機能領域またはドメインで整理する
- **非機能要件** — パフォーマンス、セキュリティ、スケーラビリティの目標
- **制約** — 技術的・ビジネス的・組織的な制約
- **前提** — 根拠付きで文書化された前提
- **スコープ外** — 明示的に除外する項目
- **未解決の質問** — 後続ステージのために残る不確実性

### Step 11: 状態の更新

`<record>/aidlc-state.md` を更新する:
- Requirements Analysis を `[x]` completed にする
- current stage と next stage を更新する

### Step 12: 完了の提示と承認の要求

stage-protocol.md の完了テンプレートを完了絵文字とともに使用する: :mag:
- 生成した要件のサマリー
- レビュー経路: `<record>/inception/requirements-analysis/`
実行状態で User Stories が SKIP に設定されている場合:
```question
prompt: "Requirements Analysis complete. How would you like to proceed?"
header: Approval
multiSelect: false
options:
  - label: Approve
    description: Continue to next stage
  - label: Request Changes
    description: Provide revision feedback
  - label: Add User Stories
    description: Include User Stories stage (currently skipped)
```
"Add User Stories" が選択された場合: aidlc-state.md を更新し、User Stories を実行待ち（pending）にする。

User Stories が SKIP に設定されていない場合: 標準の2択承認（Approve / Request Changes）を用いる。

## Sensors

このステージの出力は `<record>/inception/requirements-analysis/` 配下のmarkdown成果物である。

インポートされたセンサーがそれらの出力を検査する:

- **`required-sections`** は、出力がレジストリ既定（H2見出し2個以上）を含むか検証する。失敗時: 見出し不足で `SENSOR_FAILED` が発火し、詳細が `<record>/.aidlc-sensors/<stage-slug>/required-sections-<iso>.md` に書き出される。
- **`upstream-coverage`** は、出力の散文がこのステージの `consumes:` frontmatter に宣言された各成果物を参照しているか検証する。失敗時: 上流参照の不足で `SENSOR_FAILED` が発火し、参照されていない各成果物を列挙する（このステージは `intent-statement`、`scope-document`、`team-practices` を consume する）。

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
