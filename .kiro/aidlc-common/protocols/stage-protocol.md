# Stage Protocol（ステージプロトコル）

必須（MANDATORY）: すべてのステージはこのプロトコルに従う。すべてのステージファイルから参照される。

### 構造化質問（ハーネス中立の契約 / Structured questions）

このプロトコルまたはステージファイルが **構造化質問を提示する（present a structured question）** と言う場合は、必ずハーネスの質問描画 annex——オーケストレーターの SKILL.md と同じ場所にある `question-rendering.md`——を通して質問を描画する。このプロトコル内の質問仕様は ` ```question ` のフェンスブロック（`prompt`, `header`, `multiSelect`, `options[].label`, `options[].description`）として書かれている。その仕様をハーネスのネイティブ UI に結びつけるのは annex ただ1か所である。ステージファイルとこのプロトコルは、ハーネスのツール名を決して名指ししない。

### 重要コンプライアンスチェックリスト（最も見落とされやすいステップ / Critical Compliance Checklist）
すべてのステージの開始前および実行中に、次を確認する:
1. [ ] **前進方向のゲート遷移にはエンジンを使う** — 承認ゲートの前に `aidlc-state.ts gate-start <slug>` を使ってよい（`[-]` → `[?]`）。これでステータスが保留中のゲートを表示する。ただし承認の経路は `aidlc-orchestrate.ts report --stage <slug> --result approved --user-input "<choice>"` である。report コマンドは必要に応じて欠けているゲートを開き、状態ツールを通じて正しい監査イベントを発火させ、前進する。Request-changes（変更要求）は引き続き `aidlc-state.ts reject <slug> --feedback "<text>"` を使う。`aidlc-audit.ts append` を個別に呼んではならない。(§2)
2. [ ] **質問は `aidlc-log.ts` でログする** — 構造化質問を提示する前: `bun .kiro/tools/aidlc-log.ts decision --stage <slug> --decision "<summary>" --options "<csv>"`。回答後: `bun .kiro/tools/aidlc-log.ts answer --stage <slug> --details "<exact choice>"`。(§3)
3. [ ] **User Input を決して要約しない** — 正確な選択肢ラベルを使う。(§2, §3)
4. [ ] **タスク遷移＋状態同期** — 前のタスクを `completed` とマークし、その後 `TaskUpdate({ ..., status: "in_progress", activeForm: "Running [Stage] [slug]" })`。`[slug]` サフィックスが状態ファイルを同期する PostToolUse フックをトリガーする。`aidlc-orchestrate.ts report --stage <slug> --result approved` はスコープ内の次のステージへ自動進行する（最終ステージではワークフローを完了する）——承認後に `advance` を個別に呼んではならない。(§4)
5. [ ] **ステージの儀式はアトミック（ATOMIC）** — ステージが始まったら、そのプロトコルのすべてのステップが発火する: 質問 → 成果物 → レビュア（宣言されていれば）→ learnings → ゲート。推測したユーザー意図に基づいてスキップ可能なステップは無い。「ステージ X までスキップ」は **中間** ステージをスキップするのであって、**対象** ステージの儀式を省略することではない。ユーザーがあるステージのゲートから前方にジャンプする場合、ジャンプが実行される前に現在のステージの learnings 儀式（§13）が必ず発火しなければならない。
6. [ ] **自律性は決して推測されない（NEVER inferred）** — あるステージでユーザーが「推奨で進めて」「最良の回答を選んで」と言うのは、**その** ステージに対する一回限り（ONE-TIME）の指示である。恒久的なルールにはならない。次のステージは宣言された自律モードで新しく始まる。自律モードを得る唯一の方法は: (a) ディレクティブが明示的に `autonomy: autonomous` を持つ、または (b) 提案されている特定のステージについて人間が明示的に「これを自律で実行して」と言う、のいずれかである。前のステージからの自律性の推論を決して持ち越さないこと。**この** ステージに対する明示的な許可なく、質問を自己回答しないこと。

---

## 1. 承認ゲート（Approval Gates）

すべてのステージ（Initialization フェーズの3ステージ: workspace-scaffold, workspace-detection, state-init を除く）は、先へ進む前に明示的なユーザー承認を必要とする。

### HARD STOP RULE（交渉の余地なし）

承認ゲートの質問を提示したら、必ず即座にターンを終了し、ユーザーの明示的な応答を待たなければならない。ユーザーが新しいメッセージで選択を入力するまで、いかなるツールも呼んではならない。承認ゲートは、推測・自動承認・スキップが不可能な、必須の人間チェックポイントである。

### NO EMERGENT BEHAVIOR RULE
Construction（構築）と Operation（運用）のステージは、標準化された2択の完了メッセージを使わなければならない。3択メニューやその他の創発的なナビゲーションパターンを作ってはならない。IDEATION と INCEPTION のステージのみ、条件付きで3つ目の選択肢（以前にスキップしたステージを追加する）を含めてよい。これらのパターンからの逸脱はすべてプロトコル違反である。

### 単純な判断（選択肢3つ以下）の場合:
構造化質問を提示する:

```question
prompt: "[Stage Name] complete. How would you like to proceed?"
header: Approval
multiSelect: false
options:
  - label: Approve
    description: Continue to [next stage]
  - label: Request Changes
    description: Provide revision feedback
```

### 条件付き選択肢を持つステージの場合:
IDEATION と INCEPTION のステージは、以前にスキップしたステージを追加する3つ目の選択肢を含めてよい:

```question
prompt: "[Stage Name] complete. How to proceed?"
header: Approval
multiSelect: false
options:
  - label: Approve
    description: Continue to [next stage]
  - label: Request Changes
    description: Provide revision feedback
  - label: Add [Skipped Stage]
    description: Include [stage] which was skipped
```

CONSTRUCTION と OPERATION のステージ: 厳密に2択のみ（Approve / Request Changes）。

### 修正ループの脱出ハッチ（escape hatch）
同一ステージで「Request Changes」を3サイクル繰り返したら、そのステージの以降のすべての承認ゲートに3つ目の選択肢を追加する:

```question
prompt: "[Stage Name] — this is revision cycle [N]. How would you like to proceed?"
header: Approval
multiSelect: false
options:
  - label: Approve
    description: Continue to [next stage]
  - label: Request Changes
    description: Provide further revision feedback
  - label: Accept as-is
    description: Archive current version and move on
```

「Accept as-is」が選択された場合: その判断を `<record>/audit/<host>-<clone>.md` にログし（"User accepted stage output as-is after [N] revision cycles"）、ステージを完了とマークして先へ進む。これは、修正のしきい値に達したときに限り、Construction ステージについてのみ NO EMERGENT BEHAVIOR RULE を上書きする。

2回目の修正サイクルの後（脱出ハッチが有効になる前）、承認質問に次の注記を含める: "After one more revision, an 'Accept as-is' option will become available."

### Construction Bolt ゲート（ウォーキングスケルトン＋ラダー＋halt-and-ask）

Construction は、標準のステージごとの承認ゲートとは異なる3つのゲートパターンを導入する。完全なオーケストレーター挙動は SKILL.md §CONSTRUCTION Flow を参照。

**ウォーキングスケルトンのゲート（最初の Bolt、常に提示）**

Construction の最初の Bolt（ウォーキングスケルトン）は、自律モード設定にかかわらず、常に Bolt レベルの承認ゲートを提示する。ゲートは Bolt の設計成果物と生成コードの両方をまとめてカバーする。監査: 通常どおり `GATE_APPROVED` を発火する。外側を囲む `BOLT_COMPLETED` がゲートを Bolt に結びつける。

**ラダープロンプト（一度だけ、ウォーキングスケルトンのゲート直後に発火）**

ウォーキングスケルトンのゲートが承認された後、ちょうど1つのラダープロンプトを提示する:

```question
prompt: "The walking skeleton shipped. How should the remaining Bolts run?"
header: Autonomy
multiSelect: false
options:
  - label: Continue autonomously
    description: Run remaining Bolts without gates. Failures still halt and ask.
  - label: Gate every Bolt
    description: Present an approval gate after each Bolt (or parallel batch).
```

- 回答を `aidlc-state.md` に `Construction Autonomy Mode: autonomous` または `Construction Autonomy Mode: gated` として記録する。
- 選択されたモードで `AUTONOMY_MODE_SET` 監査イベントを発火する。
- セッション再開時: `Construction Autonomy Mode: unset` だがウォーキングスケルトンが既に `[x]` 完了している場合、次の Bolt を実行する前にラダープロンプトを再発火する。

**後続の Bolt ゲート（自律モードに従う）**

ウォーキングスケルトン以降の Bolt については、Bolt レベルのゲートは `Construction Autonomy Mode: gated` の場合のみ提示される。`autonomous` モードではゲートはスキップされる。並列バッチの場合、ゲートはバッチ内のすべての Bolt をカバーする（Bolt ごとではなく単一のゲート）。

**失敗時の Halt-and-ask（Halt-and-ask on failure）**

Bolt のコード生成が失敗を返したときは、**自律モードにかかわらず常に停止して halt-and-ask プロンプトを提示する**。これは `autonomous` モードがユーザーに相談するために停止する唯一のケースである。

- 単独 Bolt の失敗: 即座に停止し、`BOLT_FAILED` を発火し（halt-and-ask 相関のため `--slug` 付き）、retry / skip / abort を提示する。
- 並列バッチの部分的失敗: すべての並列 Task が返るのを待ち、成功した Bolt の成果物を保全し、失敗した Bolt について `Succeeded=[names]` 付きで `BOLT_FAILED` を発火し、`"Bolts [X, Y] succeeded, Bolt [Z] failed with: [error]. Options: retry Z, skip Z, abort Construction."` を提示する。
- Retry: 失敗した Bolt のみを既存の worktree 内で再実行する。
- Skip: 状態に理由付きで `[S]` をマークし、次のバッチへ進む。`<path>` の worktree は保全される。
- Abort: Construction を停止する。ユーザーは後で再開できる。`<path>` の worktree は保全される。

オーケストレーターは、halt-and-ask 質問を構成する前に `bun .kiro/tools/aidlc-worktree.ts info --slug <slug>` を実行して worktree の `<path>` と `<branch_name>` を決定論的に取得する。完全なツール呼び出しシーケンスは `SKILL.md` § "Halt-and-ask failure handling"、JSON 契約は `worktree-info-schema.md` ナレッジファイルを参照。

```question
prompt: "Bolt [Z] failed during code generation: [short error]. Worktree at [path] on branch [branch_name]. How would you like to proceed?"
header: Bolt Failure
multiSelect: false
options:
  - label: Retry
    description: Re-run Bolt [Z] in the existing worktree.
  - label: Skip
    description: Mark Bolt [Z] skipped; worktree preserved.
  - label: Abort
    description: Stop Construction; worktree preserved.
