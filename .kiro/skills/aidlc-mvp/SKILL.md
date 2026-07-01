---
name: aidlc-mvp
description: >
  mvp スコープを組み込んだ状態で AI-DLC ワークフローを実行する。スコープ検出は
  行わない。運用フェーズを省き、コアを出荷する。`/aidlc --scope mvp` を
  パッケージ化したもので、このスキルが無くても動作する。
argument-hint: "[description | --status | --stage <slug|#> | --phase <name|#>]"
user-invocable: true
---

# AI-DLC — mvp スコープ

**mvp** スコープを固定して AI-DLC エンジンを駆動する。これは `/aidlc`
オーケストレーターが実行するのと同じ決定論的な転送ループであり、最初の `next` に
`--scope mvp` を組み込むことでスコープ検出を省略する。ルーティングはすべて
エンジンが担う。コンダクター（指揮役）のペルソナは最初のディレクティブの
`conductor_persona` フィールドで渡される。実行全体を通してそのペルソナを引き受けること。

## ループ

1. `directive = bun .kiro/tools/aidlc-orchestrate.ts next --scope mvp $ARGUMENTS`
2. オーケストレーターと全く同じように `directive.kind` に従って動作する（run-stage / ask / print / error / done）。`aidlc-common/protocols/stage-protocol.md` を参照。
3. ディレクティブがステージを指定している場合は `bun .kiro/tools/aidlc-orchestrate.ts report --stage <directive.stage> --result <outcome> [--user-input "<text>"]` を実行する。ステージを伴わない report の往復のときのみ `--stage` を省略する。
4. `directive.kind == done` になるまでステップ1から繰り返す。

`--scope mvp` の後に `$ARGUMENTS` をそのまま渡す。エンジンが任意のフラグ
（`--status`、`--stage` など）を解析する。既存のワークフローでは状態ファイルの
`--scope` が常に優先されるため、開始済みのワークフローを再実行すると続きから再開する。
別のスコープで実行するには、代わりに `/aidlc --scope <other>` を使う。
