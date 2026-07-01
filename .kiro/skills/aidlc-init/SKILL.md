---
name: aidlc-init
description: >
  AI-DLC ワークフローを開始する——初期化フェーズ全体（インテントの鋳造、
  ワークスペース検出、状態の構築）をステージを打たずに1ステップで実行する。
  エンジンは通常、最初のインテントを自動誕生させる。これはその1手のオプトイン
  パッケージである。初期スコープを与えるには `--scope <name>` を渡す（既定は
  poc）、または作りたいもののフリーテキスト記述を渡す。
argument-hint: "[--scope <name>] [description]"
user-invocable: true
---

# AI-DLC — ワークフローの開始（最初のインテントを誕生させる）

新しい AI-DLC ワークフローを開始する。ワークスペースのシェルは `dist/` に同梱され（セットアップコマンドなし）、作りたいものを記述するとエンジンが最初のインテントを自動誕生させる——このスキルはその誕生の1手のオプトインパッケージである。初期化は単一ステージではなく **フェーズ** である——インテントを鋳造し、ワークスペースを検出し（新規開発／既存改修）、`aidlc-state.md` を一括で、1回の決定論的呼び出しで構築する。初期化ステージは単独では意味を持たないため、初期化ステージ単位の runner は存在しない。

## 手順

1. インテントを誕生させる（初期化フェーズを実行する）。ユーザーの `$ARGUMENTS` を解析する: 認識されたフラグ（`--scope <name>`/`--depth <level>`/`--test-strategy <level>`）はそのまま転送し、フリーテキストの記述は `--arguments "<text>"` で渡す（`intent-birth` は記述を位置引数ではなく `--arguments` フラグから読む——そのまま転送すると黙って落ちる）。さらに短い **`--label`** を導出する: 作るものの2〜3語のkebab-caseのエッセンス（`"I would like to build a simple calculator application"` → `--label "simple calc"`）。ラベルは読みやすい日付プレフィックス付きレコードディレクトリ名（`<YYMMDD>-simple-calc`）になる。完全な `--arguments` テキストは監査＋状態に別途保存される。記述が無いときだけ `--label` を省略する（その場合ツールはスコープトークンにフォールバックする）:

   ```bash
   bun .kiro/tools/aidlc-utility.ts intent-birth --scope <name> --arguments "<description>" --label "<2-3 word essence>"
   ```

   `--scope` は初期スコープを与える（既定は `poc`）。ユーザーが記述を与えなかったときは `--arguments` と `--label` を省略する。ツールの出力を表示して停止する。これはステージを進めない。続けるには後で `/aidlc` を実行する。
