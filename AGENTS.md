# Project Name <!-- Replace with your project name -->

このプロジェクトは、構造化開発のために AI-DLC（AI-Driven Development Life Cycle）を、**Kiro IDE ハーネス** 上で実行して使う。ワークスペースのシェルは `.kiro/` に同梱される（セットアップコマンドなし）。作りたいものを記述すると、エンジンが最初のインテントを自動誕生させる。開始するには `/aidlc` に続けてスコープまたはプロジェクト記述を入力する。`/aidlc --doctor` でセットアップを検証、`/aidlc --version` でフレームワークのバージョンを表示、`/aidlc --stage <slug>` で特定ステージへジャンプ、`/aidlc --phase <name>` でフェーズへジャンプ、`/aidlc --depth <level>` で深度を上書き、`/aidlc --test-strategy <level>` でテスト量を上書きする。

## Prerequisites（前提）

- **Kiro CLI ≥ 2.6**: このインストールが依存するフック／スキル／エージェント機能（ブロッキング付き stop フック、preToolUse/postToolUse マッチャー、`.kiro/skills/` スラッシュコマンド、ワークスペースの `chat.defaultAgent`）は 2.x 系で出荷された。`kiro-cli --version` で確認する。
- **bun**: CLI ツールとフックスクリプト（状態管理、監査ログ、オーケストレーションエンジン）に必須。`curl -fsSL https://bun.sh/install | bash` でインストールする。`bun` は、ハーネスが起動する非対話シェルの PATH に載っていなければならない——これらは `~/.zshenv`（zsh）または `~/.bashrc`（bash）を読み、`~/.zshrc` は読まない。
- **Activation（有効化）**: このインストールは `.kiro/settings/cli.json` に `chat.defaultAgent: "aidlc"` を設定して出荷するので、このプロジェクトで素の `kiro-cli chat` を実行すると AI-DLC エージェントが使われ、`/aidlc` がそのまま動く。**注意: ワークスペースの既定は、あなたが設定したグローバル既定エージェントより優先される。** 自分の既定を使いたい場合は、その設定行を削除し、セッションを `kiro-cli chat --agent aidlc` で開始する。
- **Permissions（権限）**: `aidlc` エージェントは `bun .kiro/tools/*` のシェルコマンド（と読み取り専用ツール）だけを事前承認する。それ以外はすべて確認を求める。包括的なシェル信頼は無い。`--no-interactive` 実行では、確認を求めるはずのツールはハーネスが自動承認する——ゲート付きワークフローには対話セッションを優先する。
- **Locking（ロック）**: 監査ログのファイルロックは、システムの一時ディレクトリでの mkdir ベースのロックにより可搬に処理される（外部依存なし）。
- **Hook permissions（フックの権限）**: 全10フックは TypeScript（`.ts`）で `bun` 経由で走る。実行ビットは不要——macOS、Linux、ネイティブ Windows PowerShell で同一に動く。

## AI-DLC Structure（構成）

