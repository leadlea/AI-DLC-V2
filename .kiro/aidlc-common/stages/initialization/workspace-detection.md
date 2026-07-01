---
slug: workspace-detection
phase: initialization
execution: ALWAYS
condition: ワークスペースをスキャンし分類する——自動で先へ進む（承認ゲートなし）。
lead_agent: orchestrator
support_agents: []
mode: inline
produces: []
consumes: []
requires_stage:
  - workspace-scaffold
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
inputs: none (scans filesystem)
outputs: workspace classification (greenfield/brownfield), technology stack detection
---

# Workspace Detection（ワークスペース検出）

`aidlc-utility init` の内部で決定論的に実行される。以下の Step 3 の検出ルールが、スキャナの分類ロジックの正典（source of truth）である。

必須: 状態トラッキングと監査ログについては stage-protocol.md に従うこと。

## 手順

### Step 1: 状態の更新

1. `<record>/aidlc-state.md` を更新する: `Current Stage` を `detecting workspace` に設定する
2. workspace-detection を `[-]` in progress にする

### Step 2: ワークスペースのスキャン

スキャナはプロジェクトディレクトリを1階層分と、既知のソースディレクトリ（`src/`、`app/`、`lib/`、`pages/`、`components/`、`tests/`）を走査する。ハーネスディレクトリ（`.claude/`、`.kiro/`、`.codex/`）、`aidlc/`、`node_modules/`、`.git/`、`dist/`、`build/`、`.next/`、`target/`、`vendor/` は除外する。

スキャンシグナル:
- ディレクトリ構造（トップレベルと主要なサブディレクトリ）
- 設定ファイル（package.json、pom.xml、build.gradle、Cargo.toml、pyproject.toml など）
- ビルドシステムファイル（Makefile、Dockerfile、docker-compose、CI/CD 設定）
- パッケージ／依存ファイル（lockファイル、vendor ディレクトリ）
- ソースコードディレクトリとその言語
- テストインフラ（テストディレクトリ、テスト設定ファイル、カバレッジ設定）
- ドキュメント（README、docs/、wiki/）

**分析から除外する**（アプリケーションコードではなくフレームワークの足場）:
- ハーネスディレクトリ（`.claude/`、`.kiro/`、`.codex/`）— AI-DLC のフレームワークファイル（skills、agents、hooks、tools、knowledge）
- `aidlc/` — AI-DLC ワークスペースルート（`aidlc/spaces/<space>/...` のスペースツリー）
- `node_modules/`、`.git/`

### Step 3: プロジェクトタイプの検出

スキャナのエビデンスに基づいて分類する:

**Brownfield** — 次のいずれかの指標が存在する:
- ソースコードファイルが存在する（`.js`、`.ts`、`.jsx`、`.tsx`、`.py`、`.java`、`.go`、`.rs`、`.rb`、`.cs`、`.cpp`、`.c`、`.kt`、`.swift`、`.php`）
- アプリケーションフレームワークの設定を検出（next.config、vite.config、angular.json など）
- アプリケーションの依存を持つパッケージマニフェスト（非devの依存を含む package.json、requirements.txt、Cargo.toml、go.mod、pom.xml など）
- アプリケーションのソースディレクトリが存在する（src/、app/、lib/、pages/、components/）

**Greenfield** — 次のすべてが真である必要がある:
- 認識される言語のソースコードファイルが一切ない
- アプリケーションフレームワークの設定がない
- パッケージマニフェストが無い、または足場／dev ツールのみのマニフェスト
- アプリケーションのソースディレクトリがない

プロジェクトを brownfield にしないもの: README、.gitignore、LICENSE、エディタ設定、空ディレクトリ、アプリケーションコードを伴わない CI/CD のボイラープレート、ハーネスディレクトリ（`.claude/`、`.kiro/`、`.codex/`、AI-DLC フレームワーク）、`aidlc/` ディレクトリ（AI-DLC ワークスペース成果物）。

### Step 4: 分類の検証

決定論的なスキャナは Step 3 のルールを直接適用する——通常の運用ではオーバーライド経路は不要である。分類が誤っているとユーザーが考える場合（例: greenfield として扱いたい `create-next-app` の足場）、`<record>/aidlc-state.md` を手で編集するか、後始末をしてから `/aidlc --init --force` で再実行できる。

### Step 5: 技術スタックの特定

スキャン結果から次を特定する:
- **Languages**: 検出された主要言語と副次言語
- **Frameworks**: Webフレームワーク、ライブラリ、UIツールキット
- **Build Systems**: ビルドツール、タスクランナー、パッケージマネージャ
- **Test Infrastructure**: テストフレームワーク、カバレッジツール、テストランナー

### Step 6: 状態と監査の更新

1. `<record>/aidlc-state.md` で workspace-detection を `[x]` completed にする
2. Workspace State セクションを検出した言語、フレームワーク、ビルドシステムで更新する
3. `<record>/audit/<host>-<clone>.md` に WORKSPACE_SCANNED イベントを、スキャン結果と分類とともに追記する

### Step 7: 自動で先へ進む

このステージには承認ゲートが無い——次のステージ（state-init）へ自動で進む。

## Sensors

このステージは `aidlc-utility init` の内部でワークスペーススキャナを実行する。
エージェントが著した markdown ではなく分類状態を発行する——
したがって frontmatter の `sensors:` リストは空である。

このステージをカスタマイズして発見レポートを書くようにするフォークは、
`required-sections` と `upstream-coverage` を `sensors:` 経由でインポートできる。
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
