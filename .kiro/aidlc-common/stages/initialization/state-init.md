---
slug: state-init
phase: initialization
execution: ALWAYS
condition: 完全に内容を満たした状態ファイルを作成し、ルーティングを決定する——自動で先へ進む。
lead_agent: orchestrator
support_agents: []
mode: inline
produces: []
consumes: []
requires_stage:
  - workspace-detection
sensors: []
scopes:
  - enterprise
  - feature
  - mvp
  - poc
  - bugfix
  - refactor
  - infra
  - security-patch
  - workshop
inputs: workspace classification from workspace-detection, scope from orchestrator
outputs: <record>/aidlc-state.md (full populated version, engine-resolved)
---

# State Initialization（状態初期化）

`aidlc-utility init` の内部で決定論的に実行される。状態ファイルの契約に関するリファレンスとして保持されている。

必須: 状態トラッキングと監査ログについては stage-protocol.md に従うこと。

## 手順

### Step 1: 状態の更新

1. `<record>/aidlc-state.md` を更新する: `Current Stage` を `initializing state` に設定する
2. state-init を `[-]` in progress にする

### Step 2: 完全な状態ファイルの作成

状態テンプレートを `.kiro/knowledge/aidlc-shared/state-template.md` から読む。
`<record>/aidlc-state.md` を、完全に内容を満たした版で上書きする:
- プロジェクト説明（orchestrator の $ARGUMENTS、または `<record>/audit/<host>-<clone>.md` から）
- プロジェクトタイプ（workspace-detection による greenfield/brownfield）
- ワークスペース状態（workspace-detection が検出した言語、フレームワーク、ビルドシステム）
- 開始日 — Bash で `date -u +'%Y-%m-%dT%H:%M:%SZ'` を実行する
- スコープ設定（スコープのルーティングに従って実行／スキップするステージ）
- ステージ進捗チェックボックス一式（全ステージ。INITIALIZATION ステージのうち workspace-scaffold、workspace-detection は [x] とする）
- state-init を `[-]` in progress にする
- Total Stages: EXECUTE ステージのみを数える（SKIP は含めない）。権威ある件数はコンパイル済みスコープグリッド（`.kiro/tools/data/scope-grid.json`。各ステージの `scopes:` frontmatter から転置される。最新の表は `bun .kiro/tools/aidlc-utility.ts scope-table` で取得）に由来する。現時点の値:
  | Scope | EXECUTE / Total |
  |-------|-----------------|
  | enterprise / feature | 31 / 31 |
  | mvp | 21 / 31 |
  | poc | 8 / 31 |
  | bugfix | 7 / 31 |
  | refactor | 8 / 31 |
  | infra | 12 / 31 |
  | security-patch | 9 / 31 |
  | workshop | 24 / 31 |
- Completed: 完了した INITIALIZATION ステージ数に設定する（通常は3）
- In Progress: 初期化後の最初のステージ名に設定する
- Active Agent: 初期化後の最初のステージの主担当エージェントに設定する（Stage Graph から）

### Step 3: ルーティングの決定

プロジェクトタイプに基づく:
- **Brownfield** → 初期化後の最初のステージ: reverse-engineering（Inception）
- **Greenfield** → 初期化後の最初のステージ: requirements-analysis（Inception）。reverse-engineering はスキップ

ルーティング決定で aidlc-state.md を更新する:
- スコープ＋プロジェクトタイプに基づき `Stages to Execute` と `Stages to Skip` を設定する
- greenfield プロジェクトでは reverse-engineering を SKIP にする

### Step 4: 状態の確定

**`--init` から呼び出された場合:**
- Lifecycle Phase を READY に設定する
- Current Stage を `workspace initialized — run /aidlc [scope] to start` に設定する
- Ideation フェーズへは進まない

**ワークフロー開始から呼び出された場合:**
- Lifecycle Phase を初期化後の最初のフェーズ（スコープに応じて IDEATION または INCEPTION）に設定する
- Current Stage を初期化後の最初のステージに設定する

### Step 5: 状態と監査の更新

1. `<record>/aidlc-state.md` で state-init を `[x]` completed にする
2. `<record>/audit/<host>-<clone>.md` に WORKSPACE_INITIALISED イベントを、プロジェクトタイプと技術スタックの要約とともに追記する

### Step 6: 自動で先へ進む

このステージには承認ゲートが無い——初期化後の最初のステージへ自動で進む（--init から呼び出された場合は停止する）。

## Sensors

このステージは `aidlc-state.ts` を通じて `<record>/aidlc-state.md` を
決定論的に書き込む。状態ファイルは構造化されたマニフェストであり、
markdownの形状を対象とするセンサーが扱うような自由形式の成果物ではない——
したがって frontmatter の `sensors:` リストは空である。

状態ファイルの形状（見出しの集合、必須フィールド）を検証する将来のチェックは、
独立したマニフェストとして導入され、ここで `sensors:` 経由でインポートされる。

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