- **Skill**: `.kiro/skills/aidlc/` — オーケストレーター（`SKILL.md`）、ステージプロトコル、5つのフェーズディレクトリにまたがる32のステージファイル。
- **Session skills**（読み取り専用、ユーザー呼び出し可）: `.kiro/skills/aidlc-session-cost/`, `.kiro/skills/aidlc-replay/`, `.kiro/skills/aidlc-outcomes-pack/` — `/aidlc-session-cost`, `/aidlc-replay`, `/aidlc-outcomes-pack` と入力する。各々がすべてのカウントを `bun .kiro/tools/aidlc-runtime.ts summary --json` から取得する（LLM 側でカウントしない）。`read-only` に分類される: ワークフローのステージポインタを決して進めず、監査イベントを決して発火しない。`aidlc-session-cost` と `aidlc-replay` はターミナルにのみ出力する。`aidlc-outcomes-pack` だけがファイル（`OUTCOMES.md`）を書く。
- **Stage-runner skills**（ユーザー呼び出し可）: `.kiro/skills/aidlc-<stage>/` — 実行可能なステージごとに1つ、`/aidlc-<stage>` と入力する（例 `/aidlc-application-design`, `/aidlc-code-generation`）。各々がその単一ステージを、エンジンの `--single` モード（`aidlc-orchestrate next --stage <slug> --single`）で隔離実行し、**メインワークフローの `Current Stage` を決して進めない**——単一ステージ実行は設計上隔離されている（ツールはメインワークフローの前進を拒否する）。これらはオプトインのパッケージである: 同じステージはランナー無しでも `/aidlc --stage <slug> --single` で到達できる。ランナー一式は、コンパイル済みステージグラフから `bun .kiro/tools/aidlc-runner-gen.ts write` によって生成され、その `check` ドリフトガードで同期が保たれる。よってステージファイルを追加して再生成すればランナーが追加される。3つのブートストラップ **initialization** ステージはステージ単位のランナーを持たない（単独では意味を持たない）。初期化フェーズ全体は `/aidlc-init` としてパッケージされ、最初のインテントを鋳造してその状態を1ステップで構築する。（これはオプトインのパッケージである: エンジンは通常、作りたいものを記述した瞬間に最初のインテントを自動誕生させる——別個の初期化コマンドは不要。）
- **Agents**: `.kiro/agents/` — 11のドメイン専門家ペルソナ（product, design, delivery, architect, aws-platform, compliance, devsecops, developer, quality, pipeline-deploy, operations）。Kiro ではコンダクターは `agents/aidlc.json`。2つのサブエージェントステージ（2.1, 3.5）は Kiro の `subagent` ツール経由で `aidlc-developer-agent.json` / `aidlc-architect-agent.json` に委譲し、11のペルソナ `.md` ファイルはインラインで採用される。
- **Method/rules**: `aidlc/spaces/<space>/memory/` — ワークスペースルートで一度だけ記述され、各ハーネスがそのネイティブ include で読む階層ファイル（`.kiro/` へのコピーなし）: `org.md`（フレームワーク既定＋組織全体のガードレール）、`team.md`（このチームが確認した実践）、`project.md`（プロジェクト固有の特殊化）、加えて ideation, inception, construction, operation 向けの `phases/<phase>.md`（initialization はブートストラップ専用でルールファイルを持たない）。解決は厳密加算的な5層チェーン——`org → team → project → phase → stage`——であり、適用される全ルールが実行時に `rules_in_context` に現れる。矛盾（より狭いものがより広いポリシーに反する）は、learning がディスクに到達する前に §13 の learning admission チェックで拒否される。スキーマは `docs/reference/01-architecture.md` の §「Configuration layers」と `docs/reference/08-rule-system.md` を参照。
- **Sensors**: `.kiro/sensors/` — 決定論的な検証マニフェスト（助言的）。フレームワーク既定（`aidlc-required-sections.md`, `aidlc-upstream-coverage.md`, `aidlc-linter.md`, `aidlc-type-check.md`）とともに出荷される。フォークはカスタムの `aidlc-<id>.md` マニフェストを追加してよい。ステージはどのセンサーを発火させるかを frontmatter の `sensors: [<id>]` リストで宣言する——これはコンパイル時に解決される pull インポートである。PostToolUse フックは、ステージグラフノードからコンパイル解決済みの `sensors_applicable` 配列を読む。
- **Knowledge**: `.kiro/knowledge/` — 方法論リファレンス。エージェントごとに `aidlc-<agent>-agent/` サブフォルダ配下、`aidlc-shared/` がエージェント横断の資料を保持する。フレームワークとともに出荷される。
- **Team Knowledge**: `aidlc/knowledge/`（すなわち `aidlc/spaces/<space>/knowledge/`）— ユーザー管理のチーム／ドメイン知識で、`memory/`/`codekb/`/`intents/` のスペースレベルの兄弟であり、スペース内のすべてのインテントにまたがって蓄積される。自由形式でブートストラップ時は空（固定のファイルセットも、シードされた README も無い）。エンジンは最初の `/aidlc` で空ディレクトリを ensure-exists する。エージェントは、チームが作成していれば `aidlc/knowledge/aidlc-shared/`（全エージェント）と `aidlc/knowledge/<agent>/`（そのエージェント）を読む。
- **Tools**: `.kiro/tools/` — 決定論的な CLI ツール（TypeScript、bun 経由で実行）。全フレームワークファイルは `aidlc-*.ts` プレフィックス。状態管理、監査発行、オーケストレーションエンジン（`next`/`report` サブコマンドを持つ `aidlc-orchestrate.ts`）、グラフコンパイル、ランナー生成、センサー発火、§13 learnings ゲート（`aidlc-learnings.ts`）、スウォーム収束レフェリー（`aidlc-swarm.ts`）をカバーする。
- **Hooks**: `.kiro/hooks/` — 監査発行、セッションライフサイクル、状態同期、状態検証、サブエージェント追跡、ステータスライン描画のためのフレームワークフック。全フレームワークファイルは `aidlc-*.ts` プレフィックス。
## Conventions（規約）