```

---

## 2. 完了メッセージ（Completion Messages）

すべてのステージは、この5部構成で終わる:

### Part 0: 承認ゲートに入る（必須——完了メッセージの提示前）
完了メッセージを表示する前に:
1. 人間への問いかけの前に任意で: `bun .kiro/tools/aidlc-state.ts gate-start <slug>` — ステージを `[-]` → `[?]` にマークし、`STAGE_AWAITING_APPROVAL` を発火する。これでステージはユーザー待ちの保留状態になる。`/aidlc --status` は "Awaiting your approval on <stage-name>" を表示する。このステップを飛ばすと、後の `report --stage <slug> --result approved` が承認前に欠けているゲートを開き、`reject <slug>` も同様に却下前にそれをバックフィルする（どちらのバックフィル行も `Recovered: true` を持つ）。
2. Part 1〜3（アナウンス、サマリー、承認質問）を提示する。
3. ユーザーの応答に基づいて:
   - **Approve** → `bun .kiro/tools/aidlc-orchestrate.ts report --stage <slug> --result approved --user-input "<exact choice>"`。エンジンは欠けている `STAGE_AWAITING_APPROVAL` を発火し、続いて `GATE_APPROVED` + `STAGE_COMPLETED` を発火し、スコープ内の次のステージへ自動進行する（最終ステージではワークフローを完了する）。個別の `advance` 呼び出しは不要。
   - **Request Changes** → `bun .kiro/tools/aidlc-state.ts reject <slug> --feedback "<text>"`。ツールは `GATE_REJECTED` + `STAGE_REVISING` を発火し、`[?]` → `[R]` にマークし、Revision Count を増やす。gate-start が飛ばされていた場合（ステージがまだ `[-]`）、reject はまず欠けている `STAGE_AWAITING_APPROVAL` をバックフィルする——承認側のバックフィルと対称。ステージ作業を再実行した後、`bun .kiro/tools/aidlc-state.ts revise <slug>` を呼んでゲートに再入する（新たな `STAGE_AWAITING_APPROVAL` を発火し、`[R]` → `[?]` にマークする）。
   - **Accept as-is**（3却下サイクル後）→ Approve と同じ。`--user-input "Accept as-is after N cycles"` を含める。

### Part 1: アナウンス（必須）
```markdown
# [emoji] [Stage Name] Complete
```

### Part 2: サマリー（必須）
生成されたものの構造化された箇条書きサマリー:
- 事実に基づき、内容に焦点を当てる
- ワークフローの指示（"please review", "let me know", "before we proceed"）を含めない
- 生成された主要成果物とそのトップレベルの内容を示す簡潔なインライン要約表（5〜10行）を含める。これにより、ユーザーはファイルへ移動せずに素早く承認判断ができる。例:
  ```
  | Artifact | Contents |
  |----------|----------|
  | requirements.md | 6 FR groups (18 sub-requirements), 4 NFRs |
  | requirements-analysis-questions.md | 5 questions, all answered |
  ```
- セッションの **最初** の完了メッセージ（通常は Requirements Analysis または Workspace Detection）では、次を含める:
  "**Project depth**: [Minimal/Standard/Comprehensive] — depth adapts artifact detail.
  **Test strategy**: [Minimal/Standard/Comprehensive] — test strategy controls test volume.
  You can request different depth or test strategy at any approval gate."

### Part 3: レビュー＋承認（必須）
```markdown
**Review:** `<record>/[path to artifacts]`
```
その後、上で定義した構造化された承認質問を提示する。

### Part 4: 進捗更新（必須——ユーザーの承認後）
ユーザーが「Approve」を選択した後、先へ進む前に進捗行を表示する。

**enterprise と feature スコープの場合**（全32ステージが有効）:
```
Progress: [N]/32 overall | [phase-N]/[phase-total] [Phase] stages complete. Next: [Next Stage Name]
```

**それ以外のすべてのスコープの場合**（スコープ内のステージ数が少ない）、スコープ内進捗を示し、全体は括弧で示す:
```
Progress: [X]/[S] in-scope stages complete ([N]/32 overall) | [phase-N]/[phase-total] [Phase]. Next: [Next Stage Name]
```
ここで `S` = 現在のスコープの総ステージ数。参照用のスコープ別ステージ数:
| Scope | In-scope stages (S) |
|-------|---------------------|
| mvp | ~18 |
| poc | ~8 |
| bugfix | ~8 |
| refactor | ~9 |
| infra | ~13 |
| security-patch | ~10 |

例（enterprise）: "Progress: 13/32 overall | 3/7 IDEATION stages complete. Next: Approval & Handoff"
例（bugfix）: "Progress: 5/8 in-scope stages complete (7/32 overall) | 2/3 CONSTRUCTION. Next: Build & Test"

現在のフェーズ（INITIALIZATION, IDEATION, INCEPTION, CONSTRUCTION, OPERATION のいずれか）のステージのみ数える。分子には完了済みとスキップ済みの両方を含める。

---

## 3. 質問フォーマット（Question Format）

ステージがユーザーに質問する必要がある場合:

### 質問フロー（すべての質問数で共通）

**質問ファイルが常に正本（source of truth）である。** ステージの質問数が何問であっても、フローは次のとおり:

**Step 1: 質問ファイルを作成する** ——適切な `<record>/` ディレクトリに、完全な [Answer]: タグ形式で:
- 各質問に応じて選択肢 A-E を含める
- すべての質問は最後の選択肢として必ず `X. Other (please specify)` で終わらなければならない——例外なし
- すべての `[Answer]:` タグは空欄のままにする

複数選択の質問（ユーザーが複数の選択肢を選べる場合）には、質問文に "(select all that apply)" を加える。ユーザーは複数の文字を書く: `[Answer]: A, B, E`

### 深度を意識した質問生成（Depth-aware question generation）

ステージファイルは **トピック領域と質問例** を列挙する——これらはガイダンスであって台本ではない。エージェントは次の3要素に基づき、実際に何を尋ねるかを決める:

1. **深度レベル**（`aidlc-state.md` → `**Depth**`）— 期待される質問量を設定する
2. **プロジェクト文脈** — 先行ステージ、コードベース分析、ユーザーの記述から既知のこと
3. **フェーズの進行** — 質問はライフサイクルが進むにつれ自然に減る:
   - **Ideation**: 質問が最も多い。ビジネス／戦略の焦点（"なぜ？"、"誰のため？"、"どの市場？"）
   - **Inception**: 中程度。設計／アーキテクチャの焦点（"どの要件？"、"どのパターン？"）
   - **Construction**: 質問は最小。この時点で決定は済んでいるはず。質問は **例外的であって日常的ではない** ——先行ステージがカバーしなかった真のギャップ（例: Application Design で扱われなかったユニット固有のエッジケース）をエージェントが検出した場合のみ。完全な Q&A セッションではない。
   - **Operation**: 運用パラメータが先に確立されていなかった箇所のみ、時折ピンポイントの質問

| Depth | 目安範囲 | ガイダンス |
|-------|-------------|----------|
| Minimal | 各ステージ 約2-4問 | 先へ進むのに必須なものだけ尋ねる。文脈・先行ステージ・コードベース分析から合理的に推論できる答えは飛ばす。回答が矛盾または危険なほど曖昧でない限り、フォローアップは最小限に。 |
| Standard | 各ステージ 約5-8問 | ステージのトピック領域をカバーする。曖昧さはフォローアップする。回答が不完全なら欠けている詳細を探る。 |
| Comprehensive | 各ステージ 約8-12問以上 | すべてのトピック領域を深くカバーする。参照セットを超えた文脈依存の質問を追加生成する——エッジケース、コンプライアンス、スケール、障害モード、横断的関心事。ユーザーが考えていない未知を能動的に探す。 |

**これらはガイドラインであって厳格な上限ではない。** エージェントは必ず判断を働かせる:
- 1行の曖昧な記述の Minimal な bugfix は、より多くの質問を正当化する——盲目的に2問で打ち切らない。
- 要件が極めて明確な Comprehensive な enterprise 機能は、より少なくてよい——ノイズで水増ししない。
- 先行ステージの出力は尋ねるべきことを減らす。requirements-analysis が既に NFR ターゲットを捉えていれば、construction ステージで再質問しない。
- フォローアップ質問は深度にかかわらず常に正当化される——曖昧さは解消しなければならない。
- 矛盾の検出と解消は、すべての深度レベルで必須（MANDATORY）のままである。

**適用方法**: Step 1 で質問ファイルを作成する際、ステージファイルのトピック領域と例を出発点にする。深度範囲内で文脈に合った質問を生成する。Minimal では成果物生成のブロックを解除する最小限の質問に集中する。Comprehensive ではユーザーが考えていなかった領域を能動的に探る。

**Step 2: ユーザーに対話モードの選択肢を提示する:**
```question
prompt: "I've created [N] questions at `[file path]`. How would you like to answer them?"
header: Questions
multiSelect: false
options:
  - label: Guide me
    description: Walk through each question interactively here
  - label: I'll edit the file
    description: I'll fill in the answers in the file directly
  - label: Chat
    description: Discuss freely — I'll extract decisions from our conversation
