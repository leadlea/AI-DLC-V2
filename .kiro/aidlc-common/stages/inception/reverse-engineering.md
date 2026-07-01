---
slug: reverse-engineering
phase: inception
execution: CONDITIONAL
condition: プロジェクトが brownfield の場合に実行する。鮮度維持のため常に再実行する。greenfield プロジェクトの場合はスキップする。
lead_agent: aidlc-developer-agent
support_agents:
  - aidlc-architect-agent
mode: subagent
produces:
  - business-overview
  - architecture
  - code-structure
  - api-documentation
  - component-inventory
  - technology-stack
  - dependencies
  - code-quality-assessment
  - reverse-engineering-timestamp
consumes: []
requires_stage:
  - state-init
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
  - security-patch
  - workshop
inputs: <record>/aidlc-state.md
outputs: "aidlc/spaces/<active-space>/codekb/<repo>/ (9 artifacts: business-overview.md, architecture.md, code-structure.md, api-documentation.md, component-inventory.md, technology-stack.md, dependencies.md, code-quality-assessment.md, reverse-engineering-timestamp.md)"
---

# Reverse Engineering（リバースエンジニアリング）

必須: 承認ゲート、質問フォーマット、完了メッセージについては stage-protocol.md に従うこと。

## 手順

### Step 1: 条件の確認

`<record>/aidlc-state.md` を読み、次を確認する:
- プロジェクト種別が brownfield であること

プロジェクトが brownfield でない場合、このステージをスキップし、aidlc-state.md にスキップ理由を記録する。

#### インテントの repo セットの解決（マルチリポジトリ）

このステージは、インテントが触れる**リポジトリごとに**実行する。スキャン前に、インテントのレジストリ行から repo セットを解決する:

1. アクティブなインテントの `repos` 配列を `aidlc/spaces/<active-space>/intents/intents.json`（`uuid`／`slug` がアクティブインテントと一致する行）から読む。これはインテント誕生時に捕捉された集合である（明示的な `--repos a,b` または兄弟ディレクトリの自動検出）。
2. **単一リポジトリ／未記録:** `repos` が存在しない、空、またはちょうど1エントリの場合、RE はその唯一のリポジトリに対して1回実行する——従来と同じフロー。（未記録の集合は、ワークスペースルート自体が単一リポジトリであることを意味する。）
3. **マルチリポジトリ:** `repos` に複数のエントリがある場合、Step 2〜3 を**リポジトリごとに1回**実行し、そのリポジトリの兄弟ディレクトリ（`<workspace>/<repo>/`）をスキャンして、その9つの成果物を `codekb-path --repo <repo>` が出力するディレクトリ（スペースレベルの `aidlc/spaces/<active-space>/codekb/<repo>/`。Step 3 参照）に書き込む。各リポジトリの codekb は独立しており、あるリポジトリのスキャンが別のリポジトリのスキャンをブロックしないため、リポジトリごとのスキャンは並列のサブエージェントとして実行してよい。

以下の手順で `<repo>` は現在スキャン中のリポジトリを指す。集合内の各リポジトリについて繰り返す。

### Step 2: 開発者によるコードスキャン

aidlc-developer-agent とともに Task ツールへ委譲する:
- subagent_type="aidlc-developer-agent"
- エージェントのペルソナと知識は自動的に読み込まれる。ペルソナを手動で注入してはならない。
- aidlc-state.md のワークスペース状態を文脈として含める

開発者は `<repo>` のコードベース（兄弟ディレクトリ `<workspace>/<repo>/`。単一リポジトリのインテントではこれがコードベース全体）を次の観点でスキャンする:
- すべてのパッケージ、モジュール、およびその目的
- ビルドシステム、設定、依存関係
- 外部および内部 API（エンドポイント、契約、メソッド）
- フレームワーク、ライブラリ、およびそのバージョン
- テストディレクトリ、テストフレームワーク、カバレッジ設定
- コード品質の指標（リンティング、CI/CD、ドキュメント）
- 技術的負債のシグナル

開発者は `templates/re-artifacts.md` の Developer Code Scan Template に従って、構造化されたスキャン結果を返す。

### Step 3: アーキテクトによる統合

