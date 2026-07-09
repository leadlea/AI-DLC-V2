# AI-DLC — 1つのコア、多数のハーネス

> 原典: awslabs/aidlc-workflows（v2 ブランチ）README トップページの日本語訳。
> 方針: 散文は日本語化。機械トークン（コマンド・パス・スラッグ・enum・バッジ等）は英語のまま凍結。
> 位置づけ: 現行の AGENTS.md（Kiro ハーネス特化ドキュメント）の「1つ前」にあたるイントロダクション。

> [!WARNING]
> **GA プレビュー — 活発に開発中。** AI-DLC Workflows 2.0 は GA プレビューリリースである。インターフェース、ステージ定義、エージェント構成、インストールモデルはまだ進化の途上にあり、リリース間で破壊的変更が入りうる。粗削りな箇所があることを前提に、依存するものには既知の正常バージョンを固定（pin）し、生成物は行動に移す前にすべてレビューすること。何が出荷済みで、進行中で、計画中かは [roadmap](https://awslabs.github.io/aidlc-workflows/roadmap.html) を参照。
> **本番利用では、安定版の [`main`](https://github.com/awslabs/aidlc-workflows/tree/main) ブランチに留まること。**

**AI-DLC メソドロジー**（AI-Driven Development Life Cycle）のネイティブ実装であり、**1つの信頼できる情報源（source of truth）から多数のハーネス上で動く** — 現時点で Claude Code、Kiro IDE、Kiro CLI、Codex CLI、そして移植可能なあらゆるハーネスに対応する。11 のドメイン専門エージェントが 32 ステージのワークフローを進め、すべてのゲートをあなたが承認する形で、ソフトウェア開発ライフサイクル全体を、あなたの使うハーネス上で実行できる。

メソドロジーは、ハーネス中立な `core/` に一度だけ存在する。各ハーネスは、そのハーネス上でどう見えるかを決める薄い表層（surface）を追加するだけである。よってメソドロジーは一箇所で編集し、すべてのハーネス配布物はそこから生成される — どのハーネスも特別扱いされない。（各部品がどう組み合わさるかは [Repository layout](#repository-layout) を参照。）

![version](https://img.shields.io/badge/version-2.3.0-blue)
![license](https://img.shields.io/badge/license-MIT--0-green)
![Kiro IDE](https://img.shields.io/badge/harness-Kiro%20IDE-orange)
![Kiro CLI](https://img.shields.io/badge/harness-Kiro%20CLI-orange)
![Claude Code](https://img.shields.io/badge/harness-Claude%20Code-orange)
![Codex CLI](https://img.shields.io/badge/harness-Codex%20CLI-orange)

> [!NOTE]
> この実装は、[AI-DLC Workflows 2.0 Specification](https://github.com/awslabs/aidlc-workflows/blob/v2/assets/AI-DLC-Workflows-2.0-Specification.pdf) ホワイトペーパーで規定された自律的ソフトウェア開発のビジョン、コア原則、アーキテクチャを、複数の CLI ハーネスにまたがり単一のソースからネイティブに具現化したものである。活発に開発中（pre-1.0）であり、レイアウト・スキルセット・インストールモデルはまだ進化中のため、リリース間で破壊的変更が起きうる。

> [!IMPORTANT]
> 生成 AI は誤りを犯しうる。選択した AI モデルおよびエージェント型コーディングアシスタントが生成する出力とコストは、すべてレビューすることを検討すべきである。[AWS Responsible AI Policy](https://aws.amazon.com/ai/responsible-ai/policy/) を参照。

AI-DLC についてさらに学ぶには、この [ブログ記事](https://aws.amazon.com/blogs/devops/ai-driven-development-life-cycle/) と、そこで参照される [Method Definition Paper](https://prod.d13rzhkk8cj2z0.amplifyapp.com/) を読むこと。

## なぜ AI-DLC か（Why AI-DLC）

その場しのぎの AI コーディングは、プロジェクトが本気になるまでは機能する。だがそこから、コンテキストがプロンプト間でずれていき、ある決定の背後にあった理由が記録されず、モデルがあなたの頼んでいないことを静かに実行してしまう。AI-DLC は作業に構造を与える。各ステージには明確なオーナーがおり、すべての決定は次に進む前に承認ゲートを通り、この実装はあなたの是正（correction）から学んだことを記録して同じ過ちを繰り返さなくなる。使い捨ての概念実証（PoC）も、規制の厳しいエンタープライズ展開も、同じエンジンが動かす — 違いは、より多くのステージを、より深く実行するかどうかだけである。

## 主な機能（Key Features）

- **[5 フェーズ・32 ステージ](docs/guide/04-phases-and-stages.md)** — Initialization、Ideation、Inception、Construction、Operation
- **[11 のドメイン専門エージェント](docs/guide/06-agents.md)** — product, design, delivery, architect, aws-platform, compliance, devsecops, developer, quality, pipeline-deploy, operations
- **[9 つの適応スコープ](docs/guide/05-scopes-and-depth.md)**（enterprise から workshop まで）— フリーフォームのインテントから自動検出。加えて、タスク・スキャンレポート・実行中ワークフローから最適化されたステージ計画を提案する **[adaptive composer](docs/guide/05-scopes-and-depth.md#the-adaptive-composer)**（`/aidlc compose`）
- **[3 段階の深度（depth）](docs/guide/05-scopes-and-depth.md#the-3-depth-levels)**（Minimal / Standard / Comprehensive）— ステージごとの成果物の詳細度を制御
- **[3 段階のテスト戦略（test strategy）](docs/guide/05-scopes-and-depth.md#the-3-test-strategy-levels)**（Minimal / Standard / Comprehensive）— 深度から独立し、柔軟なテストカバレッジを実現
- **[CLI ユーティリティ](docs/guide/12-cli-commands.md)** — 任意のステージ／フェーズへジャンプ、状況確認、ワークフロー途中でのスコープ／深度／テスト戦略の変更
- **[全ステージでの承認ゲート](docs/guide/07-interaction-modes.md)** — すべての決定の主導権をあなたが保持する
- **[2 層のナレッジシステム](docs/guide/08-knowledge.md)** — メソドロジー知識はフレームワークに同梱、チーム知識はユーザー管理
- **[ルールと学習ループ](docs/guide/09-rules-and-the-learning-loop.md)** — 人間の是正が永続的な振る舞いのルールになる
- **[68 イベントの監査証跡](docs/guide/10-state-and-audit.md)** — エンタープライズのトレーサビリティ向けの構造化ロギング
- **[セッション再開](docs/guide/11-session-management.md)** — チェックポイントから継続、やり直し、ステージへのジャンプ、または新規開始

## メソドロジーと実装（Methodology and implementation）

**AI-DLC はメソドロジーである** — AI 駆動ソフトウェア開発への、構造化されゲートで区切られたアプローチであり、AWS によって定義されている（[References](#references) 配下の [ブログ記事](https://aws.amazon.com/blogs/devops/ai-driven-development-life-cycle/) と [method paper](https://prod.d13rzhkk8cj2z0.amplifyapp.com/) を参照）。**このリポジトリはその、ネイティブなマルチハーネス実装である** — メソドロジーを、ハーネス中立な `core/` からスキル・エージェント・フック・ツールとして描画し、Claude Code、Kiro IDE、Kiro CLI、Codex CLI、あるいは移植可能な任意のハーネスの内側でネイティブに動くようにしたものである。メソドロジーが *何を（what）* であり、各ハーネス配布物が1つのランタイムに対する *どのように（how）* であって、すべての配布物は同じソースから生成される。

## ハーネスを選ぶ（Pick your harness）

| ハーネス | インストール（プロジェクトにコピー） | 起動 | インストール＆利用ガイド |
| --- | --- | --- | --- |
| **Kiro IDE** | `dist/kiro-ide/.kiro/` + `dist/kiro-ide/aidlc/` → `<project>/`（+ `dist/kiro-ide/AGENTS.md`） | `/aidlc` | 下記 [Quick Start](#quick-start) + [Running AI-DLC on Kiro IDE](docs/guide/harnesses/kiro-ide.md) |
| **Kiro CLI**（≥ 2.6） | `dist/kiro/.kiro/` + `dist/kiro/aidlc/` → `<project>/`（+ `dist/kiro/AGENTS.md`） | `/aidlc` | 下記 [Quick Start](#quick-start) + [Running AI-DLC on Kiro CLI](docs/guide/harnesses/kiro-cli.md) |
| **Claude Code** | `dist/claude/.claude/` + `dist/claude/aidlc/` → `<project>/` | `/aidlc` | 下記 [Quick Start](#quick-start) + [Getting Started](docs/guide/01-getting-started.md) |
| **Codex CLI**（≥ 0.139.0） | `dist/codex/` → `<project>/`（`.codex/` + `.agents/` + `aidlc/` + `AGENTS.md`） | `$aidlc`（または `/skills` → aidlc） | 下記 [Quick Start](#quick-start) + [AI-DLC on Codex CLI](docs/guide/harnesses/codex-cli.md) |

決定論的エンジン — ステートマシン、監査ログ、並列エージェントを調整するレフェリー — は、どのハーネスでもバイト単位で同一である。異なるのはシェル（表層）だけだ。[Quick Start](#quick-start) の各セクションが 1 つのハーネスをエンドツーエンドでインストールし、上表のガイドが前提条件と差分をより深く掘り下げる。

> [!NOTE]
> Kiro 上（IDE / CLI）の AI-DLC は **Claude Opus 4.8** で最も良く動作し、これには **有料の Kiro プラン** が必要である。より弱いモデルでは、コンダクターが任意のステージステップ（レビュアーパス、learnings 儀式）を省略したり、承認ゲートを急いで通したりすることがある。

## 推奨モデル（Recommended Model）

このリリースは `Claude Opus 4.8` でより良く動作する。以前のモデルバージョン向けにも調整を進めている。

## クイックスタート（Quick Start）

### 前提条件（全ハーネス共通）

どのハーネスも同じ TypeScript フックと CLI ツールを **bun** 経由で実行するため、まず bun をインストールする — これがすべてに共通する唯一の必須要件である。

```bash
# macOS / Linux
curl -fsSL https://bun.sh/install | bash
```

```powershell
# Windows PowerShell
irm bun.sh/install.ps1 | iex
```

```batch
:: Windows Command Prompt (CMD) — bun は PowerShell インストーラーのみを同梱するため、CMD から呼び出す
powershell -c "irm bun.sh/install.ps1 | iex"
```

Windows では PowerShell か CMD の *どちらか一方* を使い、両方は使わない — プロンプトが PowerShell では `PS C:\`、CMD では `C:\`（`PS` なし）と表示される。すべてネイティブ Windows 上で動作し、WSL は不要である。Bash ツールを使うハーネスが Bash を見つけられるよう、[Git for Windows](https://git-scm.com/downloads/win) を推奨する。

> [!TIP]
> bun は *非対話* シェルが見る PATH に載っている必要がある。ハーネスがフックやツールを実行するのに使うのがそのシェルだからだ。これらのシェルは `~/.zshenv`（zsh）または `~/.bashrc`（bash）を読み、`~/.zshrc` は読まない — だが bun インストーラーは `~/.zshrc` に書き込む。よって、ターミナルでは `which bun` が通るのにハーネスが bun を見つけられない場合は、`BUN_INSTALL`／`PATH` の export を `~/.zshenv`（bash / Git Bash では `~/.bashrc`）にコピーすること。

どのハーネスも **AWS Bedrock** 上で動くため、初回実行の前に Bedrock をセットアップする — AWS アカウントでモデルアクセスを有効化し、ハーネスが有効な AWS 認証情報を参照できるようにする。各ハーネスの詳細は下記の各セクションにある。

### ハーネスをインストールする（Install a harness）

bun を整えたら、下記から自分のハーネスを選んで展開する — 各セクションがその CLI のインストール、プロジェクトのセットアップ、初回実行のエンドツーエンドまでを案内する。

<details>
<summary><b>Kiro IDE</b></summary>

**1. Kiro IDE をインストール** してサインインする。

**2. プロジェクトをセットアップ**

```bash
cp -r dist/kiro-ide/.kiro your-project/.kiro
cp -r dist/kiro-ide/aidlc your-project/aidlc        # ワークスペースシェル — .kiro/ の内側ではなく、その兄弟
cp dist/kiro-ide/AGENTS.md your-project/AGENTS.md   # 既にある場合はマージ
```

`aidlc/` シェルは、エンジンが読む構築済みの `aidlc/spaces/default/memory/` メソッドツリーを同梱する。これが無いと `/aidlc --doctor` の「workspace shell ready」チェックが失敗する。

`your-project/` を Kiro IDE で開く。インストールは `.kiro/settings/cli.json` を `chat.defaultAgent` = `aidlc` で同梱し、フレームワークフックを `.kiro/hooks/*.kiro.hook` ファイル（IDE のフック機構）として登録する。チャットパネルで `/aidlc --doctor` を実行して検証し、次に `/aidlc <description>` で開始する。

> [!NOTE]
> Kiro 上の AI-DLC は **Claude Opus 4.8** で最も良く動作し、これには **有料の Kiro プラン** が必要である。より弱いモデルでは、コンダクターが任意のステージステップ（レビュアーパス、learnings 儀式）を省略したり、承認ゲートを急いで通したりすることがある。

</details>

<details>
<summary><b>Kiro CLI</b></summary>

**1. Kiro CLI をインストール**（≥ 2.6）してログインする:

```bash
kiro-cli --version   # ≥ 2.6 を確認
kiro-cli login
```

**2. プロジェクトをセットアップ**

```bash
cp -r dist/kiro/.kiro your-project/.kiro
cp -r dist/kiro/aidlc your-project/aidlc       # ワークスペースシェル — .kiro/ の内側ではなく、その兄弟
cp dist/kiro/AGENTS.md your-project/AGENTS.md   # 既にある場合はマージ
cd your-project && kiro-cli chat
```

`aidlc/` シェルは、エンジンが読む構築済みの `aidlc/spaces/default/memory/` メソッドツリーを同梱する。これが無いと `/aidlc --doctor` の「workspace shell ready」チェックが失敗する。

インストールは `.kiro/settings/cli.json` を `chat.defaultAgent` = `aidlc` で同梱するため、`/aidlc` が既定で有効になる。セッション内で `/aidlc --doctor` を実行して検証し、次に `/aidlc <description>` で開始する。前提条件とハーネス差分の全容は [Kiro CLI ガイド](docs/guide/harnesses/kiro-cli.md) にある。

> [!NOTE]
> Kiro 上の AI-DLC は **Claude Opus 4.8** で最も良く動作し、これには **有料の Kiro プラン** が必要である。より弱いモデルでは、コンダクターが任意のステージステップ（レビュアーパス、learnings 儀式）を省略したり、承認ゲートを急いで通したりすることがある。

</details>

<details>
<summary><b>Claude Code</b></summary>

**1. Claude Code をインストール**

```bash
# macOS / Linux（ネイティブインストール — 推奨。自動更新される）
curl -fsSL https://claude.ai/install.sh | bash
```

```powershell
# Windows PowerShell
irm https://claude.ai/install.ps1 | iex
```

```batch
:: Windows Command Prompt (CMD)
curl -fsSL https://claude.ai/install.cmd -o install.cmd && install.cmd && del install.cmd
```

（`&&` が `The token '&&' is not a valid statement separator` と報告する場合は PowerShell にいる — 上の PowerShell ブロックを使う。）macOS で Homebrew を好むなら `brew install --cask claude-code`。`claude --version` で確認する。

**2. プロジェクトをセットアップ**

```bash
# 実装（エンジン + ワークスペースシェルの兄弟）をコピーしてから起動
cp -r dist/claude/.claude/ your-project/.claude/
cp -r dist/claude/aidlc/   your-project/aidlc/     # ワークスペースシェル — .claude/ の内側ではなく、その兄弟
cd your-project && claude
```

`aidlc/` シェルは、エンジンが読む構築済みの `aidlc/spaces/default/memory/` メソッドツリーを同梱する。これが無いと `/aidlc --doctor` の「workspace shell ready」チェックが失敗する。

その後、Claude Code セッションの内側で:

```
/aidlc --doctor                                          # セットアップを検証
/aidlc Build a task management API with user authentication   # ワークフローを開始
```

同梱の `.claude/settings.json` は **AWS Bedrock** 上で動く（`AWS_REGION=us-east-1`、Fable/Opus/Sonnet/Haiku を pin 済み）。初回実行の前に、AWS アカウントで Anthropic モデルアクセスを有効化し、AWS 認証情報を SDK の認証情報チェーンに載せておく — モデルアクセスフォーム、IAM ポリシー、認証情報の選択肢、リージョン変更方法は [Getting Started § AWS Bedrock Setup](docs/guide/01-getting-started.md#aws-bedrock-setup) を参照。前提条件の全表、PATH のトラブルシューティング、Bedrock 設定は [Getting Started](docs/guide/01-getting-started.md) にある。

</details>

<details>
<summary><b>Codex CLI</b></summary>

**1. Codex CLI をインストール**（≥ 0.139.0 — それより前のリリースはフックペイロードで実際のエージェントロールを露出しない）:

```bash
codex --version   # ≥ 0.139.0 を確認
```

同梱の `config.toml` は **Amazon Bedrock** 上で動く。bedrock プロバイダーブロックに AWS プロファイルとリージョンを設定する。

**2. プロジェクトをセットアップ**（プロジェクトは **git リポジトリ** でなければならない — Codex はその内側でのみプロジェクトの `.codex/hooks.json` を発見する）:

```bash
cp -r dist/codex/.codex/  your-project/.codex/
cp -r dist/codex/.agents/ your-project/.agents/
cp -r dist/codex/aidlc/   your-project/aidlc/      # ワークスペースシェル — .codex/ の内側ではなく、その兄弟
cp dist/codex/AGENTS.md   your-project/AGENTS.md   # または自分のものにマージ
```

`aidlc/` シェルは、エンジンが読む構築済みの `aidlc/spaces/default/memory/` メソッドツリーを同梱する。これが無いと `$aidlc --doctor` の「workspace shell ready」チェックが失敗する。

コピー後、初回ワークフローの前に、同梱の `AGENTS.md` にある `.gitignore` エントリを適用し、フック信頼を事前シードしてから検証する:

```bash
bun .codex/tools/aidlc-utility.ts doctor
```

オーケストレーターは `$aidlc`（または `/skills` → aidlc）にスコープまたは記述を続けて起動する。信頼ダイアログ、config マージ、サンドボックス／git の注意点の全容は [Codex ガイド](docs/guide/harnesses/codex-cli.md) にある。

</details>

## ドキュメント（Documentation）

3 つのガイド、読者ごとに 1 つ — 何を変えたいかで選ぶ:

| | 対象 | 扱う内容 |
|---|---|---|
| **[User Guide](docs/guide/00-introduction.md)** | AI-DLC を *使って* ソフトウェアを構築する | 入門、ワークフロー、スコープ、エージェント、インタラクションモード、トラブルシューティング |
| **[Harness Engineer Guide](docs/harness-engineering/00-overview.md)** | AI-DLC の *振る舞い方* を形づくる | ステージ、エージェント、スコープ、ルール、センサー、チーム知識 — コードではなく構成 |
| **[Developer Reference](docs/reference/00-overview.md)** | AI-DLC *自体* を変更する | アーキテクチャ、オーケストレーター、ステージプロトコル、フック、ステートマシン、テスト、コントリビュート |

## リポジトリ構成（Repository layout）

3 つのゾーン: AI-DLC が **何であるか**、各ハーネスがどう **話すか**、ユーザーが何を **コピーするか**。編集するのは最初の 2 つだけで、`bun scripts/package.ts` が 3 つ目を再生成する。

```text
aidlc-claude/
│  ─────────── 手書きソース — ここを編集する ───────────
├── core/                       # ハーネス中立な唯一の信頼できる情報源
│   ├── tools/                  #   25 個の aidlc-*.ts エンジンツール（+ data/scaffold/ テンプレート）
│   ├── aidlc-common/           #   ステージプロトコル + 32 ステージファイル + コンダクター
│   ├── agents/                 #   11 のドメイン専門ペルソナ
│   ├── knowledge/ memory/ scopes/ sensors/ hooks/
│   ├── skills/                 #   3 セッションスキル（session-cost, replay, outcomes-pack）
│   └── templates/              #   オンボーディングスケルトン → 各ハーネスの CLAUDE.md / AGENTS.md
│       # 散文は {{HARNESS_DIR}} トークンでハーネスディレクトリを表す — パッケージング時に置換
│
├── harness/                    # 薄いハーネス別の手書き表層 — 小さく、設計上ハーネスごとに分岐
│   ├── claude/                 #   manifest.ts · orchestrator skill · settings.json · onboarding fills
│   ├── kiro-ide/               #   manifest.ts · orchestrator · agent JSONs · .kiro.hook files · settings · onboarding fills
│   ├── kiro/                   #   manifest.ts · orchestrator · agent JSONs · settings · onboarding fills（CLI — agent-JSON フック）
│   └── codex/                  #   manifest.ts · emit.ts（Codex 専用の emission）· orchestrator · hooks adapter
│
├── plugins/                    # 任意・自己所有の AIDLC プラグイン — 新ステージ + 加算的な貢献の継ぎ目
│   └── test-pro/               #   参照フィクスチャ: .aidlc-plugin/plugin.json · stages/ · contributions/ · sensors/ · tools/ · tests/
│
├── scripts/
│   ├── package.ts              # ビルドのエントリ: core+harness を manifest 通りにコピー → graph compile →
│   │                           #   runner-gen → 各ツリーで emit()。--check = 全体のドリフトガード（CI）
│   └── manifest-types.ts       # 共有の manifest コントラクト
│
│  ─────────── 生成・コミット済み・ドリフト監視 — 決して手編集しない ───────────
├── dist/
│   ├── claude/.claude/                       # Claude Code ユーザーがコピーするもの
│   ├── kiro-ide/{AGENTS.md, .kiro/}          # Kiro IDE ユーザーがコピーするもの
│   ├── kiro/{AGENTS.md, .kiro/}              # Kiro CLI ユーザーがコピーするもの
│   ├── codex/{AGENTS.md, .agents/, .codex/}  # Codex CLI ユーザーがコピーするもの
│   └── plugins/<name>/{claude,codex,kiro,kiro-ide}/  # ハーネスごとに 1 つの実ホストプラグイン — dist/<harness>/ と並べてインストール
│
│  ─────────── サポート ───────────
├── tests/                      # 全 TypeScript のスイート（t*.test.ts）— AIDLC_SRC 経由で dist を解決
└── docs/                       # guide/ · harness-engineering/ · reference/
```

> `core/` が AI-DLC の **何であるか**。`harness/` が各ハーネスの **話し方**。`dist/` がユーザーの **コピーするもの**。編集するのは最初の 2 つだけで、`bun scripts/package.ts` が残りを再生成する。`dist/` への手編集は CI 失敗になる。

## ハーネスのビルド／再生成（Build / regenerate the harnesses）

メンテナーは `core/`（または `harness/<name>/` 表層）の手書きソースを編集し、コミット済みの `dist/<harness>/` ツリーを再生成する — **`dist/` は決して手編集しない**。ドリフトガードが CI を落とす。

```bash
bun scripts/package.ts            # core/ + harness/ から全 dist/<harness>/ を再生成
bun scripts/package.ts <name>     # 1 つのハーネスを再生成（例: claude, kiro-ide, codex）
bun scripts/package.ts --check    # バイト一致のドリフトガード（CI で実行）
```

新しいハーネスをまるごと追加する場合は [Porting to a New Harness](docs/harness-engineering/09-porting-to-a-new-harness.md) を参照。ビルドの正式なリファレンスは [Contributing Guide](docs/reference/11-contributing.md#development-workflow) にある。

## テスト（Testing）

```bash
bun tests/run-tests.ts               # 既定: smoke + unit + integration
bun tests/run-tests.ts --ci          # smoke + unit + integration
bun tests/run-tests.ts --release     # + e2e（フル受け入れ）
bash tests/run-tests.sh --ci         # POSIX 互換ラッパー
```

戦略の全容とテストレジストリは [Testing Reference](docs/reference/09-testing.md) を参照。

## トラブルシューティング（Troubleshooting）

初回実行の問題の多くは以下のいずれか。残りは各ハーネスガイドが扱う。

| 症状 | ハーネス | 対処 |
| --- | --- | --- |
| ターミナルでは `which bun` が通るのに、ハーネスが bun を見つけられない | 全て | bun が非対話 PATH に載っていない。`BUN_INSTALL`／`PATH` の export を `~/.zshenv`（zsh）または `~/.bashrc`（bash / Git Bash）にコピーする — [Quick Start](#quick-start) のヒント参照 |
| `/aidlc --doctor` が Codex CLI バージョン 0.139.0 未満を報告 | Codex | Codex CLI 0.139.0 以降にアップグレード。古いリリースはサブエージェントの帰属とハイフン付きエージェント TOML 解決を壊す |
| Bedrock 呼び出しが `AccessDenied` または model-not-found エラーで失敗 | Claude, Codex | AWS アカウントで、そのハーネスが設定するモデルへのアクセスを有効化し、有効な認証情報を SDK チェーンに載せる。`AWS_REGION` が有効化したリージョンであることを確認 |
| フックが一度も発火しない（監査行なし、ゲートなし） | Codex | フックを信頼する: `bun scripts/package.ts codex trust --project <dir>` を実行するか、TUI セッションを 1 度起動して "Trust all" を選ぶ。信頼されないフックは決して実行されない |
| 新しい `dist/` をコピーしてもスキルやルールが効かない | 全て | 新しいセッションを開始する — ハーネスはスキル・エージェント・ルールをセッション開始時に読み込む |

## コントリビュート（Contributing）

前提条件、ワークフロー、提出プロセスは [Contributing Guide](docs/reference/11-contributing.md) を参照。

## 参考文献（References）

- [AWS AI-DLC Blog Post](https://aws.amazon.com/blogs/devops/ai-driven-development-life-cycle/)
- [AI-DLC Method Definition Paper](https://prod.d13rzhkk8cj2z0.amplifyapp.com/)
- [AI-DLC Workflows 2.0 Specification](https://github.com/awslabs/aidlc-workflows/blob/v2/assets/AI-DLC-Workflows-2.0-Specification.pdf)（AWS Labs ホワイトペーパー）
