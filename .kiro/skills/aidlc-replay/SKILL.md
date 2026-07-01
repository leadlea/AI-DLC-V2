---
name: aidlc-replay
description: >
  その場にいなかったステークホルダー向けに、構造化されたセッションの物語を
  表示する。数値（ステージ数、フェーズ集計、所要時間）は
  `aidlc-runtime.ts summary` から、散文は監査証跡と成果物から来る。
  ターミナルにのみ描画する——ファイルを書かず、ワークフロー状態を変更せず、
  監査イベントを発火しない。
argument-hint: ""
user-invocable: true
classification: read-only
---

# AI-DLC セッションリプレイ

## 目的

ワークフローの監査証跡と成果物を、読める物語に変える: 何が、どの順序で、なぜ決定されたか。非同期レビュー向け、その場にいなかったステークホルダー向け、あるいはセッション後の記録として。生ログのダンプではない。

## 分類

読み取り専用。このスキルは物語をターミナルに描画し、**ファイルを書かない**。ワークフローのステージポインタを決して進めず、監査イベントを決して発火しない。

## カウントのルール

すべてのカウントと集計——ステージ数、フェーズ別の内訳、所要時間、approved/failed/pending の集計、捕捉した learnings——は、ファイルを目視するのではなくツールから来る:

```bash
bun .kiro/tools/aidlc-runtime.ts summary --json
```

物語の散文（何が起きたか、主要な決定、その理由）は、`audit.md` と成果物からあなたが統合する。骨格の数値はツールのものである。ツールが既に数値を報告しているとき、ステージや成果物を手でカウントしない。

## 手順

### Step 1: 集計を読む

`bun .kiro/tools/aidlc-runtime.ts summary --json` を実行する。

非ゼロで終了した場合（`runtime-graph.json` がまだ無い）、次を表示する:

```
No session data yet — start a workflow with /aidlc before running
/aidlc-replay.
```

そして STOP する。そうでなければ、解析した JSON を保持する。レポートのすべての数値でそのフィールドを引用する。

### Step 2: 物語の情報源を読む

- `aidlc-docs/audit.md` — 完全なイベント証跡（順序付けと各決定の背後にある理由のため）。
- `aidlc-docs/aidlc-state.md` — アクティブステージのカーソル。
- `aidlc-docs/<phase>/<stage>/` 配下の成果物 — 各ステージが何を生成したか。

これらは *散文* の情報源である。Step 1 の JSON が既にカウントを持っているとき、それらからカウントを導出しない。

### Step 3: リプレイを描画する

物語を次の形でターミナルに表示する（ファイルは書かない）:

```markdown
# Session Replay
**Workflow**: {summary.workflow_id}
**Scope**: {summary.scope}
**Duration**: {summary.duration_minutes} min   (or "in progress")
**Stages**: {summary.stages.approved} approved / {summary.stages.total} total

## Executive Summary
{3-5 sentences: what was built or decided, key choices, constraints, outcome}

## Timeline
{For each phase in summary.by_phase, in workflow order:}

### {Phase} Phase  —  {by_phase[phase].approved}/{by_phase[phase].total} stages approved

#### {Stage Name}
**What happened**: {1-2 sentences from the audit trail}
**Key decisions**: {bullets, with reasoning drawn from audit.md}
**Artefacts produced**: {list with one-line descriptions}

{...repeat per stage that executed...}

## Decisions Register Summary
{Table: decision | alternatives considered | chosen option | rationale}

## Learnings Captured
From orchestrator: {summary.learnings.from_orchestrator}
From user additions: {summary.learnings.from_user_addition}
{Then narrate the notable ones from the stage memory.md diaries.}

## What's Next
{Outstanding open threads from the last audit entries / open questions}
```

### Step 4: 調整を提案する

提案してよい: 「トーンを変えますか（より技術的に／より経営層向けに）、あるいはセクションを追加しますか？」——求められたらターミナルに再描画する。それでループしないこと。一度の提案で十分。ユーザーがリプレイの保存を望むなら、ここで書くのではなく `/aidlc-outcomes-pack`（ファイルを書くスキル）を案内する。
