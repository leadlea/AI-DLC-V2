---
name: aidlc-session-cost
description: >
  読み取り専用のセッションコストビュー。現在のワークフローの決定論的な集計
  ——所要時間、ステージ結果、メモリエントリ、センサー発火、捕捉した learnings
  ——を `aidlc-runtime.ts summary` のみから取得して表示する。ワークフロー状態を
  変更せず、監査イベントを発火せず、ファイルを書かない。
argument-hint: ""
user-invocable: true
classification: read-only
---

# AI-DLC セッションコスト

## 目的

現在のワークフローが何を消費したかを、チームに透明かつ決定論的に示す: どれだけの時間が経過したか、いくつのステージがゲートを通過したか、オーケストレーターが観測日誌にどれだけ書いたか、センサーが何回発火したか、いくつの learnings が捕捉されたか。

このスキルが表示するすべての数値は `bun .kiro/tools/aidlc-runtime.ts summary --json` ——`runtime-graph.json` に対する具体化されたイベントソース型ビュー——から来る。このスキルは **自分では一切カウントしない**。トークンを推定せず、成果物ツリーを歩かず、`audit.md` を読まない。数値がツールの出力に無ければ、このスキルはそれを発明しない。

## 分類

読み取り専用。このスキルはワークフローのステージポインタを決して進めず、監査イベントを決して発火せず、ファイルを決して書かない。ステージの途中を含め、ワークフローのどの時点で実行しても安全である。

## 手順

### Step 1: 集計を読む

実行する:

```bash
bun .kiro/tools/aidlc-runtime.ts summary --json
```

コマンドが非ゼロで終了した場合（`runtime-graph.json` がまだ無い——ワークフローがグラフをコンパイルしていない）、次を表示する:

```
No session data yet.

Session cost becomes available once a workflow has started and its
first stage transition has compiled runtime-graph.json. Run /aidlc to
begin, then re-run /aidlc-session-cost.
```

そして STOP する。

そうでなければ JSON を解析する。形は次のとおり:

```jsonc
{
  "workflow_id": "...",          // ISO timestamp of the live workflow
  "scope": "...",
  "started_at": "...",
  "duration_minutes": 40,         // null when nothing has completed yet
  "stages":   { "total": N, "approved": N, "failed": N, "pending": N },
  "by_phase": { "<phase>": { "total": N, "approved": N, "failed": N, "pending": N }, ... },
  "memory":   { "total": N, "interpretations": N, "deviations": N, "tradeoffs": N, "open_questions": N },
  "sensors":  { "total": N, "passed": N, "failed": N, "budget_override": N, "incomplete": N },
  "learnings":{ "from_orchestrator": N, "from_user_addition": N }
}
```

### Step 2: レポートを描画する

フィールドをそのまま表示する——いかなる値も再計算・丸め・再推定しない。`duration_minutes` が `null` のときは `in progress` を使う。

```
Session Cost
============

Workflow:   {workflow_id}
Scope:      {scope}
Duration:   {duration_minutes} min   (or "in progress")

Stages
  Total:      {stages.total}
  Approved:   {stages.approved}
  Failed:     {stages.failed}
  Pending:    {stages.pending}

By phase
  {phase}    {approved}/{total} approved[, {failed} failed][, {pending} pending]
  ...

Memory entries
  Total:            {memory.total}
  Interpretations:  {memory.interpretations}
  Deviations:       {memory.deviations}
  Trade-offs:       {memory.tradeoffs}
  Open questions:   {memory.open_questions}

Sensors
  Fired:            {sensors.total}
  Passed:           {sensors.passed}
  Failed:           {sensors.failed}
  Budget-override:  {sensors.budget_override}
  Incomplete:       {sensors.incomplete}

Learnings captured
  From orchestrator:    {learnings.from_orchestrator}
  From user additions:  {learnings.from_user_addition}
```

### Step 3: 助言メモを提示する（任意、散文のみ）

表の後に短い散文メモを加えてよい——例えば、多くのステージがまだ pending であること、センサーが頻繁に `incomplete` を発火していることを指摘するなど。1〜2文に留め、上記の数値のみに基づくこと。ツールが報告しなかった指標を発明しない。

> トークンに関する注記: このスキルは意図的にトークン推定を表示 **しない**。廃止されたファイルサイズ→トークンのヒューリスティックは、データを装った当て推量だった。実際のトークン会計が必要なら、ファイルサイズの近似ではなく、Claude Code セッションから読むこと。