aidlc-architect-agent とともに Task ツールへ委譲する:
- subagent_type="aidlc-architect-agent"
- エージェントのペルソナと知識は自動的に読み込まれる。ペルソナを手動で注入してはならない。
- 完全な開発者スキャン結果を文脈として渡す
- aidlc-state.md のワークスペース状態を含める

アーキテクトはスキャン結果を9つの成果物に統合する:
1. **business-overview.md** — ビジネスドメイン、目的、主要機能
2. **architecture.md** — システムアーキテクチャ、パターン、コンポーネント間の関係（Mermaid 図を含む）。コンポーネントをまたいでビジネストランザクションがどう実装されているかを描く Interaction Diagrams セクションを必ず含めること（シーケンス図またはフロー図）。
3. **code-structure.md** — パッケージ／モジュールの構成、ファイル分類、コードパターン
4. **api-documentation.md** — 外部および内部の API 面、エンドポイント、契約
5. **component-inventory.md** — 責務と依存関係を含む完全なコンポーネント一覧
6. **technology-stack.md** — 言語、フレームワーク、ライブラリとそのバージョン
7. **dependencies.md** — 外部依存、内部のパッケージ間依存
8. **code-quality-assessment.md** — テストカバレッジ、リンティング、CI/CD、ドキュメント品質、技術的負債
9. **reverse-engineering-timestamp.md** — リバースエンジニアリングを実施した日時を記録する（日付、可能であればコミットハッシュ、分析の範囲）。これはリポジトリごとの codekb ストアの鮮度／陳腐化マーカーである——陳腐化したタイムスタンプは再実行をトリガーする（`condition` frontmatter:「鮮度維持のため常に再実行する」を参照）。

**書き込み先ディレクトリはエンジンで解決すること。パスを自分で組み立ててはならない。**
読み取り専用ツールを実行する:

```
bun .kiro/tools/aidlc-utility.ts codekb-path --repo <repo>
```

（単一／未記録のリポジトリでは `--repo` を省略する——エンジンがリポジトリ名を解決する）。
これは1行だけを出力する: 正確なディレクトリ、例 `aidlc/spaces/<active-space>/codekb/<repo>/`。
9つの成果物すべてを、ツールが出力したディレクトリへそのまま書き込む——存在しなければ作成する。これは恒久的なリポジトリ単位のコード知識ベースであり、スペース内のすべてのインテントで共有されるスペースレベルのストアである。ツールが出力するパスの代わりに、インテントの slug、レコードディレクトリ、または手で組み立てたパスを決して使ってはならない。

### Step 4: 状態の更新

`<record>/aidlc-state.md` を更新する:
- Reverse Engineering を `[x]` completed にする
- current stage と next stage を更新する

### Step 5: 完了の提示と承認の要求

stage-protocol.md の完了テンプレートを使用する:
- 完了サマリーを伴うアナウンス
- 生成した9つの成果物の**リポジトリごとの**サマリー（マルチリポジトリのインテントでは、各リポジトリの `aidlc/spaces/<active-space>/codekb/<repo>/` 集合——Step 3 で `codekb-path --repo <repo>` が出力したディレクトリ——を列挙する）
- レビュー経路: 集合内の各リポジトリについて `aidlc/spaces/<active-space>/codekb/<repo>/`
- 選択肢付きの構造化された承認質問: Approve（Requirements Analysis へ進む）／ Request Changes

## Sensors

このステージの出力は `aidlc/spaces/<active-space>/codekb/<repo>/`（`codekb-path --repo <repo>` が解決するディレクトリ）配下のmarkdown成果物である。

インポートされたセンサーがそれらの出力を検査する:

- **`required-sections`** は、出力がレジストリ既定（H2見出し2個以上）を含むか検証する。失敗時: 見出し不足で `SENSOR_FAILED` が発火し、詳細が `<record>/.aidlc-sensors/<stage-slug>/required-sections-<iso>.md` に書き出される。
- **`upstream-coverage`** は、出力の散文がこのステージの `consumes:` frontmatter に宣言された各成果物を参照しているか検証する。このステージは上流成果物を宣言していない。センサーは実行されるが、既定では未参照入力ゼロと報告する。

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
