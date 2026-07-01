---
slug: build-and-test
phase: construction
execution: ALWAYS
condition: すべてのユニット単位のステージが完了した後に一度だけ必ず実行する。
lead_agent: aidlc-quality-agent
support_agents:
  - aidlc-devsecops-agent
mode: inline
produces:
  - build-instructions
  - unit-test-instructions
  - integration-test-instructions
  - performance-test-instructions
  - security-test-instructions
  - build-and-test-summary
  - build-test-results
consumes:
  - artifact: code-generation-plan
    required: true
  - artifact: code-summary
    required: true
requires_stage:
  - code-generation
sensors:
  - required-sections
  - upstream-coverage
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
inputs: ALL code generation outputs across all units
outputs: build-instructions.md, unit-test-instructions.md, integration-test-instructions.md, performance-test-instructions.md, security-test-instructions.md, build-and-test-summary.md, test-results.md (under this stage's record dir, engine-resolved)
---

# Build and Test（ビルドとテスト）

必須: 承認ゲート、質問フォーマット、完了メッセージについては stage-protocol.md に従うこと。

## 手順

### Step 1: ペルソナの読み込み

aidlc-quality-agent（主担当）のペルソナを `agents/aidlc-quality-agent.md` から、知識を `.kiro/knowledge/aidlc-quality-agent/` から読み込む。aidlc-devsecops-agent のペルソナを `agents/aidlc-devsecops-agent.md` から、知識を `.kiro/knowledge/aidlc-devsecops-agent/` から読み込む（セキュリティテストの入力用）。aidlc-quality-agent を主たる視点として適用し、aidlc-devsecops-agent がセキュリティテストの専門知識を提供する。

### Step 2: テスト要件の分析

全ユニットのコード生成出力を `<record>/construction/*/code-generation/code-summary.md` から読む。各ユニットのNFR要件（存在する場合）をレビューし、パフォーマンステストとセキュリティテストの必要性を特定する。必要なテスト種別をすべて棚卸しする。

### Step 3: ビルド手順の生成

`<record>/construction/build-and-test/build-instructions.md` を作成する:
- 依存関係のインストール手順
- 環境セットアップ（環境変数、設定ファイル、ローカルサービス）
- ビルドコマンド（コンパイル、バンドル、トランスパイル）
- ビルド検証手順
- 一般的なビルド問題のトラブルシューティング

### Step 4-8: テスト手順の生成（テスト戦略に応じて）

`aidlc-state.md` → `**Test Strategy**` からアクティブなテスト戦略を参照する（stage-protocol.md §8 "Test Strategy" を参照）。戦略レベルに基づいてテスト手順ファイルを生成する:

**Minimal 戦略** — 次のみを生成する:
- `unit-test-instructions.md`: 要件駆動のユニットテスト（要件ごとに1テスト、コンポーネントごとにハッピーパスを最低限）。合計でおよそ5〜15テスト。その他のテスト種別はすべてスキップする。

**Standard 戦略** — 次を生成する:
- `unit-test-instructions.md`: コンポーネントごとに5〜8テスト、主要な振る舞いをカバー
- `integration-test-instructions.md`: 主要な境界テスト、ユニット間の相互作用

**Comprehensive 戦略** — 該当するものをすべて生成する:
- `unit-test-instructions.md`: コンポーネントごとに10〜15テスト、網羅的なカバレッジ
- `integration-test-instructions.md`: ユニット間の相互作用、外部依存の扱い
- `performance-test-instructions.md`（NFRパフォーマンス要件が存在する場合）: 負荷テスト、ベンチマーク、リグレッション検出
- `security-test-instructions.md`（NFRセキュリティ要件が存在する場合）: SAST/DAST、認証テスト、インジェクションテスト
- 該当する追加種別（契約テスト、E2E、アクセシビリティ）— 個別に命名したファイルを作成する

すべてのファイルは `<record>/construction/build-and-test/` に置く。

各手順ファイルには次を含めること:
- テストフレームワークのセットアップと設定
- テストの実行方法（コマンド、フラグ、フィルタ）
- 戦略レベルに見合った期待カバレッジ目標
- テストデータの管理と環境セットアップ

これらは緩やかなガイドラインである——文脈が求めれば、LLMはどの戦略レベルでも追加のテスト種別を生成してよい（例: Minimal の security-patch でもセキュリティテスト手順が妥当な場合がある）。

### Step 9: ビルドとテストのサマリー生成

`<record>/construction/build-and-test/build-and-test-summary.md` を作成する:
- 全体のビルド状況と前提条件
- テスト種別の一覧（どのテスト種別を生成したか）
- ユニットごとのカバレッジ期待値
- 準備状況の評価（ビルド可能、テスト可能、デプロイ可能）
- 既知の制約や未対応事項

### Step 10: ビルドとテストの実行

手順ファイルに記載したビルドコマンドとテストコマンドの実行を試みる:

1. **Build**: `build-instructions.md` のビルドコマンドを Bash で実行する。出力を取得する。
2. **Unit tests**: `unit-test-instructions.md` のユニットテストコマンドを Bash で実行する。pass/fail の件数を取得する。
3. **Integration tests**（該当する場合）: 統合テストコマンドを実行する。結果を取得する。
4. **Report results**: `<record>/construction/build-and-test/test-results.md` を作成または更新し、次を記録する:
   - ビルド状況（成功／失敗＋出力）
   - テスト結果（合計、成功、失敗、スキップ）
   - 失敗の詳細（テスト名、アサーション、スタックトレース）
   - カバレッジレポート（テストフレームワークが対応している場合）

**失敗時**: ビルドまたはテストが失敗した場合、原因の診断と修正を試みる:
- エラー出力を読む
- 失敗しているコードを特定する
- 修正を適用する
- 失敗したステップを再実行する
- 2回試みても修正できない場合は、test-results.md に失敗を記録し、承認ゲートでその問題をユーザーに提示する

**成功時**: ビルドとテストのサマリーを実際の結果で更新する（手順だけでなく）。

### Step 11: 状態の更新

`<record>/aidlc-state.md` を更新する: Build and Test を `[x]` completed にし、"Current Status" を更新する。CONSTRUCTION フェーズを完了にする。

### Step 12: 完了

完了メッセージと承認ゲートを提示する:

```
# :hammer: Build and Test Complete
```

生成したすべてのテスト手順セットのサマリーと準備状況の評価、その後:

```
**Review:** `<record>/construction/build-and-test/`
```

承認ゲート: 厳密に2択（Approve / Request Changes）。

## Sensors

このステージは `<record>/construction/build-and-test/` 配下にテスト手順のmarkdownファイルを生成し、実行の一部としてプロジェクトのビルドコマンドとテストコマンドを実行する。手順の成果物はmarkdown形状センサーが検査するエージェント作成の出力であり、ビルド自体は終了コードと結果レポートを発する。

インポートされたセンサーがそれらの出力を検査する:

- **`required-sections`** は、各手順ファイルがレジストリ既定（H2見出し2個以上）を含むか検証する。
- **`upstream-coverage`** は、散文がこのステージの consume する上流成果物（`code-generation-plan`、`code-summary`）を参照しているか検証する。
- **`type-check`** は、テスト生成の一環で触れた TypeScript/TSX コードに対して実行される（`**/*.{ts,tsx}` にマッチ）。

`linter` は意図的にインポートしていない。正規のリントはこのステージが駆動するビルドパイプラインの一部として実行される——フレームワークセンサーを二重に発火させると、同じファイルに対して冗長な指摘が生じる。ビルド自体の終了コードが要となるシグナルである。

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
