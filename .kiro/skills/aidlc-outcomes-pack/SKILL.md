---
name: aidlc-outcomes-pack
description: >
  ワークフロー終了時に包括的な引き継ぎ文書を生成し、チームがワークフローを
  再実行せずにシステムを所有・運用・継続できるようにする。ステージ／フェーズ／
  learning のカウントは `aidlc-runtime.ts summary` から、散文は成果物から来る。
  OUTCOMES.md を書くが、ワークフロー状態を変更せず、監査イベントを発火しない。
argument-hint: ""
user-invocable: true
classification: read-only
---

# AI-DLC アウトカムパック

## 目的

ワークフローの終了時に、引き継ぎ文書を1つ生成し、提供したシステムを所有・運用・継続構築するためにチームが必要とするすべてを与える——文脈を取り戻すためにワークフローを再実行する必要なく。

## 分類

ワークフロー状態については読み取り専用。このスキルはステージポインタを決して進めず、監査イベントを決して発火しない。ただし1つのレポート成果物（ワークスペースルートの `OUTCOMES.md`）を **書く**——それがこのスキルの出力である。それ以外は何も書かない。

## カウントのルール

ステージ集計、フェーズ別ロールアップ、メモリエントリ数、捕捉した learnings は、成果物ツリーを目視するのではなくツールから来る:

```bash
bun .kiro/tools/aidlc-runtime.ts summary --json
```

セクションの *内容*（何が構築されたか、セットアップ手順、決定）は、成果物と提供コードからあなたが統合する。パックに現れるどの *カウント* も、ツールの出力に辿れなければならない。

## 手順

### Step 1: 集計を読む

`bun .kiro/tools/aidlc-runtime.ts summary --json` を実行する。

非ゼロで終了した場合（`runtime-graph.json` がまだ無い）、次を表示する:

```
No session data yet — an outcomes pack is generated at the close of a
workflow. Run /aidlc to completion first.
```

そして STOP する。そうでなければ、下記のカウントフィールドのために解析した JSON を保持する。

### Step 2: 内容の情報源を読む

- `aidlc-docs/<phase>/<stage>/` 配下のすべての成果物 — 要件、設計判断、NFR、インフラ。
- ワークスペースルートの提供済みアプリケーションコードとインフラコード。

### Step 3: OUTCOMES.md を書く

ワークスペースルートに `OUTCOMES.md` を書く（`aidlc-docs/` の中ではない）:

```markdown
# Outcomes Pack
**Scope**: {summary.scope}
**Stages delivered**: {summary.stages.approved} approved / {summary.stages.total} total
**Duration**: {summary.duration_minutes} min

## 1. What Was Built
- Project name and description (from requirements)
- Scope the workflow ran at
- Units of work delivered and what each contains
- Key architectural decisions and why (from design artefacts)
- Tech stack with version pins

## 2. Repository Structure
- Annotated directory tree of the delivered code
- What lives where and why

## 3. Setup Guide
- Prerequisites (runtimes, tools, cloud CLI versions)
- Local development setup, step by step
- Required environment variables
- How to run tests

## 4. Build and Deploy
- Build steps
- Full test-suite run
- Infrastructure deployment (from Build and Test artefacts)
- IaC deployment commands with expected outputs, if generated

## 5. Architecture Decisions
- Every significant decision made during the workflow
- Alternatives considered and why rejected
- Constraints that shaped the design (from rules and practices)

## 6. What to Commit vs Archive
| Artifact | Action | Destination |
|----------|--------|-------------|
| `decisions.md` (per stage) | Commit | `docs/decisions/` |
| Architecture summary (1 page) | Write + commit | `docs/architecture.md` |
| NFR summary table | Write + commit | `docs/nfr-summary.md` |
| `audit.md` | Archive — do NOT commit to app repo | Compliance archive |
| Stage question files | Discard | — |
| `aidlc-state.md` | Discard | — |
| Application / infrastructure code | Already committed | — |

## 7. Workflow Footprint
- Stages: {summary.stages.approved} approved, {summary.stages.failed} failed, {summary.stages.pending} pending
- Memory entries captured: {summary.memory.total}
  ({summary.memory.interpretations} interpretations, {summary.memory.deviations} deviations, {summary.memory.tradeoffs} trade-offs, {summary.memory.open_questions} open questions)
- Learnings captured: {summary.learnings.from_orchestrator} from orchestrator, {summary.learnings.from_user_addition} from user additions

## 8. Known Limitations and What to Tackle Next
- Scope items explicitly deferred during the workflow
  (cross-reference the {summary.memory.open_questions} open questions above)
- Technical debt identified but not resolved
- Recommended next steps
```

### Step 4: 確認する

短いサマリーを表示する: 書いたセクション、情報源不足でスキップしたセクション、推奨される追加。「セクションを追加または調整しますか？」を1回提案してよい——それでループしないこと。