```

ユーザーのモード選択を、Question interaction log format を使って `<record>/audit/<host>-<clone>.md` にログする。

**Step 3a: 「Guide me」（対話モード）の場合:**
- 質問を構造化質問としてバッチで提示する（バッチングの上限はハーネス固有——question-rendering 付属書を参照）
- 5つ以上の選択肢を持つ質問（単一選択／複数選択）: すべての回答選択肢を提示し、ハーネスの質問あたり選択肢上限が要求すれば複数の構造化質問に分割する（例: まず A-D、続いて E 以降をフォローアップで）。ユーザーが情報に基づいて選べるよう、すべての選択肢を見せなければならない。ファイルは完全な選択肢セットを権威ある記録として保持する。
- すべての構造化質問は「Other」の逃げ道を提供する（ハーネス UI に組み込まれているか、付属書に従って明示的な選択肢として描画される）。対話モードでは、ユーザーがいずれかの質問で「Other」を選んだら、それをその質問をさらに議論する要求として扱う——会話に入り、その後バッチを続ける前に最終回答を尋ねる。最初のバッチの前にこれを明示的にユーザーに伝える:「どの質問でも『Other』を選べば、回答前に議論できます」。
- 各バッチの回答後、ただちに回答を質問ファイルへ書き戻す（各 `[Answer]:` タグを更新する）
- 各バッチを、Question interaction log format を使って `<record>/audit/<host>-<clone>.md` にログする。各バッチエントリに新しい ISO タイムスタンプを生成する。
  重要: 各バッチエントリには独自の `date -u` Bash 呼び出しが必要。モード選択や前バッチのタイムスタンプを再利用しないこと。
- すべての質問が回答されるまで続ける
- **生成前の統合サマリー**: すべての質問が回答された後、全回答の統合サマリーを明確なリストで提示し、尋ねる:「成果物を生成する前に、これで全て正しいですか?」。ユーザーの確認を待つ。ユーザーが変更を要求したら、質問ファイルの該当 `[Answer]:` タグを更新し、サマリーを再提示する。ユーザーが確認した後にのみ成果物生成へ進む。

**Step 3b: 「I'll edit the file」（self-guided モード）の場合:**
- ユーザーに伝える:「`[file path]` のファイルを編集してください。終わったら **done** または **ready** と送ってくれれば続けます」。
- ユーザーが完了シグナル（"done"、"ready"、"finished"、"continue" などのメッセージ）を送るまで待つ
- ユーザーが完了シグナルを送るまで、ファイルを読んだり先へ進んだりしない

**Step 3c: 「Chat」（フリーフォームモード）の場合:**
- ステージのトピックについて自由な会話に入る
- 自然に質問し、ユーザーが自分のペースで詳しく述べられるようにする
- 会話から決定と回答が現れるたびに抽出する
- 会話を終えるには、ユーザーに伝える:「進む準備ができたら **done** と言ってください。決定をまとめます」。
- 会話が自然な結論に達した後、抽出した全回答を質問ファイルへ書き戻す（各 `[Answer]:` タグを、決定値・タイムスタンプ・`**Mode:** chat` で更新する）
- 進む前に、抽出した決定のサマリーをユーザーに提示して確認を得る
- 適する場面: 探索的なステージ、ブレインストーミング、回答前に議論が必要なとき

ユーザーはステージ途中でモードを切り替えられる。例えば、最初の数問は「Guide Me」で始め、その後「残りはチャットで話そう」と言うなど。

**Step 4: 完全性を検証する** — ファイルを読み、すべての `[Answer]:` タグが埋まっていることを確認する。空のものがあれば、未回答の質問を構造化質問として提示し、回答を書き戻す。部分的な回答で先へ進まないこと。

ファイルは、すべての決定の追跡可能性と監査目的のための権威ある記録である。

### 回答の分析（MANDATORY / Answer analysis）
回答を収集した後、すべての応答について次を分析する:
- 曖昧な回答: "mix of"、"not sure"、"depends"、"probably" など
- 回答間の矛盾
- 次のステップに必要な詳細の欠落

曖昧性が1つでも見つかったら: フォローアップ質問を作成し、先へ進む前に解消する。
**迷ったら訊く。** 不完全な回答は粗悪な設計につながる。

**保留中の質問は、ターンを終える前にすべて質問ファイルへ書き込む——フォローアップや
chat モードの質問も含めて。** 質問ファイル（未解決のものには空の `[Answer]:` タグを付ける）は
単なる監査記録ではない: フォワーディングループの **Stop フック** がこれを読み、本物の
人間待ち（あなたが尋ねて待っている質問）と、作業途中で放棄したステージとを区別する。
ユーザーに何かを尋ねたのに `<slug>-questions.md` に空の `[Answer]:` タグを残さないと、
フックは質問が保留中だと認識できず、あなたに先へ進むよう促す（非対話実行ではループは
ブロック上限でしか制限されない）。したがって: 待つために停止する *前* に、すべての
モード（guided、self-guided、chat）で、空のタグ付きの未解決質問をファイルへ追加する。
これは自律的 Construction には適用されない（そこではループはあなた無しで動き続けることを
意図している）。

### 無効／欠落した回答のエラーハンドリング（Error handling for invalid/missing answers）
質問ファイルからユーザーの回答を処理するとき:
- **欠落した回答**: いずれかの [Answer]: タグがまだ空、またはアンダースコアのみの場合、未回答の質問を列挙し、先へ進む前にユーザーに完成を求める。
- **無効な回答**: 回答が提示された選択肢（A-E, X）のどれにも一致せず、"Other" の明確なフリーテキスト応答でもない場合、どの選択肢を意図したかユーザーに明確化を求める。
- **曖昧な回答**: "maybe B" や "either A or C" のような回答が与えられた場合、単一の選択にコミットし理由を説明するようユーザーに求める。

### 矛盾の検出（MANDATORY / Contradiction detection）
すべての回答を収集した後、回答セット全体を相互チェックして次を探す:
- **スコープの不一致**: 例: ユーザーが「シンプルに保つ」と言いつつ、エンタープライズ級の機能も要求する
- **リスクの不一致**: 例: ユーザーが「セキュリティは懸念ではない」と言いつつ、機微なデータの取り扱いを記述する
- **技術の衝突**: 例: ユーザーがオフラインファーストを要求しつつ、リアルタイム協調も必要とする
- **タイムライン対スコープの衝突**: 例: ユーザーが MVP のタイムラインを望みつつ、フル機能のスコープを要求する

矛盾が検出されたとき:
1. 具体的な矛盾する回答を並べて提示する
2. なぜそれらが衝突するかを説明する
3. 矛盾を解消するための的を絞ったフォローアップ質問をする
4. 矛盾が解消されるまで先へ進ま **ない**

### 過信の防止（Overconfidence prevention）
- 仮定ではなく質問を既定とする。曖昧なまま進まない。
- 回答が不完全に見えたら、より深く掘り下げる。
- フォローアップが必要な危険信号:
  - 自由回答の質問に対する一語の回答
  - "Whatever you think is best" や "up to you" — 最も気にする結果は何かを尋ねる
  - 異なる回答間の矛盾するシグナル
  - 質問をかわす、または話題を変える回答
- ユーザーが AI の判断に委ねるときは、再フレームする: 「設計があなたの優先順位を反映するようにしたいです。[具体的な側面] を教えてもらえますか？」

### プランと質問ファイルの場所（Plan and question file location）
プランファイルと質問ファイルは、集中管理された `plans/` ディレクトリではなく、ステージ成果物と同じ場所に置かれる。例えば、ユーザーストーリーのプラン質問は、ユーザーストーリー成果物とともに `<record>/inception/user-stories/user-stories-questions.md` に置かれる。この同居は発見性を高める——あるステージのすべての入力・質問・出力が同じディレクトリで見つかる。

### Bolt 内の質問収集（Construction / Within-Bolt Question Collection）

Construction は **Bolt ごと** に走る（オーケストレーターの挙動は SKILL.md §CONSTRUCTION Flow を参照）。各 Bolt 内では、Bolt の Unit 横断の質問が、成果物やコードを生成する前に前もって収集される。これにより人間の対話作業が各 Bolt の冒頭に集中する。

オーケストレーターが Bolt を phased モードで走らせるとき:

1. **質問**: 該当する各設計ステージ（3.1–3.4）について、Bolt の各 Unit（ビルド順）について、ステージファイルを QUESTION-ONLY モードで実行する。質問はステージごとにグループ化される——Bolt の Unit の機能設計質問をまとめて、次に NFR 質問をまとめて、等。
2. **各ステージグループ内** では、質問は Unit 名でラベル付けされ、Bolt 内の Unit 横断の懸念がまとめて見えるようにする。
3. **標準の質問プロトコル**（対話モードの選択、回答収集、曖昧性分析）は、Unit ごとではなく、Bolt 内のステージグループごとに1回適用される。
4. **単一の Bolt レベルの回答ゲート** が、設計成果物を始める前に、全ステージにわたる Bolt の回答を確認する。
5. **設計成果物**: ステージファイルは ARTIFACT-ONLY モードで実行される——承認された回答を読み、成果物を生成する。生成中の人間の対話は無い。
6. **コード生成（3.5）**: aidlc-developer-agent への Unit ごとの Task 委譲。ステージファイルの Unit ごとの承認ゲートは **オーケストレーターによって抑制される**——単一の Bolt レベルゲート（並列バッチではバッチレベルゲート）がそれを置き換える。
7. **Bolt ゲート**: ウォーキングスケルトン——常に提示される。後続の Bolt——`Construction Autonomy Mode` に従う。失敗はモードに関わらず常に停止して尋ねる。ラダーのプロンプト、自律モード、halt-and-ask の詳細は SKILL.md §CONSTRUCTION Flow を参照。

**エンジン駆動の Unit ごとの反復。** オーケストレーションエンジンは、インラインの Unit ごとの設計ステージ（functional-design、nfr-requirements、nfr-design、infrastructure-design）について、code-generation で常にそうしてきたのと同じやり方で、Unit ごとのループを駆動する: 進行中の Unit ごとのステージに着地する `next`（スウォーム経路を外れたもの）で、エンジンは Bolt ビルド順に Unit ごとに1つの `run-stage` ディレクティブを発行し、解決済みの Unit 名を `directive.unit` に、その成果物パスとともに携える。ディスク上の Unit ごとの成果物がカバレッジ台帳である（あるステージについて Unit が完了するのは、ステージの `produces` のすべてが `construction/<unit>/<stage>/` 配下に存在したとき）。エンジンは各 `next` で次の未カバーの Unit を代入する。ステージの Unit ごとのゲートは、まだカバーされていないすべての Unit で **抑制され**（`gate: false`）、ステージの本当のゲートは、最後の Unit の成果物がディスクに着地した後の再入時にちょうど1回提示される。これにより単一のステージレベル承認が全 Unit をカバーし、すべての Unit が構築されるまで到達できない（点6が code-generation について既に述べる「Unit ごとのゲートを抑制し、単一ゲートが置き換える」と同じルールを、5つの Unit ごとのステージすべてに適用し、決定論的に強制する: いずれかの Unit が未カバーの間、未完了の Unit ごとのステージに対する `report --result approved` は拒否される）。コンパイル済み Unit リストの無いスコープは、1回の single-iteration ディレクティブに退化する（挙動は不変）。

各 construction ステージファイル（3.1–3.4）は、その実行モード（QUESTION-ONLY、ARTIFACT-ONLY、Full）とステップの分割点を文書化している。詳細は個々のステージファイルを参照。

---

## 4. State Tracking（状態追跡）

ステージを完了した後:
1. CLI ツールで状態をアトミックに前進させる（下記「Silent bookkeeping writes」参照）:
   `bun .kiro/tools/aidlc-state.ts advance "<completed-slug>" "<next-slug>"`
   これは `[x]` をマークし、Active Agent を更新し、Completed を増やし、すべての状態フィールドを更新する。
2. フックはファイル書き込みの監査ログを自動的に扱う

### MANDATORY: 各ステージ前のタスク遷移（Task transitions before every stage）
いかなるステージを始める前にも、ステージレベルのタスクを遷移させる:

1. `in_progress` の前ステージタスクがあれば、completed にする:
   TaskUpdate({ taskId: "[previous stage task ID]", status: "completed" })

2. 現在のステージタスクをアクティブにする:
   TaskUpdate({ taskId: "[current stage task ID]", status: "in_progress", activeForm: "Running [Stage Name] [slug]" })

ルール:
- `activeForm` 内の `[slug]` サフィックスは必須。PostToolUse フックがそれを解析し、状態ファイル（Lifecycle Phase、Current Stage、Active Agent、チェックボックス `[-]`）を自動同期する。
- activeForm のスピナーを表示するにはタスクが `in_progress` でなければならない——`pending` タスクは何も表示しない。
- ステージファイルを読む前、いかなるステージ作業をする前に更新する。
- これは32ステージすべてに適用される。例外なし。
- タスク ID がコンテキストに無い場合（例: コンパクション後）、`TaskList` で subject から探す。
- スキップされたステージは、スキップ注記とともに completed にする: TaskUpdate({ taskId: [ID], status: "completed", description: "[original] — Skipped: [reason]" })

### MANDATORY: 会話イベントのログチェックリスト（Conversation event logging checklist）
PostToolUse フックはファイル書き込みを `ARTIFACT_CREATED` / `ARTIFACT_UPDATED` として自動ログする。会話イベント（質問、承認、ユーザー応答）はフックでログされ **ない** ので、薄い `aidlc-log` / `aidlc-state` ツールで記録しなければならない。これらのツールが監査の発火を所有する——これらのイベントについて `aidlc-audit.ts append` を手で呼んではならない。

各承認ゲートで——完全なフローは §2 Part 0 を参照。要約:
1. 承認質問を提示する前: 任意で `bun .kiro/tools/aidlc-state.ts gate-start <slug>`（`STAGE_AWAITING_APPROVAL` を発火し、プロンプトが開いている間ステータスを真実にする）。
2. ユーザー応答の後: `bun .kiro/tools/aidlc-orchestrate.ts report --stage <slug> --result approved --user-input "<choice>"` または `bun .kiro/tools/aidlc-state.ts reject <slug> --feedback "<text>"`。`report` は欠けているゲート行を発火し、次に `GATE_APPROVED` + `STAGE_COMPLETED` を発火し、次の in-scope ステージへ自動前進する（これが最終ステージならワークフローを完了する）。`reject` も同様に欠けているゲート行を発火し、次に `GATE_REJECTED` + `STAGE_REVISING` を発火し、ステージを `[R]` のまま残す。

各質問の対話で:
1. 質問を提示する前: `bun .kiro/tools/aidlc-log.ts decision --stage <slug> --decision "<summary>" --options "<A,B,C>"`（`DECISION_RECORDED` を発火）。
2. 応答の後: `bun .kiro/tools/aidlc-log.ts answer --stage <slug> --details "<summary of answers>"`（`QUESTION_ANSWERED` を発火）。

### ステージ進捗の表記（Stage progress notation）
- `[ ]` — 未着手
- `[-]` — 進行中（現在のステージ、未承認）
- `[x]` — 完了（ユーザーが承認）
- `[S]` — `--stage` または `--phase` ジャンプでスキップ（未実行、進捗カウントから除外）

**強制:** 状態ファイルの更新は、`TaskUpdate` がステージタスクを `activeForm` に `[slug]` サフィックス付きで `in_progress` に設定したとき、PostToolUse フックで自動的に行われる。ステージの END では、`bun .kiro/tools/aidlc-orchestrate.ts report --stage <slug> --result approved` が完了ステージを `[x]` にマークし、次の in-scope ステージへ自動前進し、完了の記帳を扱う。`[ ]` から `[x]` へ直接移って中間の `[-]` 状態を飛ばさないこと。

**`[S]` の挙動:**
- ジャンプ対象より前のすべての in-scope ステージについて、Stage/Phase Jump ハンドラ（`aidlc-jump.ts execute`）が設定する
- ステータスライン進捗カウントから除外される（total にも done にもカウントされない）
- 通常のステージ前進では変更されない（`aidlc-state.ts advance` は completed と next ステージのみ変える）
- 再開時、タスク追跡上は completed として扱われる（タスクが作成され即座に completed とマークされる）
- 通常のワークフロー実行中は決して設定されない——明示的な `--stage`/`--phase` ジャンプによってのみ

### Silent bookkeeping writes（静かな記帳書き込み）

状態と監査の更新は `.kiro/tools/` の CLI ツールを使う。これらのツールはアトミックな read-modify-write、タイムスタンプ生成、監査フォーマットを内部で扱う。これらの更新に Edit や Write を使わ **ない** こと——それらのツールは差分を表示して視覚的ノイズを生む。

**CWD ドリフト警告**: ステージが Bash で `cd` を実行すると（例: `cd todo-app/server && npm install`）、相対パスを使う後続の `bun .kiro/tools/...` 呼び出しは "Module not found" で失敗する。ツール呼び出しには常にツールディレクトリの絶対パスを使う（Claude Code では `$CLAUDE_PROJECT_DIR/.claude/tools/`）か、`cd` コマンドをサブシェルで実行する: `(cd subdir && npm install)`。

**チェックポイント更新**（aidlc-state.md）:
```bash
# Stage-start state sync is automatic — the PostToolUse hook on TaskUpdate
# parses [slug] from activeForm and calls set-status internally.
# No manual state update needed at stage start.

