---
slug: code-generation
phase: construction
execution: ALWAYS
condition: 実行プラン内のすべてのユニットに対して必ず実行する。
lead_agent: aidlc-developer-agent
support_agents: []
mode: subagent
reviewer: aidlc-architecture-reviewer-agent
reviewer_max_iterations: 2
for_each: unit-of-work
workspace_requires: true
produces:
  - code-generation-plan
  - code-summary
consumes:
  - artifact: business-logic-model
    required: false
  - artifact: business-rules
    required: false
  - artifact: domain-entities
    required: false
  - artifact: performance-design
    required: false
  - artifact: security-design
    required: false
  - artifact: deployment-architecture
    required: false
  - artifact: unit-of-work
    required: true
  - artifact: requirements
    required: true
requires_stage:
  - units-generation
  - functional-design
  - nfr-requirements
  - nfr-design
  - infrastructure-design
sensors:
  - linter
  - type-check
scopes:
  - enterprise
  - feature
  - mvp
  - poc
  - bugfix
  - refactor
  - security-patch
  - workshop
inputs: ALL prior design artifacts for this unit
outputs: application code + code-generation-plan.md, code-summary.md (under this stage's per-unit record dir, engine-resolved)
---

# Code Generation（コード生成）

必須: 承認ゲート、質問フォーマット、完了メッセージについては stage-protocol.md に従うこと。

## 手順

### 重要なルール

- アプリケーションコードはワークスペースルートに置く。レコードディレクトリには決して置かない
- brownfield（既存改修）: ファイルをその場で修正する。ClassName_modified.java のような複製は決して作らない
- テスト自動化のため、インタラクティブなUI要素に data-testid 属性を追加する

### Step 1: ユニットの全成果物を読む

現在のユニットのすべての設計成果物を読む:
- 機能設計を `<record>/construction/{unit-name}/functional-design/` から（存在する場合）
- NFR要件を `<record>/construction/{unit-name}/nfr-requirements/` から（存在する場合）
- NFR設計を `<record>/construction/{unit-name}/nfr-design/` から（存在する場合）
- インフラ設計を `<record>/construction/{unit-name}/infrastructure-design/` から（存在する場合）
- アプリケーション設計を `<record>/inception/application-design/` から
- ユニット定義を `<record>/inception/units-generation/unit-of-work.md` から
- ストーリーマップを `<record>/inception/units-generation/unit-of-work-story-map.md` から

### Step 2: PART 1 — プランニング

`<record>/construction/{unit-name}/code-generation/code-generation-plan.md` に、各実装ステップのチェックボックスを備えた詳細なコード生成プランを作成する。ストーリーからコードステップへのトレーサビリティを含める——各プランステップを、それが実装するユーザーストーリーに対応付ける。

プランは（ユニットに該当する範囲で）次をカバーすること:
- [ ] ビジネスロジックの実装
- [ ] API／エンドポイント層
- [ ] リポジトリ／データアクセス層
- [ ] データベースマイグレーション／スキーマ変更
- [ ] ユニットテスト
- [ ] 統合テスト
- [ ] 設定ファイル
- [ ] ドキュメント（インラインおよびAPIドキュメント）
- [ ] デプロイ成果物（Dockerfile、IaC）

**テストファイルはプランに必須である。** アクティブなテスト戦略（stage-protocol.md §8 "Test Strategy"）を参照し、テストのスコープと量を決定する:
- **Minimal 戦略**: ユニットテストファイルのみ、要件駆動（要件ごとに1テスト、コンポーネントごとにハッピーパスを最低限）
- **Standard 戦略**: コンポーネントごとのユニットテストファイル（各5〜8テスト）＋主要な境界の統合テストスタブ
- **Comprehensive 戦略**: コンポーネントごとのユニット＋統合＋E2Eテストファイル（各10〜15テスト）

プランには次のステップを必ず含めること:
- [ ] アクティブなテスト戦略に見合ったテストファイル
- [ ] テスト設定（vitest.config、jest.config、または同等のもの）

ユーザーに提示するプランがテストファイルのステップを欠いている場合は、提示前に追加する。テストは Build and Test に先送りしない——そのステージは検証と拡張を行うのであって、ゼロから作るのではない。

明確な実行順序とトレーサビリティのため、各プランステップに連番を振る（Step 1、Step 2 など）。

**推奨されるプラン構成**（アーキテクチャが別の順序を要する場合は調整する）:

```
Step 1: Project structure setup (directories, config files, package.json/Cargo.toml/etc.)
Step 2: Data models / database schema / migrations
Step 3: Business logic layer (core domain logic, services)
Step 4: Business logic tests (unit tests for Step 3)
Step 5: API / endpoint layer (routes, controllers, handlers)
Step 6: API tests (unit + integration tests for Step 5)
Step 7: Repository / data access layer (queries, ORM config)
Step 8: Frontend components (if applicable — UI components, pages, state)
Step 9: Frontend tests (component tests, interaction tests)
Step 10: Configuration and environment setup (.env templates, build config)
Step 11: Test configuration (vitest.config, jest.config, or equivalent)
Step 12: Documentation (inline docs, API docs, README updates)
```

このレイヤーごとのアプローチは、依存先を依存元より先に構築することを保証する（データモデルをビジネスロジックより先に、ビジネスロジックをAPIより先に）。アーキテクチャが要求する場合は逸脱する（例: イベント駆動システム、独立したスタックを持つマイクロサービス）。

プランのサマリーをユーザーに提示する。

### Step 3: プランの承認

生成へ進む前に、プラン承認を得るための構造化された質問を提示する:
- "Approve Plan" — コード生成へ進む
- "Request Changes" — プランを修正する

### Step 4: PART 2 — 生成

委譲の前に、ユーザーに次を表示する:
"[N] 個のプランステップのコードを生成します。プロジェクトの複雑さによっては数分かかることがあります。完了したらサマリーを表示します。"

subagent_type="aidlc-developer-agent" で Task ツールに委譲する。

aidlc-developer-agent のペルソナとその知識は、名前付きエージェントによって自動的に読み込まれる。プロンプトに手動でペルソナを注入しないこと。

委譲プロンプトに次を含める:
- 現在のユニットのみの設計成果物（全ユニットではない）
- 各 inception フェーズ成果物の1〜2行サマリーとそのファイルパス（要件サマリー、ストーリーサマリー、アプリ設計サマリー）— サブエージェントは全文が必要なら特定のファイルを Read できる
- 承認済みの code-generation-plan.md（全文）
- プロジェクトのワークスペース詳細（言語、フレームワーク、aidlc-state.md の規約）
- 各プランステップを順番に実行し、完了したチェックボックスをマークする指示

サブエージェントは、すべてのコード、テストファイル、設定成果物をワークスペースに生成する。

### Step 5: コードサマリーの生成

サブエージェント完了後、`<record>/construction/{unit-name}/code-generation/code-summary.md` を作成し、次を記録する:
- 作成／修正したファイル
- 主要な実装判断
- テストカバレッジのサマリー
- プランからの逸脱があればその内容

### Step 6: 状態の更新

`<record>/aidlc-state.md` を更新する: {unit-name} の Code Generation を `[x]` completed にし、"Current Status" を更新する。

### Step 7: 完了

完了メッセージと承認ゲートを提示する:

```
# :computer: Code Generation Complete — {unit-name}
```

生成したコードのサマリー（ファイル、テスト、主要な判断）、その後:

```
**Review:** `<record>/construction/{unit-name}/code-generation/`
```

承認ゲート: 厳密に2択（Approve / Request Changes）。

> **注 — オーケストレーター管理のゲーティング。** このステージが Bolt の一部としてオーケストレーターから呼び出される場合（通常の Construction フロー）、上記のユニット単位の承認ゲートは**オーケストレーターによって抑制される**。Bolt 単位の単一ゲート（並列 Bolt バッチの場合はバッチ単位のゲート）が Bolt 内のすべてのユニットをカバーする。ユニット単位のゲートは直接呼び出し用途（例: `/aidlc --stage code-generation` で単一ユニットを再実行）のためにここに残っており、Task 経由で呼び出されたサブエージェントはこのゲートを自ら呼び出してはならない——オーケストレーターがバッチ全体のゲート提示を所有する。

## Sensors

このステージは、アクティブな Bolt のワークツリーに TypeScript/JavaScript コードを生成する。生成されたコードはワークスペースルートに存在する（レコードディレクトリ配下には決して置かない）。プランニングとサマリーの成果物（`code-generation-plan.md`、`code-summary.md`）は `<record>/construction/{unit-name}/code-generation/` 配下に存在する。

インポートされたセンサーがコード出力を検査する:

- **`linter`** は、プロジェクトに設定されたリンター（既定では eslint）をラップする。
  `matches: "**/*.{ts,js}"` フィルタにマッチするすべての Write/Edit で発火する。
  失敗時: リント違反が `SENSOR_FAILED` の監査行として記録され、
  詳細が `<record>/.aidlc-sensors/code-generation/linter-<iso>.md` に書き出される。
- **`type-check`** は、プロジェクトに設定された型チェッカー（既定では tsc）を
  ラップする。`**/*.{ts,tsx}` で発火する。失敗時: 型エラーが同様の詳細とともに
  `SENSOR_FAILED` を発する。

2つの汎用markdown形状センサー（`required-sections`、`upstream-coverage`）はここではインポートしていない——code-generation はmarkdown成果物ではなくコードを生成する。コードとmarkdownの両方を生成する将来のステージは、4つすべてをインポートすることになる。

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
