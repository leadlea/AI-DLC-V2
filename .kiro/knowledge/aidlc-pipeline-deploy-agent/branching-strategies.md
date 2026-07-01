# Branching Strategies

代表的なブランチ戦略のメニュー。それぞれの形、使いどころ、そしてAIDLCのConstructionワークツリーが各戦略にどう対応するかをまとめる。オーケストレーターがBolt境界で aidlc-pipeline-deploy-agent をディスパッチするとき、エージェントはこのファイルをメニューとして参照し、チームが確認したブランチ戦略を `aidlc-worktree` ツールのフラグへ対応付ける。

> **読み取りの実務:** 空テンプレート検知、意味的トピックマッチング、`team.md → org.md → hardcoded defaults` のフォールバック連鎖については `knowledge/aidlc-shared/rules-reading.md` を参照。このファイルはそのプロトコルを重複させない。
>
> 上位のCIフロー文脈については `cicd-patterns.md` の § "Branch Strategies" も参照。

---

## Trunk-Based Development（デフォルト）

```
main ────────────────────────────────────────►
  ▲   ▲   ▲   ▲   ▲   ▲
  │   │   │   │   │   │   short-lived feature branches
  │   │   │   │   │   │   (1-2 days max), squash-merge to main
  bolt-1  bolt-3      bolt-5
      bolt-2  bolt-4
```

**形。** すべての作業は短命なフィーチャーブランチ経由で `main` にマージされる。長命なブランチは存在しない。未完成の作業は本番でフィーチャーフラグによりゲートされる。

**使いどころ。** ほとんどのチームのデフォルト。特にCIパイプラインの所要時間が短く（30分未満）、本番の問題を素早く検知できる程度にオブザーバビリティが良い場合。

**よくある問題。**
- リリースが低頻度のチームは、リリースウィンドウまで機能を「保持」しづらいと感じる。答えはブランチではなくフィーチャーフラグ。
- テストカバレッジが十分でないチームはトランクベースにすべきでない。すべてのコミットが本番相当のパイプラインに当たるため、フレーキーなテストが全員をブロックする。

**ワークツリーの対応付け。** 作成: `bun .kiro/tools/aidlc-worktree.ts create --slug <bolt-slug> --base main`。マージ: `--target main --strategy squash`。各Bolt = `main` 上の1つのsquashコミット。

**並列Bolt。** 最も相性がよい。複数のBoltを同時に進行させられる。各Boltは現在の `main` から分岐し、squashがマージ時に履歴を平坦化するため、リベースの競合なくマージバックできる。

### 実行ランブック

トランクベースでディスパッチされたとき:

1. `shared/rules-reading.md` に従い `team.md` の `## Branching` を読む。空なら `org.md`、次にハードコードされたデフォルトへフォールバックする。
2. フラグを解決する: デフォルトは `--base main --target main --strategy squash`。`team.md` が明示的に別の指定をしている場合のみ逸脱する。
3. **Create**: `bun .kiro/tools/aidlc-worktree.ts create --slug <bolt-slug> --base main` を呼び出す。
4. **Merge**（Boltゲート承認後）: 呼び出し元はメインチェックアウトで `main` 上にいる必要がある。`bun .kiro/tools/aidlc-worktree.ts merge --slug <bolt-slug> --target main --strategy squash --message "<commit message>"` を呼び出す。
5. § Response contract に従いJSONエンベロープをオーケストレーターへ返す。

### 失敗モード

- **マージ時のダーティツリー。** `main` にローカルの未コミット変更がある。ツールはgitのメッセージをそのまま出してエラーになる。オーケストレーターのhalt-and-askが retry/abort を提示する。retryではワークツリーは保持され、abortではユーザーが明示的に破棄する。
- **squash時の競合。** 並行する `main` の動き（例: 別のBoltが先に着地した）とsquashが競合する。ツールは `{status: "conflict", conflict_files, detail}` で非ゼロ終了する。オーケストレーターは `detail` をユーザーに引用する。
- **ブランチが既に存在。** 事前監査エラー。ツールは上書きを拒否する。オーケストレーターは先に `discard` を実行するか（まれ）、別のslugを選ぶべき。

---

## GitHub Flow

```
main ────────────────────────────────────────►
  ▲       ▲       ▲       ▲
  │       │       │       │   feature branches with PRs
  │       │       │       │   (no time limit; can live longer than 1-2 days)
  feat-A  feat-B  feat-C  feat-D
```

**形。** `main` ＋ 期限のないフィーチャーブランチ。PRが `main` にマージされる。ブランチはトランクベースより長生きできる（大きめの機能で数日〜数週間）。`develop` や `release` ブランチはない。

**使いどころ。** トランクベースの規律は保ちたいが、より長命なフィーチャーブランチが必要なチーム。OSSプロジェクトでよく使われる。

