---
slug: workspace-scaffold
phase: initialization
execution: ALWAYS
condition: インテント単位のレコードと成果物ディレクトリを ensure-exists する——冪等（必要時に作成し、既存はスキップ）。
lead_agent: orchestrator
support_agents: []
mode: inline
produces: []
consumes: []
requires_stage: []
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
inputs: none (first stage after session start)
outputs: the per-intent record tree (stage artifact dirs + verification dir) and the space-level knowledge/ dir
---

# Workspace Scaffold（ワークスペースの足場作成）

`aidlc-utility intent-birth` の内部で決定論的に実行される。ワークスペースのシェルは `dist/`（SEED）に同梱されている。birth はインテント単位のレコードと成果物ディレクトリを ensure-exists するだけ（必要時に作成、冪等）。監査イベントのセマンティクスに関するリファレンスとして保持されている。

必須: 状態トラッキングと監査ログについては stage-protocol.md に従うこと。

## 手順

### Step 1: 状態の更新

1. `<record>/aidlc-state.md` を更新する: `Current Stage` を `scaffolding workspace` に設定する
2. workspace-scaffold を `[-]` in progress にする

### Step 2: スペースの knowledge ディレクトリを ensure する

スペースレベルのドメイン知識ディレクトリ
`aidlc/spaces/<space>/knowledge/`（略記 `aidlc/knowledge/`）を ensure-exists する。
これは**ブートストラップ時点では自由形式かつ空**である——固定のファイルセットも、
エージェント別のサブディレクトリも、シードされた README も無い。チームは時間をかけて
ここに独自の markdown を追加する。このディレクトリは `memory/`、`codekb/`、`intents/` の
兄弟であり、ドメイン知識は1つのインテントのレコードに閉じ込められるのではなく、
スペース内のすべてのインテントを横断して蓄積される。エージェントペルソナは、
`aidlc/knowledge/aidlc-shared/` と `aidlc/knowledge/<agent>/` が存在すれば、そこから
チーム知識を読む——それらはチームが作成するものであり、birth は作成しない。
（エンジンのエージェント別 METHODOLOGY 知識は別途、`.kiro/knowledge/` 配下に
読み取り専用で同梱される。）

### Step 3: ステージ成果物ディレクトリを ensure する

アクティブなインテントのレコードディレクトリ `aidlc/spaces/<space>/intents/<YYMMDD>-<label>/` 配下に、
空のインテント単位のステージ成果物ディレクトリ（README なし）を ensure-exists する——
冪等（必要時に作成）:

- `<record>/initialization/` — workspace-scaffold/、workspace-detection/、state-init/
- `<record>/ideation/` — intent-capture/、market-research/、feasibility/、scope-definition/、team-formation/、rough-mockups/、approval-handoff/
- `<record>/inception/` — reverse-engineering/、requirements-analysis/、user-stories/、refined-mockups/、application-design/、units-generation/、delivery-planning/
- `<record>/construction/` — build-and-test/、ci-pipeline/
- `<record>/operation/` — deployment-pipeline/、environment-provisioning/、deployment-execution/、observability-setup/、incident-response/、performance-validation/、feedback-optimization/
- `<record>/verification/`

### Step 4: 確認の表示

作成したディレクトリ構造をユーザーへ知らせるため一覧表示する。

### Step 5: 状態と監査の更新

1. `<record>/aidlc-state.md` で workspace-scaffold を `[x]` completed にする
2. `<record>/audit/<host>-<clone>.md` に WORKSPACE_SCAFFOLDED イベントを追記する

### Step 6: 自動で先へ進む

このステージには承認ゲートが無い——次のステージ（workspace-detection）へ自動で進む。

## Sensors

このステージは `aidlc-utility intent-birth` の内部で決定論的なセットアップロジックを実行する——
インテント単位のレコードと成果物ディレクトリを ensure-exists し、状態イベントを発行する。
エージェントが著した markdown はここに生成されないため、frontmatter の `sensors:`
リストは空である。

後にフォークがこのステージをカスタマイズして markdown レポートを書くようにする場合は、
このファイルの frontmatter で `sensors:` 経由で関連マニフェストをインポートする。
リゾルバは次回コンパイル時に `sensors_applicable` を populate する。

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
