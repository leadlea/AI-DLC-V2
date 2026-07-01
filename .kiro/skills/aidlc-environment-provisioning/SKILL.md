---
name: aidlc-environment-provisioning
description: >
  AI-DLC の `environment-provisioning` ステージ（operation フェーズ）を、メインの
  ワークフローを進めずに単独で実行する。`/aidlc --stage environment-provisioning --single`
  をパッケージ化したもの: エンジンが environment-provisioning とそのゲートに対する
  run-stage ディレクティブを1つ発行し、コンダクターがそれを実行し、その後
  単一ステージ実行が synthetic-id のペアをコミットして停止する。メイン
  ワークフローの Current Stage は決して触られない。
argument-hint: ""
user-invocable: true
---

# AI-DLC ステージランナー — environment-provisioning

`environment-provisioning` ステージを単独で実行する。これは `/aidlc --stage environment-provisioning --single` のオプトインパッケージである。同じステージは、このスキルなしでも常にそのフラグで到達できる。

## 手順

1. エンジンに単一ステージのディレクティブを要求する:

   ```bash
   bun .kiro/tools/aidlc-orchestrate.ts next --stage environment-provisioning --single
   ```

   エンジンは `environment-provisioning` に対する `run-stage` ディレクティブを1つ発行する（主担当エージェント、解決済みの consumes/produces パス、コンテキスト内のルールとセンサー、そして——この最初のディレクティブには——コンダクターペルソナを携える）。ディレクティブが述べるとおりに正確にステージを実行する。コンダクターペルソナを手動で読み込まないこと。エンジンが届ける。

2. ステージの作業が完了したら、単一ステージの記録をコミットする:

   ```bash
   bun .kiro/tools/aidlc-orchestrate.ts report --single --stage environment-provisioning --result completed
   ```

   これは synthetic な workflow id の下に STAGE_STARTED / STAGE_COMPLETED のペアを記録して停止する。メインワークフローの `Current Stage` には決して書かない——単一ステージ実行は設計上隔離されている（ツールはメインワークフローを進めることを拒否する）。