**よくある問題。**
- 長生きしすぎるブランチはマージ負債を溜める。着地させるか閉じるかの規律が必要。
- フィーチャーフラグがないと、進行中の機能が無関係な作業のリリースをブロックする。

**ワークツリーの対応付け。** ベース/ターゲットはトランクベースと同じ: `--base main --target main`。戦略は通常 `squash` だが、ブランチを履歴に残したいチームは `merge` を使う。チームが確認時に選び、エージェントは `team.md` を読む。

### 実行ランブック

GitHub Flowでディスパッチされたとき:

1. `team.md` の `## Branching`（あれば `## Merge style` も）を読む。トランクベースとの違いはマージ戦略の選択（squash 対 merge）。
2. フラグを解決する: 確認内容に従い `--base main --target main --strategy <squash|merge>`。デフォルトは `squash`。
3. **Create**: `bun .kiro/tools/aidlc-worktree.ts create --slug <bolt-slug> --base main`。
4. **Merge**: `bun .kiro/tools/aidlc-worktree.ts merge --slug <bolt-slug> --target main --strategy <squash|merge> [--message "<msg>"]`。`--strategy merge` では、no-fast-forwardのマージコミットがboltブランチの個々のコミットを保持する。
5. § Response contract に従い返す。

### 失敗モード

- **トランクベースと同じ**、加えて:
- **`--strategy merge` での古いベース。** 動く `main` に対する長命なboltブランチは競合を生む。ツールはconflictエンベロープを報告し、ユーザーは（競合時に保持される）ワークツリーで解決してmergeを再呼び出しする。

---

## GitFlow

```
main         ────────────────────────────────►
              ▲           ▲
              │           │   release/v1.0   release/v1.1
develop ─────┴───────────┴────────────────────►
  ▲   ▲   ▲       ▲   ▲
  │   │   │       │   │       feature branches off develop
  │   │   │       │   │
  feat-A feat-B   feat-C feat-D
                    ▲
                    │ hotfix/v1.0.1 (off main, merged to both)
```

**形。** 2本の長命ブランチ（`main` = 本番、`develop` = 統合）、加えて `feature/*`、`release/*`、`hotfix/*` の短命ブランチ。リリースは `develop` → `release/*` → `main` の順に切られ、バージョンタグが付く。

**使いどころ。** 厳格なリリース管理を行うチーム — 四半期リリース、規制されたデプロイ、統合を続けつつ本番を安定させたい場合。エンタープライズ＋金融サービスでよくある。

**よくある問題。**
- 長命な `develop` はリリースサイクルを通じて `main` に対するマージ負債を溜める。リリース切り出し時に痛みを伴うマージになる。
- ホットフィックスは二重マージ（`main` と `develop` の両方）が必要 — 2つ目のマージを見落としやすい。

**ワークツリーの対応付け。** フィーチャーBolt: `--base develop --target develop`。ホットフィックスBolt: `--base main --target main`（`develop` へのマージはオペレーターが別途行う — `aidlc-worktree` の対象外）。戦略は通常、ブランチ履歴を保持するため `merge`。`squash` も有効。

### 実行ランブック

GitFlowでディスパッチされたとき:

1. `team.md` の `## Branching` を読む。統合ブランチ名を探す（`develop` が慣例。チームによっては `integration` や `next` を使う）。
2. フィーチャーBoltには: `--base <integration> --target <integration> --strategy <merge|squash>`。デフォルトは `merge`。
3. ホットフィックスBolt（Constructionではまれ。通常は帯域外ステージが起点）には: `--base main --target main --strategy merge`。`aidlc-worktree merge` の成功後、オペレーターがホットフィックスを別途 `<integration>` へマージバックする。ツールの対象外。
4. **Create**: `bun .kiro/tools/aidlc-worktree.ts create --slug <bolt-slug> --base <integration>`。
5. **Merge**: 呼び出し元はメインチェックアウトで `<integration>` 上にいる必要がある。`bun .kiro/tools/aidlc-worktree.ts merge --slug <bolt-slug> --target <integration> --strategy <merge|squash>`。
6. § Response contract に従い返す。ホットフィックスなら `notes: "manual merge to <integration> required"` を含め、オーケストレーターがフォローアップを表面化できるようにする。

### 失敗モード

- **`<integration>` ブランチがローカルに無い。** 事前監査エラー。ツールはブランチを勝手に作らない。
- **マージ時のcwdが誤り。** 防御的なHEADチェックが失敗する: `expected branch <integration>, found <actual>`。呼び出し元はメインチェックアウトへ `cd` し、先に `git checkout <integration>` する必要がある。
- **2つ目のターゲットへのホットフィックスマージ忘れ。** `aidlc-worktree` の対象外。オーケストレーターの aidlc-pipeline-deploy-agent ディスパッチは、常に `notes` に2つ目のターゲットの注意喚起を含めるべき。

