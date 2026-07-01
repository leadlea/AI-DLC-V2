# `aidlc-worktree info` — 出力スキーマ

`info` サブコマンドの固定スキーマと終了コードのコントラクト。オーケストレーターの halt-and-ask 散文（`SKILL.md` にある）は、この出力を読み取り、code-generation-failure の halt-and-ask 用に、構造化された質問プロンプト本文へ worktree のパスとブランチ名を差し込む。

このスキーマは、ツール（決定論的）と LLM（散文の生成）との間のコントラクトである。JSON の形状を将来変更する場合は、同じコミットでこのファイルを更新しなければならない。

## 使い方

```
bun .kiro/tools/aidlc-worktree.ts info --slug <kebab-slug>
```

slug は、Bolt 単位の各 worktree コマンド（`create`、`verify`、`merge`、`discard`）に通される kebab-case の Bolt 識別子である。`name → slug` の変換については `SKILL.md` の per-Bolt ループ「Slug derivation」段落を参照。

## 終了コード

| Exit | 意味 | stdout | stderr |
|------|---------|--------|--------|
| 0 | ヒット — JSON を出力 | JSON オブジェクト（下記参照） | （空） |
| 1 | ミス — slug に対する `WORKTREE_CREATED` が無い、またはブロックが不正 | （空） | 1 行のエラーメッセージ |

終了コードのコントラクトは `verify` のセマンティクスをミラーする: 非ゼロが halt シグナルである。オーケストレーターの散文は、任意の非ゼロ終了を「レンダリングする worktree が無い」とみなし、carve-out failure の形状（verify-failed または dev-rejection）へフォールバックする — ただし実際には、配線済みの呼び出し経路ではこれは到達不能である（Step 1 での code-generation 失敗は、Step 0 の時点で必ず監査に `WORKTREE_CREATED` を持つ）。

## JSON 出力形状（exit 0）

```json
{
  "slug": "onboarding-wizard",
  "path": "/Users/dev/project/.aidlc/worktrees/bolt-onboarding-wizard",
  "branch_name": "bolt-onboarding-wizard",
  "audit_timestamp": "2026-05-18T12:34:56Z",
  "merge_held": false
}
```

フィールドのセマンティクス:

- **`slug`** — 入力の `--slug` フラグをそのままエコーする。slug は素の kebab-case 識別子（例: `onboarding-wizard`）であり、`path` と `branch_name` の `bolt-` プレフィックスは `lib.ts:139` の `worktreePath()` と `aidlc-worktree create --slug <slug>` の呼び出しによって付加される。素の slug を生成した `name → slug` の変換については SKILL.md の per-Bolt ループ「Slug derivation」段落を参照。オーケストレーターはこのフィールドを、相関の確認に使い、別のものを選ぶためには使わない。
- **`path`** — `<projectDir>/.aidlc/worktrees/bolt-<slug>` にある Bolt 単位の worktree の絶対ファイルシステムパス。最新の一致する `WORKTREE_CREATED` の `**Worktree path**:` フィールドからパースされる。ユーザーは一時停止した Bolt を調べるためにここへ `cd` する。
- **`branch_name`** — worktree が乗っている git ブランチ名で `bolt-<slug>`。`**Branch name**:` からパースされる。source-of-truth の一貫性のため監査から引用される。
- **`audit_timestamp`** — 一致する `WORKTREE_CREATED` ブロックの ISO 8601 タイムスタンプ。オーケストレーターが鮮度を判断するのに有用。現在は AUQ プロンプトには表出されない。
- **`merge_held`** — `<path>/aidlc-docs/aidlc-state.md` にある Bolt 単位のフォークされた状態の `Merge-Held` フィールドを反映する boolean（`true` になるのはファイルが存在し、かつフィールドが `true` の場合のみ。不在は `false` に解決される）。オーケストレーターは再開時にこれを読み、`aidlc-bolt complete --merge --slug <slug>` のディスパッチが安全かどうかを判断する。held 状態は、複数失敗の halt-and-ask シーケンスが開く前に `aidlc-bolt hold-merge --slug <slug>` によってセットされ、すべての兄弟 AUQ が解決されると `aidlc-bolt release-merge --slug <slug>` によってクリアされる。

## most-recent のセマンティクス

`info` は slug に対する **最新** の `WORKTREE_CREATED` を返す — つまり監査ログ上の位置で最も新しいもの（`findLatestEvent` による末尾から先頭への走査）。ある slug が同一ワークフロー内で作成 → 破棄 → 再作成された場合、`info` が返すのは 2 回目の create のパスである。これはユーザーのメンタルモデル「slug X のライブな worktree」に一致する。

retry-then-fail のシナリオ（code-gen が失敗、ユーザーが Retry を選択、code-gen が再び失敗）は新しい `WORKTREE_CREATED` を作らない — Retry は SKILL.md の per-Bolt ループに従って既存の worktree を再実行する。したがって `info` の出力は retry 試行をまたいで安定である。`tests/worktree/t11-halt-and-ask-retry-correlation.sh` によって固定されている。

## Stderr エラーメッセージ

オーケストレーターが分岐に使える安定した 3 つのメッセージ（もっとも、終了コードで十分なため、これを使う必要はめったにない）:

```
error: no WORKTREE_CREATED audit entry for slug <slug> (audit log absent)
error: no WORKTREE_CREATED audit entry for slug <slug>
error: malformed WORKTREE_CREATED block at <timestamp> (missing Worktree path or Branch name field)
```

3 つ目（malformed-block）のケースは audit-of-intent の突き合わせ面である: doctor がフラグ立てと修復を扱い、`info` は単に推測を拒む。

## AUQ プロンプトのレンダリング — long-path フォールバック

オーケストレーターは `path` と `branch_name` を構造化された質問プロンプト本文へ差し込む。これはターミナルの全幅でレンダリングされ、優雅に折り返される（複数行の折り返しは macOS Claude Code でサポートされ、各リリース前に手動で検証済み）。

将来の面（Windows PowerShell、mosh、狭い tmux ペイン）が `question` 内の長いパスをクリップする場合、文書化されたフォールバックは、`bolt-<slug>` の末尾を保ちつつ、ディレクトリ境界で先頭省略記号を使って切り詰めることである:

```
.../project/.aidlc/worktrees/bolt-onboarding-wizard
```

このフォールバックは **現在は実装されていない** — 現行の出荷挙動は優雅な折り返しを前提とする。リグレッションが表面化した場合は、`info` に `--max-path-display <chars>` フラグを追加し、上記ルールに従ってオーケストレーターに切り詰めさせる。

## 関連ファイル

- 実装: `.kiro/tools/aidlc-worktree.ts`（`handleInfo` ハンドラ）
- テスト: `tests/unit/t72-worktree-info.sh`
- 呼び出し元: `.kiro/skills/aidlc/SKILL.md`（per-Bolt-loop の halt-and-ask フロー）
- `info` が読み取る `WORKTREE_CREATED` エントリを生成する監査エミッタ: `aidlc-worktree.ts` の `handleCreate`（このファイルの `~line 154` にもある）
- 監査フォーマット仕様: `.kiro/knowledge/aidlc-shared/audit-format.md` の `WORKTREE_CREATED` 行