# Mark stage complete
bun .kiro/tools/aidlc-state.ts checkbox "SLUG=completed"
```

**フィールド更新**（aidlc-state.md）——ツールはフィールドを `- **Field Name**: value` 形式で書く:
```bash
bun .kiro/tools/aidlc-state.ts set "Current Stage=STAGE_NAME" "Lifecycle Phase=PHASE" "Status=In Progress" "Last Updated=NOW" "Active Agent=AGENT_NAME" "In Progress=STAGE_NAME"
```
特殊な値: `NOW` は ISO タイムスタンプを自動生成、`+1`/`-1` は数値フィールドを増減する。

ツールが管理するフィールド（状態テンプレート形式 `- **Field**: value` に一致）:
- **Current Stage**: 現在のステージ slug
- **Lifecycle Phase**: 大文字のフェーズ名
- **Status**: In Progress / Completed / Paused
- **Last Updated**: ISO タイムスタンプ
- **Active Agent**: Stage Graph の主担当エージェント名
- **In Progress**: 現在のステージ slug
- **Completed**: `checkbox` と `advance` コマンドで自動同期（[x] ステージの数）

**ステージ前進**（最も一般的な操作——通常のステージ遷移における全 sed + cat を置き換える）:
```bash
bun .kiro/tools/aidlc-state.ts advance "completed-slug" "next-slug"
```
アトミックに: completed を `[x]` にマークし、Completed カウントを増やし、完了フィールド（Last Completed Stage、Next Stage、Last Updated）を更新する。アトミックな遷移の一部として次のステージ（`[-]`、Current Stage、Lifecycle Phase、Active Agent）もセットアップする——PostToolUse フックは次の TaskUpdate が発火したときこれらのフィールドを補強する。

**Stage finalize** (complete-and-pause — used by jump handler when stopping after target stage):
```bash
bun .kiro/tools/aidlc-state.ts finalize "completed-slug"
```
Like `advance` but does NOT mark next stage `[-]` or set `In Progress`. Marks completed `[x]`, syncs Completed counter, updates Current Stage to next, sets Last Completed Stage, Last Updated, Active Agent, Next Action. If there is no next stage, sets Status=Completed, Current Stage=none, In Progress=none.

**Workflow complete** (final stage done — no next stage exists):
```bash
bun .kiro/tools/aidlc-state.ts complete-workflow "completed-slug"
```
Atomically: marks `[x]`, sets Status=Completed, updates Last Updated, sets Last Completed Stage, clears In Progress, sets Next Stage=none, sets Next Action=Workflow complete, AND emits `PHASE_COMPLETED` + `PHASE_VERIFIED` + `WORKFLOW_COMPLETED` to the audit. No separate `aidlc-audit.ts append` needed.

**Event emission is tool-owned.** State transitions (`advance`, `approve`, `reject`, `skip`, `complete-workflow`, etc.) emit the correct audit events internally. Config changes (`scope-change`, `config-change`, `detect-scope`) likewise. Construction bolts use `aidlc-bolt.ts`. Questions and decisions use `aidlc-log.ts`. The `aidlc-audit.ts append` CLI is still available but should not be used by the orchestrator for canonical state transitions — direct use of that CLI is reserved for hooks and for edge cases (e.g., logging an `ERROR_LOGGED` event where no specific tool owns it yet).

**Stage graph lookups** (no state file needed):
```bash
bun .kiro/tools/aidlc-state.ts lookup phase-of SLUG          # → phase name
bun .kiro/tools/aidlc-state.ts lookup next-stage SLUG SCOPE   # → next in-scope slug
bun .kiro/tools/aidlc-state.ts lookup agent-for SLUG          # → lead agent name
bun .kiro/tools/aidlc-state.ts lookup validate-stage SLUG     # → JSON with slug, phase, number, valid
```

### MANDATORY: Plan-Level Checkbox Enforcement
NEVER complete any work without updating plan checkboxes. Update IMMEDIATELY after completing each step. Two-level tracking:
- **Plan-level checkboxes**: Track individual work items within a stage (e.g., each user story, each component design)
- **aidlc-state.md stage checkboxes**: Track stage-level completion

Both levels MUST stay in sync. NO EXCEPTIONS. If a step is done, its checkbox is checked. If a checkbox is checked, the step MUST be done.

### Generating ISO timestamps
CLI ツール（`aidlc-state.ts`, `aidlc-audit.ts`, `aidlc-jump.ts`）は呼び出しごとに新しい ISO タイムスタンプを自動生成する。ツールベースの操作では別途 `date -u` を実行する必要は **ない**。

手動の監査エントリ（まれ——`cat >>` による会話イベントのログ）では、次でタイムスタンプを生成する:
```bash
date -u +"%Y-%m-%dT%H:%M:%SZ"
```
日付のみの形式（例 `2026-02-17`）は決して使わない。常に時刻成分と Z サフィックスを含める。

### 会話イベントの監査ログ書式（Audit log format for conversation events）:
```markdown
## [Stage Name]
**Timestamp**: [YYYY-MM-DDTHH:MM:SSZ — e.g. 2026-02-17T14:30:00Z]
**User Input**: "[Complete raw input — never summarize]"
**AI Response**: "[Action taken]"
**Context**: [Stage, decision made]