---

## Release Branches

```
main         ────────────────────────────────►
              ▲                       ▲
              │                       │
release/v1.0 ┴──── (frozen for stabilisation) ──────►
  ▲   ▲
  │   │   bug fixes only on release branch
  │   │
  fix-A fix-B
              │
              └──► merge release/v1.0 → main + tag v1.0.0
```

**形。** `main` 上でトランクベースまたはGitHub Flowを行い、コードフリーズ時にリリースブランチを切る。安定化作業（バグ修正のみ）はリリースブランチで行い、新機能は `main` で継続する。

**使いどころ。** 継続的デプロイよりリリース安定性が重要な、バージョン付きソフトウェアを出荷するチーム — デスクトップアプリ、組み込みソフト、確定したリリース日を持つエンタープライズ製品。

**よくある問題。**
- リリースブランチのバグ修正は、次のリリースで退行しないよう `main` へチェリーピックまたはマージバックする必要がある。
- 長い安定化期間は、リリースブランチのマージバック待ちで機能作業をブロックしうる。

**ワークツリーの対応付け。** `main` 上のBoltは `--base main --target main`。リリースブランチ修正Boltは `--base release/vX.Y --target release/vX.Y`。戦略は通常 `merge`（追跡性のため修正ブランチを履歴に保持する）。

### 実行ランブック

Release Branchesでディスパッチされたとき:

1. `team.md` の `## Branching` を読む。リリースブランチのパターンを探す（`release/vX.Y` が慣例）。
2. Boltのメタデータから、そのBoltがどのラインに属するかを判断する（オーケストレーターは `target_line: main | release/vX.Y` のヒントを渡す）。曖昧なときは `main` をデフォルトにする。
3. **Create**: `bun .kiro/tools/aidlc-worktree.ts create --slug <bolt-slug> --base <line>`。
4. **Merge**: 呼び出し元はメインチェックアウトで `<line>` 上にいる。`bun .kiro/tools/aidlc-worktree.ts merge --slug <bolt-slug> --target <line> --strategy merge`。
5. Boltがリリースブランチの修正だった場合、応答に `notes: "consider cherry-pick to main"` を含める — クロスマージはオペレーターが扱う。
6. § Response contract に従い返す。

### 失敗モード

- **リリースブランチがローカルに無い。** 事前監査エラー。
- **Boltがリリースブランチを対象にしたが main が分岐している。** Boltは完了する。オーケストレーターは `notes` フィールドでチェリーピックの注意喚起を表面化する。
- **GitFlowと同じ** — wrong-cwd / dirty-tree / conflict のケース。

---

## Monorepo

```
main ────────────────────────────────────────►
  ▲   ▲   ▲   ▲
  │   │   │   │   feature branches with path-based scope
  │   │   │   │
  pkg-a/feat-1  pkg-b/feat-2  pkg-c/refactor  shared/lib-update
```

**形。** 複数のパッケージ/サービスを保持する単一リポジトリ。ブランチはパスでスコープされる（`packages/auth/` 内の変更は1つのBolt。パッケージにまたがる変更は明示的なクロスパッケージ調整が必要）。トランクベース、GitHub Flow、または上記いずれかをその上で運用できる。

**使いどころ。** 密結合な複数サービスを持ち、アトミックなクロスサービス変更の恩恵を受けるチーム。ツール支援が必要: Nx、Turborepo、Pants。

**よくある問題。**
- CIはパスを意識する必要がある（変更のあるパッケージのみテストする）。モノリシックなCIは目的を損なう。
- クロスパッケージ変更はきれいに並列化できない — 協調的なマージが必要。

**ワークツリーの対応付け。** 基盤となる戦略と同じ（デフォルトはトランクベース）。パス意識はワークツリー層ではなくCI/テスト層に存在する。戦略は通常、パッケージ変更ごとに `squash`。

### 実行ランブック

Monorepoでディスパッチされたとき:

1. 基盤となる戦略（デフォルトはトランクベース）を、上記のランブックに従って解決する。
2. Boltのslugはパッケージスコープをエンコードすべき（`feature-1` ではなく `auth-token-rotation` など）。`git worktree list` の出力が診断可能なまま保たれる。
3. Create + merge は基盤戦略と同一。
4. § Response contract に従い返す。

### 失敗モード

- **クロスパッケージBolt。** Boltのユニットが2つのパッケージにまたがる場合、マージは成功するが、チェリーピック / 他パッケージとの協調の注意喚起はオペレーターの仕事。分かっていれば `notes` に表面化する。
- **基盤となる戦略と同じ。**

---

## Response contract