- すべての成果物は、アクティブなインテントのレコードディレクトリ——`aidlc/spaces/<space>/intents/<slug>-<id8>/`（略記 `<record>/`）——中立な `aidlc/` ワークスペースの屋根の下に置かれる。アプリケーションコードはワークスペースルート（または兄弟リポジトリ）へ。単一チームのユーザーは `spaces/default/` のみを目にする。
- 各ステージは `<record>/<phase>/<stage>/memory.md` に観測日誌を保つ。ステージ開始時にテンプレートから自動作成され、オーケストレーターが維持する——手編集しない。
- 絵文字は skill/stage ファイルの定義どおりに使う——正確に再現する。
- Mermaid 図の構文は書く前に検証する。テキストフォールバックを含める。
- 生成した全コンテンツについて文字エスケープの問題を検証する。

## Documentation（ドキュメント）

完全なドキュメントは `docs/guide/`（ユーザーガイド）、`docs/harness-engineering/`（ハーネスエンジニアガイド）、`docs/reference/`（開発者リファレンス）を参照。`docs/README.md` から始める。Kiro 固有のガイド（インストール、差分、ライブジャーニーテスト）は `docs/guide/harnesses/kiro-cli.md`。
## What's different on this harness（このハーネスでの差分）

これはすべてのハーネスに出荷されるのと同じ AI-DLC コア——1つの決定論的エンジン、ステートマシン、監査証跡、ステージ集合——を Kiro CLI 上に描画したものである。Kiro では:

- 承認ゲートと質問は **番号付き散文選択肢** として描画される（構造化質問ウィジェットは無い）。`[Answer]:` タグを持つ質問 FILE が正本のまま。
- **ステータスラインは無く**、**ウェルカムメッセージも無い**。`/aidlc --status` とゲートでの進捗行を使う。
- Construction のスウォームは **subagent ファンアウトのみ** で走る（`AIDLC_USE_SWARM=1` は声高な no-op）。
- セッション終了とコンパクション前の監査イベント（`SESSION_ENDED`, `SESSION_COMPACTED`）は発火されない——Kiro にはそれらの瞬間のフックが無い。
- **MCP サーバー**: 何も出荷されず、Kiro の MCP 設定機構もここでは構成されていない（Claude ディストリビューションは5つ出荷する。Kiro は今日ゼロ）。
- ワークフローの `aidlc/` ワークスペースツリーはハーネス中立である: プロジェクトは Claude Code と Kiro IDE のインストール間を移動できる（サポートされるが未テスト——これを行う場合は、フレームワークのパッケージングを通じて `.claude/` と `.kiro/` の両方を同期させておく）。

## Session Resumption（セッションの再開）

起動時、アクティブなインテント（`aidlc/spaces/<space>/intents/active-intent` カーソル）を解決し、その `<record>/aidlc-state.md` を確認する。見つかれば、先行コンテキストを読み込み、最後のチェックポイントからの再開を提案する。（まっさらなワークスペースにはまだインテントが無い——エンジンが最初の `/aidlc` で最初の1つを自動誕生させる。）
## Git Integration（Git 連携）

`aidlc/` ワークスペースツリーをコミットする——レコード（状態、`<record>/audit/` 配下のクローンごとの監査シャード、`intents.json`）、memory、codekb、knowledge はすべてバージョン管理される。同梱の `.gitignore` は、ユーザーごとのカーソルとマシンローカルの runtime を除外する（これらはクローンごと、または機微データを含みうる）:
- `aidlc/active-space` と `aidlc/spaces/*/intents/active-intent`（ユーザーごとのカーソル）
- `aidlc/.aidlc-clone-id`（クローンごとの監査シャードトークン）と `aidlc/.aidlc-sessions/`
- `aidlc/spaces/*/intents/*/runtime-graph.json`（相対パス glob により Bolt ごとの worktree 断片もカバーする）
- `aidlc/spaces/*/intents/*/.aidlc-*`（recovery, hooks-health, sensors のスクラッチ）