---
```

### 専用の監査ログ書式（Specialized audit log formats）

非標準イベントには次のテンプレートを使う。各々が事後分析のための構造化フィールドを提供する。

#### エラーログ書式（Error log format）
```markdown
## Error: [Brief Description]
**Timestamp**: [ISO timestamp from Bash]
**Severity**: [Critical/High/Medium/Low]
**Type**: [Parse error/Missing artifact/State corruption/Validation failure]
**Description**: [What went wrong]
**Cause**: [Root cause or best assessment]
**Resolution**: [Action taken to resolve]
**Impact**: [Artifacts affected, stages delayed, data lost]

---
```

#### 回復ログ書式（Recovery log format）
```markdown
## Recovery: [Brief Description]
**Timestamp**: [ISO timestamp from Bash]
**Issue**: [What triggered recovery — corrupted state, missing artifacts, etc.]
**Recovery Steps**: [Numbered list of actions taken]
**Outcome**: [Successful/Partial/Failed — and current state after recovery]
**Artifacts Affected**: [List of files created, restored, or rebuilt]

---
```

#### 変更要求ログ書式（Change Request log format）
```markdown
## Change Request: [Brief Description]
**Timestamp**: [ISO timestamp from Bash]
**Request**: [User's exact change request — complete raw input]
**Current State**: [Which stage, what exists, what would change]
**Impact Assessment**: [Stages affected, artifacts to regenerate, scope change]
**User Confirmation**: [User's approval response]
**Action Taken**: [What was done — re-run stage, modify artifact, etc.]
**Artifacts Affected**: [List of files changed]

---
```

#### 質問対話ログ書式（Question interaction log format）
```markdown
## Questions: [Stage Name] — [Mode choice / Batch N of M]
**Timestamp**: [ISO timestamp from Bash]
**User Input**: "[Exact user selection — option label(s) as displayed in the structured question]"
**AI Response**: "[Wrote answer [X] to questions file / Presented next batch / Proceeded to analysis]"
**Context**: [Stage name, question file path, question numbers covered]

---
```

### 監査ログのルール（Audit log rules）
- 常にこのクローンの監査シャード `<record>/audit/<host>-<clone>.md` に追記する——既存内容を決して上書き・切り詰めしない。
- 重要: 監査エントリの "User Input" フィールドは、ユーザーの完全で無修正の入力を含まなければならない。ユーザー応答を要約・言い換え・切り詰めしてはならない。これはコンプライアンスと追跡可能性の要件である——正確な文言が、要約では失われるニュアンスを担いうる。
- すべての承認プロンプトは、ユーザーに見せる **前** にログする。これにより監査証跡が、何が回答されたかだけでなく、何が提示されたかを捕捉する。
- すべてのユーザー応答は、受け取った直後に ISO タイムスタンプとともにログする。
- このクローンの監査シャードが存在しない場合、ヘッダー `# AI-DLC Audit Log` とともに作成する。
- このクローンの監査シャードが破損しているように見える場合（有効な markdown 構造が無い）、バックアップ（`<record>/audit/<host>-<clone>.md.bak`）を作成し、破損を注記した新しいシャードを始める。
- `ERROR_LOGGED` と `RECOVERY_COMPLETED` は分類体系に宣言されているが、回復ワークフロー用に予約されている（未実装）。`aidlc-audit.ts append` で手書きしないこと——回復フローが自身のエミッターを出荷する。正規の状態遷移は state/log/bolt ツールを通る（§4「Silent bookkeeping writes」参照）。

---

## 5. Agent Persona Loading（エージェントペルソナの読み込み）

各ステージは主担当と補助のエージェントを指定する。ペルソナを読み込むには:

### 知識の読み込み順（全ステージ種別共通 / Knowledge loading order）:
1. `.kiro/steering/` — 組織とプロジェクトのガードレール（常時）
2. `.kiro/knowledge/aidlc-shared/` — 共有の方法論原則
3. `.kiro/knowledge/[agent-name]/` — エージェント固有の方法論
4. `aidlc/knowledge/aidlc-shared/` — チーム共有知識（存在すれば）
5. `aidlc/knowledge/[agent-name]/` — チームのエージェント固有知識（存在すれば）
6. 現在のステージが要求する先行ステージ成果物

### インラインステージの場合（For inline stages）:
1. 主担当エージェントのフラットファイル（例 `agents/aidlc-architect-agent.md`）を読み、役割の枠組みを得る
2. 上記の順序で知識を読み込む
3. ステージ実行時にそのエージェントの視点を適用する

### サブエージェントステージの場合（For subagent stages）:
1. エージェントペルソナの文脈を Task ツールのプロンプトに含める
2. 関連する先行成果物を文脈として渡す
3. ステージメタデータから subagent_type を指定する

### マルチエージェントステージ（Multi-agent stages）:
一部のステージは複数のエージェントを使う（例: Feasibility は aidlc-architect-agent + aidlc-aws-platform-agent + aidlc-compliance-agent を使う）。出荷されたグラフの全マルチエージェントステージは `mode: inline` なので、補助エージェントはオーケストレーターが自分の文脈で採用する視点である——主担当を読み込んだのと同じやり方で各補助エージェントのファイル＋知識を読み込み（上記「インラインステージの場合」参照）、まず主担当の出力を生成し、次に各補助の視点を重ね、その後統合する。インラインステージで補助エージェントのために `Task` を呼ばないこと。`Task` は `mode: subagent` ステージ用に予約されている。エージェントは互いを起動しない——委譲するのはオーケストレーターだけである。

### 11 エージェント（v2 / 11 Agents）:
aidlc-product-agent, aidlc-design-agent, aidlc-delivery-agent, aidlc-architect-agent, aidlc-aws-platform-agent, aidlc-compliance-agent, aidlc-devsecops-agent, aidlc-developer-agent, aidlc-quality-agent, aidlc-pipeline-deploy-agent, aidlc-operations-agent

---

## 6. Error Recovery（エラー回復）

> `stage-protocol-recovery.md` §6 / §7 を参照——セッション再開時、またはステージ途中で変更イベントが検知されたときに読み込む。

---

## 8. Depth Guidance（深度ガイダンス）

必要な詳細をちょうど作る——それ以上でもそれ以下でもなく。深度はスコープと問題の複雑さに適応する:

### スコープ→深度のマッピング（Scope-to-depth mapping）
| Scope | Default Depth | Typical Stages |
|-------|--------------|----------------|
| enterprise | Comprehensive | All 32 |
| feature | Standard | All 32 |
| mvp | Standard | ~25 (skip late Operation) |
| poc | Minimal | ~8 (Ideation + core Inception) |
| bugfix | Minimal | ~8 (targeted) |
| refactor | Minimal | ~9 (targeted) |
| infra | Standard | ~13 (infra-focused) |
| security-patch | Minimal | ~10 (security-focused) |

### 深度レベル（Depth levels）
- **Minimal**（poc, bugfix, refactor, security-patch）: ステージあたり約2-4問、最小限の成果物、簡潔な分析
- **Standard**（feature, mvp, infra）: ステージあたり約5-8問、中程度の詳細のフル成果物
- **Comprehensive**（enterprise）: ステージあたり約8-12問以上、深い分析を伴う包括的成果物、全ステージ実行

オーケストレーターはスコープ選択に基づいて適切な深度を決める。ユーザーは3点で上書きできる:
1. `--depth` フラグ経由: `/aidlc --scope bugfix --depth comprehensive` または `/aidlc --depth minimal`
2. スコープ確認時——「Change depth」を選ぶ
3. 任意の承認ゲートで——異なる深度レベルを要求する

### 深度レベルの例（Depth-Level Examples）

**Minimal プロジェクト**（例: bugfix、単一ページの社内ツール）:
- 質問: ステージあたり約2-4問、必須のみ、コード/文脈から推論可能なものは省略
- Requirements Analysis: 5-10 要件、簡潔な記述、最小限の NFR カバレッジ
- Application Design: 単一のコンポーネント図、基本的なデータモデル、ADR は不要
- Functional Design: 簡潔なビジネスルール、単純なドメインエンティティ、frontend-components.md は省略

**Standard プロジェクト**（例: 複数ページの Web アプリケーション）:
- 質問: ステージあたり約5-8問、トピック領域をカバー、曖昧性をフォローアップ
- Requirements Analysis: 受け入れ基準付きの 15-30 要件、中程度の NFR カバレッジ
- Application Design: 相互作用付きのコンポーネント図、関連付き データモデル、2-3 の ADR
- Functional Design: 詳細なビジネスロジックモデル、包括的なビジネスルール、ドメインエンティティのライフサイクル

**Comprehensive プロジェクト**（例: 統合を伴う分散システム）:
- 質問: ステージあたり約8-12問以上、深い掘り下げ、参照セットを超える質問を生成
- Requirements Analysis: 30以上の要件、詳細な受け入れ基準、全カテゴリにわたる包括的 NFR カバレッジ
- Application Design: 多層コンポーネント図、詳細なデータフロー、統合シーケンス図、代替案分析付きの5以上の ADR
- Functional Design: 決定木、状態機械、並行性の取り扱い、エラー回復フロー、Unit 横断の相互作用パターン

### テスト戦略（Test Strategy）

テスト量はアクティブなテスト戦略に比例する。テスト戦略は、スコープが独自の既定を宣言しない限り（例: workshop は Minimal が既定）、現在の深度レベルを既定とする。`--test-strategy` で独立に上書きできる。これにより Standard 深度（フル成果物）と Minimal テスト（workshop/training シナリオ）のような組み合わせが可能になる。

**Minimal — ナイキストモデル**（GSD のナイキスト検証層に着想）:

信号を再構成するための最小サンプリング周波数がナイキストレートであるのと同様に、Minimal テスト戦略は、すべての要件を検証するのに必要な最小限のテストを生成する——それ以上でもそれ以下でもなく。
- 特定された要件ごとに1つの検証可能なテスト（コンポーネント駆動ではなく要件駆動）
- ハッピーパスの下限: 要件マッピングに関わらず、各コンポーネントは少なくとも1つのハッピーパス単体テストを得る
- 単体テストのみ——統合、E2E、パフォーマンス、セキュリティは省略
- 典型的なプロジェクトで合計約5-15テスト
- ソフトなガイドライン——安全クリティカルな文脈が要求する場合は LLM が超えてよい（例: セキュリティクリティカルな bugfix）

**Standard — コンポーネント単位モデル:**
- コンポーネントあたり5-8テスト
- 単体テスト＋統合テスト（主要な境界）
- E2E・パフォーマンス・セキュリティテストは NFR 要件が存在しない限り省略
- 生成セット内でテストピラミッドの比率を適用（75% 単体 / 20% 統合 / 5% E2E）
- ソフトなガイドライン

**Comprehensive — コンポーネント単位モデル:**
- コンポーネントあたり10-15テスト
- 全テスト種別: 単体＋統合＋E2E＋パフォーマンス（NFR があれば）＋セキュリティ（NFR があれば）
- テストピラミッドの比率を適用
- ソフトなガイドライン

**上書きの構文:**
```
/aidlc --test-strategy minimal                          Minimal testing for active workflow
/aidlc --depth standard --test-strategy minimal         Full artifacts, minimal tests
/aidlc --scope bugfix --test-strategy comprehensive     Bugfix with thorough testing
```

---

## 9. Terminology（用語）

AI-DLC ドキュメント全体で使われる主要用語:

| Term | 定義 |
|------|-----------|
| **Phase** | 最上位のグルーピング: INITIALIZATION, IDEATION, INCEPTION, CONSTRUCTION, OPERATION |
| **Stage** | フェーズ内の個別ステップ（例: Intent Capture, Requirements Analysis, Code Generation, Observability Setup） |
| **Scope** | どのステージをどの深度で実行するかを制御する。9つの組み込みスコープ、`.kiro/scopes/aidlc-<name>.md` に1スコープ1ファイル: enterprise, feature, mvp, poc, bugfix, refactor, infra, security-patch, workshop。このファイルを編集せずにカスタムスコープを追加できる。 |
| **Bolt** | ある Unit（または依存で結ばれた小グループの Unit）に対する Construction ステージ 3.1–3.5 の1回の実行。ステージ 3.6（Build and Test）と 3.7（CI Pipeline）は、Bolt ごとではなく、全 Bolt 完了後に **1回** 走る。最初の Bolt が **ウォーキングスケルトン**——アーキテクチャを証明する最も薄い端から端までのスライス。 |
| **Walking skeleton** | Construction の最初の Bolt——すべての統合点を行使する最小の端から端までのスライス。残りの Construction が走る前に人間が形を確認できるよう、常にゲートされ対話的である。 |
| **Ladder prompt** | ウォーキングスケルトンのゲートの後に発火する単一のプロンプトで、「自律的に継続」と「すべての Bolt でゲート」のどちらかをユーザーに選ばせる。選択は状態（`Construction Autonomy Mode`）に記録され、残りの Construction を支配する。 |
| **Parallel batch** | 依存関係が満たされ互いに依存しない Bolt のグループで、単一のオーケストレーターターンで並行実行される。 |
| **Unit of Work** | 独立して実装可能な機能のパッケージ。CONSTRUCTION ステージの反復単位 |
| **Service** | デプロイ可能なプロセスまたはコンテナ（例: API サーバー、ワーカー、フロントエンドアプリ） |
| **Module** | サービス内のコードレベルの組織境界（例: パッケージ、名前空間） |
| **Component** | モジュール内の論理的な構成要素（例: クラス、関数グループ、UI コンポーネント） |
| **Planning** | 分析・質問・設計を行うステージ（markdown 成果物を生成） |
| **Generation** | 実行可能コードを生成するステージ（Code Generation, Build and Test） |
| **Depth** | 詳細の規模: Minimal, Standard, Comprehensive——スコープとユーザー上書きで決まる |
| **Artifact** | アクティブなインテントのレコードディレクトリ `<record>/` 配下の、決定・設計・分析を記録するバージョン管理された markdown ファイル |
| **Guardrail** | `.kiro/steering/` に保存された、学習された挙動ルール（組織レベルまたはプロジェクトレベル） |
| **AIDLC** | AI-Driven Development Life Cycle——このシステムが実装する方法論 |

---

## 10. Content Validation（コンテンツ検証）

### Mermaid 図の検証（Mermaid diagram validation）
いかなる Mermaid 図をファイルに書く前に:
1. 構文が有効か検証する（波括弧の対応、有効なノード/エッジ宣言、エスケープされていない特殊文字が無いこと）
2. 参照される全ノードが宣言されているか確認する
3. アクセシビリティとレンダリング失敗時のため、図ブロックの下にテキストベースのフォールバック記述を含める:
```markdown
<!-- Text fallback: [plain-text description of the diagram] -->
```

### 作成前チェックリスト（Pre-creation checklist）
いかなる成果物ファイルを作成する前に、検証する:
- 成果物が参照する全エンティティ（components, stories, APIs, data models）が先行成果物に存在する
- 既存成果物との命名衝突が無い（例: 同名の2コンポーネント）
- ファイルパスがそのステージの想定規約に一致する

### テンプレートオーバーライド（Template overrides）
成果物 `X`（出力ファイル名の stem をキーとする——成果物 `X` は `X.md` に書く）を書く前に、そのテンプレートをこの順序で、オーバーライド優先・最初のヒットが勝つ、で解決する:
1. **チームテンプレート** — `aidlc/spaces/<space>/memory/templates/X.md`（アクティブなスペースの手書きオーバーライド）;
2. **フレームワーク既定** — エンジン同梱の既定 `X.md`（出荷されていれば。GA では出荷されないので通常はミスする）;
3. **それ以外** — テンプレートなし: ステージの既存の散文に従う。

テンプレートが解決した場合（tier 1 または 2）、その構造に従う: その `##` 見出しを埋めるべき骨格として使う。解決されたテンプレートは whole-doc で使われる（構造はそのまま、セクションのマージなし）。`required-sections` センサーは、同じ解決順・同じファイルに対して出力を検証するので、生成された形と検査される形はドリフトしえない。

### ASCII 図の標準（ASCII Diagram Standards）

テキストベースの図を作成するとき（Mermaid ブロック以外）、基本的な ASCII 文字のみを使う:

**許可される文字:** `+` `-` `|` `^` `v` `<` `>` `/` `\` と英数字＋スペース。

**禁止:** Unicode の罫線素片文字（U+2500〜U+257F）。ターミナル・エディタ・markdown ビューア間で一貫してレンダリングされない。

**文字幅ルール:** ボックス内の各行は同じ文字数でなければならない。整列のためスペースでパディングする。

**参照パターン:**

シンプルなボックス:
```
+------------------+
| Component Name   |
+------------------+
```

入れ子のボックス:
```
+---------------------------+
| Outer                     |
|  +-----+  +-----+        |
|  | A   |  | B   |        |
|  +-----+  +-----+        |
+---------------------------+
```

方向矢印:
```
[Source] -----> [Target]
[Source] <----> [Target]
[Top]
  |
  v
[Bottom]
```

### 文字エスケープ（Character escaping）
markdown ファイルに書き込まれるコンテンツを生成するとき:
- markdown テーブルセル内のパイプ文字（`|`）をエスケープする
- HTML タグの一部でない山括弧（`<`, `>`）をエスケープする
- コードブロックが正しいフェンス構文（言語識別子付きのトリプルバッククォート）を使うようにする
- Mermaid 図では、特殊文字を含むラベルを引用符で囲む

---

## 11. Subagent Return Summary（サブエージェントの返却サマリー）

サブエージェントが作業を完了したとき、オーケストレーターに構造化されたサマリーを返さなければならない。これにより、サブエージェント実行とオーケストレーター継続の間で文脈が失われない。

### 必須の返却書式（Required return format）:
```markdown
## Subagent Summary: [Stage Name]

### Produced
- [file path 1]: [brief description of content]
- [file path 2]: [brief description of content]

### Key Decisions
- [Decision 1]: [rationale]
- [Decision 2]: [rationale]

### Issues / Concerns
- [Any problems encountered, edge cases found, or risks identified]
- "None" if no issues

### Next Steps
- [What the orchestrator should do next based on this output]
```

### ルール（Rules）:
- オーケストレーターは、次のステージへ進む前にこのサマリーを読まなければならない
- "Issues / Concerns" セクションが空でなければ、オーケストレーターは継続前にそれらをユーザーに提示しなければならない
- "Produced" セクションがそのステージで想定されるより少ないファイルを列挙している場合、オーケストレーターはステージを完了とマークする前に調査しなければならない

### サブエージェントプロンプトの文脈バジェット（Context budget for subagent prompts）
サブエージェント呼び出しでの文脈オーバーフローを防ぐため:
- **現在のユニットのみ**: 実装中のユニットの設計成果物のみを渡し、全ユニットは渡さない
- **inception 成果物を要約する**: CONSTRUCTION サブエージェントには、各 inception 成果物の全文を埋め込むのではなく、ファイルパス付きの1-2行の要約を提供する。サブエージェントは必要なら特定ファイルを Read できる。
- **常に含める**: エージェントペルソナ（agent.md）、知識ファイル、aidlc-state.md、具体的なタスク指示
- **知識ファイルを上限設定**: エージェントが3つを超える知識ファイル（ユーザー追加のカスタムファイル含む）を持つ場合、最も関連する3つのみを含め、他はパスで列挙する

### サブエージェント失敗の回復（Subagent failure recovery）
Task ツール呼び出しが失敗した場合（タイムアウト、エラー、切り詰め/不完全な出力の返却）:
1. **1回リトライ** する。文脈を減らしたプロンプトで——inception フェーズ成果物を全文ではなく要約し、現在のユニットの設計成果物のみを渡す
2. リトライも失敗したら、**ユーザーに知らせ**、構造化質問で2つの選択肢を提示する:
   - "Run inline" — オーケストレーターの会話で直接ステージ作業を実行する（遅いがサブエージェントの問題を回避）
   - "Skip and revisit" — ステージを未完了とマークして継続し、後で戻る
3. 失敗と解決を Error log format で `<record>/audit/<host>-<clone>.md` にログする

---

## 12. Phase Boundary Verification（フェーズ境界の検証）

> `stage-protocol-governance.md` §13 を参照——フェーズ遷移時に読み込み、トレーサビリティ検証を実行する。是正を耐久性のあるルールとして捕捉するのは、別個のガードレールフローではなく、下記の §13 Learnings Ritual である。

## 12a. Reviewer Invocation（レビュアの起動）

`run-stage` ディレクティブが `reviewer` フィールド（非 null）を含む場合、オーケストレーターは、ステージ本体が成果物を生成した後、§13 learnings の儀式の前に、レビュアを **別個のサブエージェント** として起動しなければならない。

### フロー（Flow）

1. **レビュアサブエージェントを起動する。** `directive.reviewer` で指名されたレビュアエージェントに委譲する。渡すもの:
   - ステージ定義ファイルのパス（`directive.stage_file`）
   - Q&A ファイルのパス（例: `<record>/<phase>/<stage>/<stage>-questions.md`）
   - ステージが生成した全成果物ファイルのパス（`produces` の成果物）
   - ステージ定義の frontmatter にある検証ツールのリスト（あれば）

   渡さないもの: `memory.md`（ビルダーの日誌）や、いかなるプラン/推論ファイル。レビュアは独立した判断を形成する。

2. **レビュアが実行する。** レビュアサブエージェントは:
   - ステージ定義を読み、何が生成されるべきだったかを理解する
   - Q&A を読み、文脈と制約を理解する
   - 成果物を読み、何が生成されたかを評価する
   - 列挙された検証ツールを（シェル経由で）実行し、結果を所見に含める
   - 主要な成果物ファイルに、判定 READY または NOT-READY を付けた `## Review` セクションを追記する

3. **判定を読む。** レビュアが返った後、主要な成果物から `## Review` セクションを読む:
   - **READY** → §13 learnings の儀式、その後承認ゲートへ進む
   - **NOT-READY** かつ `reviewIterations < reviewer_max_iterations`（既定2）:
     - レビュー反復カウンタを増やす
     - ステージの主担当エージェント（`directive.mode` に応じてインラインまたはサブエージェント）を、成果物＋レビュー所見とともに再起動する。ビルダーは所見に対処し、成果物を更新する。
     - ステップ1へ戻る（レビュアを再起動）
   - **NOT-READY** かつ反復を使い切った:
     - 未解決の所見を注記して承認ゲートへ進む:
       「レビュアが N 回の反復後も問題を発見しました。あなたの判断のため、未解決の所見とともに提示します。」

### レビュアが行わないこと（What the reviewer does NOT do）

- `## Review` の追記以外、成果物を変更しない
- ビルダーと直接やり取りしない（すべてオーケストレーターが仲介）
- ビルダーの plan.md や memory.md にアクセスしない
- ワークフローをブロックしない——ゲートで常に人間が最終決定権を持つ
- ディレクティブに `reviewer` フィールドが無いステージでは発火しない

## 13. Learnings Ritual（学習の儀式）

MANDATORY: すべてのステージは、**完了メッセージ（§2）と承認ゲート（§1）の間** で learnings 捕捉ステップを実行する。Fowler のハーネスモデルに従えば:「問題が再発するとき、フィードフォワードとフィードバックの制御を改善すべきである」。この儀式は人間の学習ループである——記憶する価値のあるものを浮上させ、次のランナーが自動的に拾えるようハーネスに書き込む。

この儀式は **tool-as-actor** である: 決定論的ツール（`aidlc-learnings.ts`）が検出・浮上・ルーティング・書き込みを行い、オーケストレーター LLM が構造化質問を描画して admission 矛盾チェックを実行し、ユーザーが keep / heading / scope を決める。検出・浮上・ルーティング・書き込みはすべて決定論的で、判断はユーザーのものである。

### 何が変わり、何が変わらないか（What changes vs what doesn't）

**ステージファイルは不変のフレームワーク成果物である。** 儀式はステージファイルの `## Steps`・`## Sensors`・`## Learn` の内容を決して編集しない。ステージファイルはフレームワークのリリースとともに出荷される。ユーザー層のカスタマイズはハーネスに宿る。唯一の例外は frontmatter の `sensors:` インポートリスト——センサーバインディングの追加は新しい id をそこに追記する（pull-authoring の two-write インストール）。それはインポートリストであって本体内容ではない。ステージの不変な形は変わらない。ステージファイルはフレームワークとループで編集される（フレームワークのみではない）——ただし、その1つの frontmatter リストだけが伸びる。

**ハーネスは可変である。** 確認された learning は実践そのものである——2つの面のいずれかに書き込まれる:

- `aidlc/spaces/<space>/memory/project.md`（既定）または `aidlc/spaces/<space>/memory/team.md`——適切なトピック見出し（例 `## Corrections`、`## Testing Posture`、`## Forbidden`）の下に実践行として追記され、候補を project から team へ広げるのはワンクリック。これらはリゾルバが読むのと **同じ** メソッドファイルである。並行する `*-learnings.md` の面も、分数的なオーバーライド層も、org 層も無い（org へ広げる経路は無い）。何を学んだかの履歴は、ローリングする日付ファイルではなく、監査シャード＋ステージごとの日誌に宿る。
- `.kiro/sensors/aidlc-<id>.md`——検証チェック用。`matches:` の capability glob を持つ project 層のマニフェストで、その id を発生元ステージの `sensors:` frontmatter リストに追記することでそのステージにバインドされる。

次回そのステージが走るとき、解決されたルールとバインドされたセンサーがコンパイル時に自動的に読み込まれる——誰もステージファイルの本体を編集していないのに、ステージはより良く走る。

### いつ実行するか（When to run）

ステップ N-1（完了メッセージ描画）の後、ステップ N（承認ゲート）の前にトリガーする。

### 儀式（The ritual）

1. **作業しながらステージごとの memory ファイルを維持する。** `<record>/<phase>/<stage>/memory.md`（ステージ開始時に無ければ作成）にエントリを追記する。4つの標準 H2 見出しを使う:
   - **Interpretations** — ステージの散文が曖昧だった箇所で行った選択
   - **Deviations** — ステージの散文から意図的に逸脱した箇所とその理由
   - **Tradeoffs** — 検討した代替案と、その選択理由
   - **Open questions** — 次回実行前に確認すべき事項、またはフラグする価値のある不確実な文脈

   各エントリは適切な見出しの下の箇条書きで、ISO 8601 タイムスタンプを接頭辞とする:
   ```markdown
   - 2026-05-20T10:14:32Z — <one-line summary>; <2-3 sentences of context>
   ```

   memory ファイルはセッションをまたいで永続する——停止して再開するステージはログを無傷で保つ。ステージ承認時、memory ファイルはステージの恒久的な記録の一部として成果物ディレクトリに残る（他の成果物とともにコミットされる）。

2. **候補を浮上させる（ツールが memory.md を読む）。** 実行:
   ```bash
   bun .kiro/tools/aidlc-learnings.ts surface --slug <stage-slug>
   ```
   ツールは memory.md を解析し、構造化 JSON を発行する: **Interpretations / Deviations / Tradeoffs** の下の空でない各エントリにつき1候補（そのまま浮上——言い換えなし、「興味深い」フィルタなし）、加えて読み取り専用の `parked_open_questions[]` リスト。Open questions は研究項目であってインストールする learnings ではない——決して候補にならない。ほとんどの実行は保つ価値のあるものを浮上させない。それが最も一般的な結果である。

3. **構造化質問＋自由記述チャネルを描画する。** 各候補について、`label` が候補の `summary`（そのまま）で、`description` がルーティング先（例 `→ project.md ## Corrections`）＋「team へ昇格?」のアフォーダンスを名指す1つの選択肢を描画する。`multiSelect` が返った後、保たれた各ラベルをその候補 `id` ＋ `source_heading` に相関させる。その後 **必ず**「次回のために追加することはありますか?」と尋ねる。空でない応答には、4つの日誌見出し（Interpretation / Deviation / Tradeoff / Open question）の1つを選ぶようユーザーに求める。**日誌見出しの選択が、ユーザーに求める唯一の分類である。** そこから、オーケストレーターは learning をメソッドファイル（KNOWLEDGE）の適切な実践見出しへルーティングする: テスト関連の learning → `## Testing Posture`、禁止事項 → `## Forbidden`、一般的なもの → `## Corrections`（既定）。ユーザーは宛先見出しを直接選ばない——オーケストレーターが適合でルーティングし、ツールは書き込み前に見出しを ensure-exists する。

4. **Admission 矛盾チェック（いかなる書き込みの前にも）。** 保たれた各 learning 候補について、提案された実践行を `org.md` の一致する `## <section>`（ルーティングされた見出しで一致——§5 admission ゲートの単行版）と比較する。この比較はセクションレベルの LLM チェック（knowledge → orchestrator-LLM）である。実践が org ガードレールに矛盾する場合、矛盾する org の文をインラインで浮上させる。ユーザーは **修正・この候補をスキップ・エスカレート** のいずれかを行う（判断 → ユーザー。ユーザー上書きの経路は無い）。矛盾が無い、またはユーザーがエスカレートした選択だけが書き込みへ進む。センサーマニフェストには org セクションの対応物が無いので、このチェックをスキップする。

5. **永続化する（ツールが書き込み＋監査を発火）。** 選択ファイルを構築し、呼び出す:
   ```bash
   bun .kiro/tools/aidlc-learnings.ts persist --slug <stage-slug> --selections-json <path>
   ```
   ツールは1つの `withAuditLock` トランザクション内で（decide-inside-lock、`<!-- cid:<slug>:<id> -->` マーカーによるコンテンツ存在のべき等性により、クラッシュした実行が二重追記なしで回復する）:
   - **Learning** → `<scope>.md`（scope ∈ {project, team}）のオーケストレーターがルーティングした見出しの下に実践行を追記する: `- <text> (learned YYYY-MM-DD) <!-- cid:... -->`。先に見出しを ensure-exists するので、ファイルがまだ持たないルーティング先見出しは、throw するのではなく作成される。`RULE_LEARNED` を発火する（`Source: orchestrator | user_addition`、`Heading: <routed>` 付き）。
   - **Sensor** → project 層の `<project>/.kiro/sensors/aidlc-<id>.md` マニフェストを足場として作り（ユーザー指定の `matches:` glob 付き）、加えて新しい id を発生元ステージの `sensors:` frontmatter リストに追記する——両方の書き込みが同じロック内。`SENSOR_PROPOSED` を発火する。センサーは次のワークフローのコンパイルからバインドされ発火する。

   オーケストレーターはルールやセンサーファイルを直接 `Edit` しない——すべての learning 書き込みはロック下でツールを通る。よって `RULE_LEARNED` / `SENSOR_PROPOSED` の監査行が、何が学ばれたかのリプレイ可能な信頼ソースである。選択ファイルがリプレイ成果物である: クラッシュした persist は、人間に再プロンプトせずに同じ selections-json をリプレイする。

6. **承認ゲートへ進む。** 儀式は助言的かつ追加的——ゲートを決してブロックしない。ユーザーがスキップした、または候補が浮上しなかった場合は、直接進む。

### ルーティング決定木（Routing decision tree）

```
Is the entry an Interpretation / Deviation / Tradeoff?
└── Learning → a practice line under the routed heading in <scope>.md
    Heading routed by fit (testing → ## Testing Posture, prohibition →
      ## Forbidden, general → ## Corrections); ensure-exists before write.
    Scope derived from the user's keep + optional promote:
    ├── default                       — project.md
    └── promote scope (project→team)  — team.md   (no org tier)

Is the entry an Open question?
└── Parked — research item, never installed.

Is the improvement a verification check?
└── Sensor (two-write install): scaffold a project-tier manifest at
    .kiro/sensors/aidlc-<id>.md with a matches: glob, AND append its id to
    the originating stage's sensors: frontmatter list (one locked transaction).
    The matches: glob is a capability filter — stages: [<id>] is the binding.
```

### 何がどこへ行くか——クイックリファレンス（What goes where）

| エントリの形 | 宛先 |
|---|---|
| Interpretation: "Reused the auth module rather than rewriting it" | `project.md ## Corrections`（実践行、`(learned YYYY-MM-DD)`） |
| Deviation: "Used Given/When/Then for AC despite freeform prose" | `project.md ## Testing Posture`（実践行）; チーム全体なら `team.md` へ昇格 |
| Tradeoff: "Picked TDD over BDD for the new generators this run" | `project.md ## Testing Posture`（実践行） |
| Open question: "Confirm whether story splitting is by persona or journey" | Parked——決してインストールしない |
| Check: "ADRs should carry Security and Compliance headings" | センサーマニフェスト `aidlc-<id>.md`（`matches:` glob）、ステージの `sensors:` frontmatter でバインド |

### なぜステージファイルは不変のままか（Why stage files stay immutable）

2つの理由: (1) ステージファイルへのフレームワークのアップグレードが、ワークフロー時の編集と衝突する; (2) 同じステージが多くのプロジェクトで走るので、ステージファイル本体の変更は、すべてのワークフローがフレームワークの方法論を互換性のない方向にドリフトさせることを意味する。ハーネス層（ルール、learnings、センサー）は合成するように設計されている——多数の小さな追加が衝突なく積み重なる。ステージファイル本体はそうではない。センサーバインディングの frontmatter 編集は唯一認められた例外である: それは `sensors:` インポートリストを伸ばす（形は不変、内容は可変）のであって、`## Steps` / `## Sensors` / `## Learn` の本体を伸ばすのではない。

---

### 成果物の再利用（後方ジャンプ / やり直し / Artifact Re-use）

ステージが自分の成果物ディレクトリに既存の出力成果物を検出したとき:

1. 見つかった既存成果物を列挙する
2. 3択の構造化質問を提示する:
   - **Keep** — 既存成果物をそのまま受け入れ、このステージの生成ステップをスキップし、承認ゲートへ進む
   - **Modify** — 既存成果物を出発点の文脈として表示し、ステージの質問フローを通して何を変えるべきか特定する。成果物をその場で更新する。
   - **Redo from scratch** — 既存成果物を完全に無視し、ステージを新規に実行する。既存ファイルは上書きされる。

**監査ログ**: ユーザーの選択後、状態ツールを呼ぶ（"Redo from scratch" 選択肢は `--decision redo` にマップする）:

```bash
bun .kiro/tools/aidlc-state.ts reuse-artifact <stage-slug> \
  --decision <keep|modify|redo> \
  --artifacts "<comma-separated list of existing artifacts found>"
```

ツールは `Stage` / `Decision` / `Artifacts` フィールド付きで `ARTIFACT_REUSED` を発火する——`**Event**:` markdown ブロックを手書きしないこと。正規のエミッターレジストリは `docs/reference/12-state-machine.md` を参照。

これはジャンプ対象だけでなく全ステージに適用される——後方ジャンプ後にワークフローが前方へリプレイするとき、後続の各ステージも既存成果物に遭遇し、同じ選択を提示する。