オーケストレーターがワークツリーの作成またはマージのために aidlc-pipeline-deploy-agent をディスパッチすると、エージェントは `aidlc-worktree` を直接呼び出し、以下のJSONエンベロープをオーケストレーターへ返す。その後 SKILL.md の Step 0.5 / Step 6.75 が `aidlc-worktree verify` を呼び、監査イベントが着地したことを確認する決定論的なバックストップとなる。

### Create response（success）

```json
{
  "emitted": "WORKTREE_CREATED",
  "slug": "<bolt-slug>",
  "worktree_path": "/abs/path/.aidlc/worktrees/bolt-<slug>",
  "branch": "bolt-<slug>",
  "base": "<base-branch>",
  "audit_timestamp": "2026-05-18T12:34:56Z",
  "notes": "<optional follow-up reminders for the orchestrator>"
}
```

### Merge response（success）

```json
{
  "emitted": "WORKTREE_MERGED",
  "slug": "<bolt-slug>",
  "worktree_path": "/abs/path/.aidlc/worktrees/bolt-<slug>",
  "target": "<target-branch>",
  "strategy": "squash",
  "commit_sha": "<sha>",
  "audit_timestamp": "2026-05-18T12:34:56Z",
  "notes": "<optional follow-up reminders>"
}
```

### Merge response（conflict）

```json
{
  "status": "conflict",
  "slug": "<bolt-slug>",
  "worktree_path": "/abs/path/.aidlc/worktrees/bolt-<slug>",
  "conflict_files": ["src/foo.ts", "src/bar.ts"],
  "detail": "Merge produced conflicts in worktree at <path>. Worktree preserved for inspection."
}
```

オーケストレーターのhalt-and-askは `detail` フィールドをそのまま引用する。完全なプロンプトの形と保持の不変条件については `aidlc-common/protocols/stage-protocol.md` の § "Halt-and-ask on failure" と `skills/aidlc/SKILL.md` の § "Halt-and-ask failure handling" を参照。

### Discard response

```json
{
  "emitted": "WORKTREE_DISCARDED",
  "slug": "<bolt-slug>",
  "worktree_path": "/abs/path/.aidlc/worktrees/bolt-<slug>",
  "reason": "agent-discard",
  "audit_timestamp": "2026-05-18T12:34:56Z"
}
```

ワークツリーが既に消えている場合（冪等な経路）、`emitted` は `null`、`reason` は `already-discarded` となり、監査イベントは再発行されない。

---

## AIDLC はチームの実務からどう戦略を読むか

本セクションで述べるディスパッチプロトコルは、**SKILL.md Step 0**（ワークツリー作成）と **Step 6.5**（ワークツリーマージ）で実装される。`aidlc-bolt complete --merge` はディスパッチの周囲を統括する（forkState のマージバック、forkAudit のマージバック）が、`aidlc-worktree merge` を直接は呼ばない — ディスパッチは SKILL.md の散文に存在する。

Boltが開始（Step 0）または完了（Step 6.5）すると、オーケストレーターは2つの入力とともに **aidlc-pipeline-deploy-agent** へTask呼び出しをディスパッチする。

1. `.kiro/steering/aidlc-team.md` の `## Way of Working` セクションの内容（`aidlc-team.md` が空なら `aidlc-org.md` — フォールバック連鎖は `shared/rules-reading.md`）。
2. Boltのメタデータ（slug、ソースブランチ、リリースブランチチーム向けの任意のターゲットラインヒント）。

エージェントはこのファイル（`branching-strategies.md`）をメニューとして読み、チームが述べた戦略を上記5つのいずれかにマッチさせ、正しい `aidlc-worktree` フラグを選び、ツールを呼び出し、§ Response contract に従い応答エンベロープを返す。

チームが述べた戦略がメニューにきれいにマップしない場合（例: 「うちはハイブリッド」）、エージェントは最も近いものを選び、応答の `notes` フィールドに逸脱を記す。オーケストレーターはそれを監査ログに表面化する。

`aidlc-team.md` も `aidlc-org.md` もブランチ実務を提供しない場合、エージェントはハードコードされたデフォルト — squash付きトランクベース、base `main`、target `main` — を適用し、`PRACTICES_SECTION_EMPTY`（advisory-onlyのみ）を発行する。

---

## クイック判断マトリクス

| したいこと | 使うもの |
|---|---|
| 新規プロジェクトのデフォルト | Trunk-Based |
| より長命なブランチを持つOSS風PR | GitHub Flow |
| エンタープライズのリリース管理 | GitFlow |
| 安定化期間を伴うバージョン付きリリース | Release Branches |
| 1リポジトリに複数サービス | Monorepo（上記いずれかの上に） |

迷ったらTrunk-Basedを選ぶ。最もオーバーヘッドが低く、CI/CDエコシステムの支援が最も強い戦略であり、AIDLCのConstructionワークツリーはこれをデフォルトとして設計されている。
