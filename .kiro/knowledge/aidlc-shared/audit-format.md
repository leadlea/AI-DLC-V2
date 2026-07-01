# 監査イベント分類（Audit Event Taxonomy）

**イベント名はこの表と完全に一致させること。** 新しいイベント種別を勝手に作らない。ステージ完了は ALWAYS `STAGE_COMPLETED` を使う —— "Requirements Analysis Complete" や "Code Generated" のようなステージ固有名で代用しない。

> 各イベントを発火させる状態遷移については [`docs/reference/12-state-machine.md`](../../../../docs/reference/12-state-machine.md) を参照。`✓` 印のイベントは必須であり、`tests/feature/t48-audit-event-emitters.sh` が検証する。

## 命名規約

すべてのイベント名は `SUBJECT_PAST_VERB`（主語＋過去動詞）に従う —— どのイベントも「何が起きたか」に答える。

## イベントレジストリ（68イベント, 18カテゴリ）

### Workflow Lifecycle（4イベント）

| Event | When | Required Fields | Emitter |
|-------|------|-----------------|---------|
| ✓ `WORKFLOW_STARTED` | スコープが確定し、ワークフローが開始する | Timestamp, Scope, Request | `tools/aidlc-utility.ts init` |
| ✓ `WORKFLOW_COMPLETED` | スコープ内の全ステージが完了 | Timestamp, Scope, Details | `tools/aidlc-state.ts complete-workflow` |
| ✓ `WORKFLOW_PARKED` | 後続セッション向けにワークフローを途中で待避（ステージは進めない） | Stage, Timestamp | `tools/aidlc-state.ts park` |
| ✓ `WORKFLOW_UNPARKED` | 明示的な `--resume` 再入時に待避マーカーを解除 | Timestamp | `tools/aidlc-state.ts unpark` |

### Phase Lifecycle（4イベント）

| Event | When | Required Fields | Emitter |
|-------|------|-----------------|---------|
| ✓ `PHASE_STARTED` | フェーズ開始（スコープ内の最初のステージが実行直前） | Timestamp, Phase, Stage count, Scope | `tools/aidlc-utility.ts init`（Initフェーズ）, `tools/aidlc-state.ts advance`（フェーズ境界） |
| ✓ `PHASE_COMPLETED` | フェーズ境界を越えた | Timestamp, From phase, To phase, Stages completed | `tools/aidlc-state.ts advance`, `tools/aidlc-state.ts complete-workflow` |
| `PHASE_VERIFIED` | 境界でのトレーサビリティ確認 | Timestamp, Phase boundary, Pass/fail, Issues | `tools/aidlc-state.ts advance`, `tools/aidlc-state.ts complete-workflow` |
| `PHASE_SKIPPED` | スコープがフェーズを除外 | Timestamp, Phase, Scope, Reason | `tools/aidlc-utility.ts init`（フェーズ毎のスコープ評価） |

### Stage Lifecycle（6イベント）

| Event | When | Required Fields | Emitter |
|-------|------|-----------------|---------|
| ✓ `STAGE_STARTED` | ステージが `[-]` Active に入る | Timestamp, Stage, Agent | `tools/aidlc-state.ts advance`, `tools/aidlc-utility.ts init`（initステージ） |
| `STAGE_AWAITING_APPROVAL` | ステージが `[?]`（ゲート開放）に入る | Timestamp, Stage, Artifacts, optional `Recovered=true`（バックフィルされたゲート行） | `tools/aidlc-state.ts gate-start`（通常、または `--recovered` バックフィル）, `tools/aidlc-state.ts revise`（ゲート再入）, `tools/aidlc-state.ts reject`（gate-start がスキップされた際のバックフィル） |
| `STAGE_REVISING` | ステージが `[R]`（ユーザーがゲートを却下）に入る | Timestamp, Stage, Revision count, Feedback | `tools/aidlc-state.ts reject` |
| ✓ `STAGE_COMPLETED` | ステージが完了（`[x]`） | Timestamp, Stage, Details, Artifacts | `tools/aidlc-state.ts approve`（ゲート付きステージ。次へ自動前進も行う）, `tools/aidlc-state.ts advance`（非ゲートステージ）, `tools/aidlc-utility.ts init`（initステージ） |
| `STAGE_JUMPED` | 前進/後退/やり直しジャンプの到達先に着いた | Timestamp, Direction, Source, Target, Scope | `tools/aidlc-jump.ts execute` |
| `STAGE_SKIPPED` | ジャンプ中にステージがスキップされた（`[S]`） | Timestamp, Stage, Reason | `tools/aidlc-jump.ts execute`, `tools/aidlc-state.ts skip` |

### Session Events（4イベント —— フック所有、ワークフローのライフサイクルから独立）

| Event | When | Required Fields | Emitter |
|-------|------|-----------------|---------|
| `SESSION_STARTED` | 新規 Claude Code セッション開始（source=startup または clear） | Timestamp, Source | `hooks/aidlc-session-start.ts` |
| `SESSION_RESUMED` | 既存 Claude Code セッションを再開（source=resume） | Timestamp, Source | `hooks/aidlc-session-start.ts` |
| `SESSION_COMPACTED` | コンテキストのコンパクションが発生 | Timestamp, Current Stage, State Validity | `hooks/aidlc-validate-state.ts`（PreCompact） |
| `SESSION_ENDED` | Claude Code セッションが終了 | Timestamp, Reason | `hooks/aidlc-session-end.ts` |

### Initialization Events（3イベント —— `STAGE_COMPLETED` に加えて発火する）

| Event | When | Required Fields | Emitter |
|-------|------|-----------------|---------|
| `WORKSPACE_SCAFFOLDED` | ディレクトリツリーを生成 | Timestamp, Details | `tools/aidlc-utility.ts` handleInit |
| `WORKSPACE_SCANNED` | ワークスペース検出が完了 | Timestamp, Project type, Details | `tools/aidlc-utility.ts` handleInit |
| `WORKSPACE_INITIALISED` | 状態ファイルを生成 | Timestamp, Details | `tools/aidlc-utility.ts` handleInit |

### Navigation Events（4イベント）

| Event | When | Required Fields | Emitter |
|-------|------|-----------------|---------|
| `SCOPE_CHANGED` | `--scope` が既存スコープを変更 | Timestamp, Old scope, New scope | `tools/aidlc-utility.ts` |
| `DEPTH_CHANGED` | `--depth` が深度レベルを変更 | Timestamp, Old depth, New depth | `tools/aidlc-utility.ts` |
| `TEST_STRATEGY_CHANGED` | `--test-strategy` がテスト戦略を変更 | Timestamp, Old strategy, New strategy | `tools/aidlc-utility.ts` |
| `SCOPE_DETECTED` | フリーテキストから自動検出 | Timestamp, Detected scope, Input text, Source, Matched keywords（オプション。`Source=keyword` のとき存在） | `tools/aidlc-utility.ts detect-scope` |

### Interaction Events（4イベント）

| Event | When | Required Fields | Emitter |
|-------|------|-----------------|---------|
| `DECISION_RECORDED` | 構造化された質問を提示する前、提示する選択肢を記録するため | Timestamp, Stage, Decision, Options | `tools/aidlc-log.ts decision` |
| `GATE_APPROVED` | 人間がゲートで承認した | Timestamp, Stage, User Input | `tools/aidlc-state.ts approve` |
| `GATE_REJECTED` | 人間が変更を要求した | Timestamp, Stage, Feedback | `tools/aidlc-state.ts reject` |
| `QUESTION_ANSWERED` | ユーザーが質問に回答した | Timestamp, Stage, Details | `tools/aidlc-log.ts answer` |

### Artifact Events（3イベント —— フック発火）

| Event | When | Required Fields | Emitter |
|-------|------|-----------------|---------|
| `ARTIFACT_CREATED` | `aidlc-docs/` 配下に新規成果物ファイルが書かれた | Timestamp, Tool, File, Context | `hooks/aidlc-audit-logger.ts`（PostToolUse。新規パスへの Write） |
| `ARTIFACT_UPDATED` | 既存の成果物が変更された | Timestamp, Tool, File, Context | `hooks/aidlc-audit-logger.ts`（PostToolUse。Edit、または既存を上書きする Write） |
| `ARTIFACT_REUSED` | 後退ジャンプ時の再利用判断 | Timestamp, Stage, Decision, Artifacts | `tools/aidlc-state.ts reuse-artifact` |

### Subagent Events（1イベント —— フック発火）

| Event | When | Required Fields | Emitter |
|-------|------|-----------------|---------|
| `SUBAGENT_COMPLETED` | サブエージェントのタスクが完了 | Timestamp, Agent Type, optional Agent ID, optional Message | `hooks/aidlc-log-subagent.ts`（SubagentStop） |

### Utility Events（1イベント）

| Event | When | Required Fields | Emitter |
|-------|------|-----------------|---------|
| `HEALTH_CHECKED` | `--doctor` が完了 | Timestamp, Request, Details | `tools/aidlc-utility.ts handleDoctor` |

### Error/Recovery Events（2イベント）

| Event | When | Required Fields | Emitter |
|-------|------|-----------------|---------|
| `ERROR_LOGGED` | ツールCLIが `error()` 経由で非ゼロ終了した | Timestamp, Tool, Command, Error | `tools/aidlc-lib.ts emitError`（各ツールの `error()` ヘルパから呼ばれる） |
| `RECOVERY_COMPLETED` | ユーザーがコンパクション認識プロンプトに回答した | Timestamp, Choice, Current Stage | `tools/aidlc-state.ts acknowledge-compaction` |

### Construction Bolt Events（4イベント）

Phase 3（Construction）中のみ発火する。Bolt とは、1つの Unit または依存関係でつながった小さな Unit 群に対して、ステージ 3.1–3.5 を1回実行することを指す。`stage-protocol.md` の Glossary を参照。

| Event | When | Required Fields | Emitter |
|-------|------|-----------------|---------|
| `BOLT_STARTED` | オーケストレーターが Bolt（または並列バッチの Bolt 群）を開始 | Timestamp, Bolt names, Batch number, Walking skeleton (true/false), optional Bolt slug（--worktree 時） | `tools/aidlc-bolt.ts start` |
| `BOLT_COMPLETED` | バッチ内の全 Bolt が正常に完了 | Timestamp, Bolt names, Batch number, optional Bolt slug（--merge 時） | `tools/aidlc-bolt.ts complete` |
| `BOLT_FAILED` | Bolt が code-generation 中に失敗、またはユーザーにより明示的に中断された | Timestamp, Failed Bolt, Error summary, optional Bolt slug（`aidlc-worktree info --slug` が読む halt-and-ask 相関面）, optional Reason（明示的中断の場合 `aborted`）, optional Succeeded siblings | `tools/aidlc-bolt.ts fail` および `tools/aidlc-bolt.ts abort` |
| `AUTONOMY_MODE_SET` | ウォーキングスケルトン後のラダープロンプトにユーザーが回答 | Timestamp, Mode（`autonomous` または `gated`） | `tools/aidlc-bolt.ts set-autonomy` |

### Worktree（7イベント）

Phase 3（Construction）中、Bolt が Bolt 毎の git worktree 内で実行されるときに発火する。worktree プリミティブは `WORKTREE_*` を発火し、状態の fork/merge サブコマンドは `STATE_*` を、監査の fork/merge サブコマンドは `AUDIT_*` を発火する。

| Event | When | Required Fields | Emitter |
|-------|------|-----------------|---------|
| `WORKTREE_CREATED` | Bolt 開始時に main から Bolt 毎の git worktree を生成 | Timestamp, Bolt slug, Worktree path, Branch name, Base branch | `tools/aidlc-worktree.ts`（`create`） |
| `WORKTREE_MERGED` | ゲート承認時に Bolt の worktree を main へマージし戻す | Timestamp, Bolt slug, Worktree path, Target branch, Strategy | `tools/aidlc-worktree.ts`（`merge`） |
| `WORKTREE_DISCARDED` | 中断された Bolt の worktree を明示的に削除 | Timestamp, Bolt slug, Worktree path, Reason | `tools/aidlc-worktree.ts`（`discard`） |
| `STATE_FORKED` | Bolt 開始時に状態ファイルを worktree へ fork | Timestamp, Bolt slug, Worktree path, Source state hash, Target state hash | `tools/aidlc-state.ts`（`fork`） |
| `STATE_MERGED` | ゲート承認時に worktree の状態を main の状態へマージし戻す | Timestamp, Bolt slug, Worktree path, Source state hash, Target state hash, Conflict resolution | `tools/aidlc-state.ts`（`merge`） |
| `AUDIT_FORKED` | Bolt 開始時に監査ログを worktree へ fork（audit-of-intent —— 発火はバイトコピーに先行する） | Timestamp, Bolt slug, Source Audit Hash, Fork Boundary | `tools/aidlc-audit.ts`（`audit-fork`） |
| `AUDIT_MERGED` | ゲート承認時に worktree の監査エントリを main の監査へ追記。Bolt 毎のエントリ順は保持され、Bolt 間の順序はマージ完了順を反映する | Timestamp, Bolt slug, Entries Merged, Source Audit Hash, Fork Boundary | `tools/aidlc-audit.ts`（`audit-merge`） |

### Practices（4イベント）

Inception ステージ `practices-discovery` と、実行時の Construction オーケストレーターが発火する。ステージは affirmation ゲートで発火し、オーケストレーターは実行時に `--type empty`（フォールバックの advisory）と `--type override`（bolt-plan-marker-conflict 経路の判別フィールド）で発火する。

| Event | When | Required Fields | Emitter |
|-------|------|-----------------|---------|
| `PRACTICES_DISCOVERED` | 既存改修（brownfield）の探索ディスパッチ＋下書きが完了。team-practices 草稿が affirmation 待ち | Timestamp, sources scanned, drafts produced | `tools/aidlc-state.ts` `practices-event --type discovered` |
| `PRACTICES_AFFIRMED` | practices-discovery の affirmation ゲートでチームが practices を承認。内容を `.kiro/steering/aidlc-team.md` と `.kiro/steering/aidlc-project.md` へ昇格 | Timestamp, affirming user, sections written, mandated/forbidden rules appended | `tools/aidlc-state.ts` `practices-promote` |
| `PRACTICES_OVERRIDE` | practices-discovery の affirmation 中に行をまたぐ昇格が失敗、または `aidlc-team.md` のウォーキングスケルトン姿勢が現在の Bolt の bolt-plan マーカーを上書きした | Timestamp, Reason（判別子）。経路毎のフィールド集合: 書き込み失敗経路は Reason + Failure detail のみ（Bolt フィールドなし）。bolt-plan-marker-conflict 経路は Reason + Bolt slug + Practices Stance + Bolt-Plan Marker。2つのフィールド集合は重ならないため、doctor は `Reason` で絞り、いずれかの名前ファミリでルーティングする —— affirmation 昇格経路は `write-failure-*`、オーケストレーター実行時経路は `bolt-plan-marker-conflict` | `tools/aidlc-state.ts` `practices-promote`（書き込み失敗経路）, `tools/aidlc-state.ts` `practices-event --type override`（bolt-plan-marker-conflict 経路 —— 判別フィールドによる曖昧性解消、別イベントは作らない） |
| `PRACTICES_SECTION_EMPTY` | オーケストレーターが読んだ practices セクションが空を返し、組織既定へフォールバック（advisory のみ） | Timestamp, Section name, Fallback source | `tools/aidlc-state.ts` `practices-event --type empty` |

### Merge Dispatch（3イベント）

Construction の Bolt マージ手順が、team practices の散文からマージ戦略を決定するため Task 経由で aidlc-pipeline-deploy-agent を呼ぶときに発火する。`aidlc-bolt dispatch-event` サブコマンド経由で発火する。オーケストレーターは各 aidlc-pipeline-deploy-agent ディスパッチを囲む —— 呼び出し前に INVOKED、呼び出し後にパース成功で RETURNED、タイムアウト/不正YAMLで FALLBACK。audit-of-intent の意味論: INVOKED は LLM Task 呼び出しの前に発火する（ディスパッチ自体にはディスク副作用なし。slug ＋ timestamp ウィンドウで突合）。doctor は孤立した INVOKED 行を突合する。

| Event | When | Required Fields | Emitter |
|-------|------|-----------------|---------|
| `MERGE_DISPATCH_INVOKED` | オーケストレーターが現在の practices セクション＋Bolt コンテキストとともに aidlc-pipeline-deploy-agent をディスパッチ | Timestamp, Bolt slug, Practices section excerpt | `tools/aidlc-bolt.ts` `dispatch-event --event MERGE_DISPATCH_INVOKED` |
| `MERGE_DISPATCH_RETURNED` | エージェントが strategy, target branch, confidence, notes を含むパース済みYAMLを返した | Timestamp, Bolt slug, Strategy, Target branch, Confidence, Notes | `tools/aidlc-bolt.ts` `dispatch-event --event MERGE_DISPATCH_RETURNED` |
| `MERGE_DISPATCH_FALLBACK` | エージェントがタイムアウト、または不正YAMLを返し、オーケストレーターが組織既定へフォールバック —— 重要な可観測性フック | Timestamp, Bolt slug, Fallback reason, Defaults applied | `tools/aidlc-bolt.ts` `dispatch-event --event MERGE_DISPATCH_FALLBACK` |

### Sensor Events（5イベント）

決定論的センサーシステムが発火する。センサーディスパッチャは4つの `SENSOR_*` イベントを発火し、ペアになるカバレッジの doctor 行は `Scope: all` 付きで `GUARDRAIL_LOADED` を発火する —— これは doctor がアクティブステージなしで解決済みガードレールの全集合を読むためである（後述の When 句にある「ワークフロー毎の org → project → phase → stage スコープ」は定常状態のローダを表し、doctor のスコープなし読み取りを指すものではない）。カバレッジは環境的である —— markdown を書く Inception/Construction/Operation の各ステージは、レジストリ既定センサー（`upstream-coverage`, `required-sections`）から少なくとも1つの `SENSOR_FIRED` 行を発火する。Construction/Operation の TS/JS 書き込みは加えて `linter` と `type-check` 行を発火する。advisory のみ。将来の ralph ドライバが Construction フェーズのセンサーにブロッキング意味論を導入する。

| Event | When | Required Fields | Emitter |
|-------|------|-----------------|---------|
| `SENSOR_FIRED` | ディスパッチャがステージ出力に対しセンサーを起動（センサーの `matches` フィルタに一致する PostToolUse Write/Edit 毎） | Timestamp, Fire id, Sensor ID, Stage slug, Output path | `tools/aidlc-sensor.ts` `fire` |
| `SENSOR_PASSED` | センサーが完了し、findings なしを報告（加えて: tool-unavailable, script-error のフォールスルー —— Note 脚注参照） | Timestamp, Fire id, Sensor ID, Stage slug, Output path, Duration ms | `tools/aidlc-sensor.ts` `fire` |
| `SENSOR_FAILED` | センサーが完了し findings を報告。詳細ファイルを `aidlc-docs/.aidlc-sensors/<stage-slug>/<sensor-id>-<fire-id>.md` に書く | Timestamp, Fire id, Sensor ID, Stage slug, Output path, Detail path, Findings count | `tools/aidlc-sensor.ts` `fire` |
| `SENSOR_BUDGET_OVERRIDE` | センサーが設定上限（レジストリ / バインディング / 深度由来の三層上限モデルに従う）を超え、終了またはスキップされた | Timestamp, Fire id, Sensor ID, Stage slug, Output path, Cap layer, Cap value, Observed value | `tools/aidlc-sensor.ts` `fire` |
| `GUARDRAIL_LOADED` | ガードレールローダがアクティブなワークフローのスコープ階層ガードレール集合を解決（org → project → phase → stage）。doctor のペアカバレッジ確認はこのイベントから読む | Timestamp, Scope, Path, Rule count | `tools/aidlc-utility.ts` |

> `SENSOR_PASSED` の `Note` フィールドはオプション。センサー毎スクリプトの基盤バイナリが PATH にないとき `tool-unavailable` を持つ（advisory PASS であり失敗ではない）。spawn 失敗 / 非ゼロ終了 / 不正JSON / 詳細書き込み失敗の経路では `script-error: <reason>` を持つ。ペア相関は `Fire id` による（`SENSOR_FIRED` から終端行へそのまま反映）。PostToolUse Write/Edit フックが同一センサー＋ステージ＋パスの組をステージ内で複数回発火するとき、`Output path` だけでは曖昧性を解消できない。

> **`Fire id` でペアを取れ。監査行のインデックスではない。** PostToolUse Write/Edit フックは、単一のツール呼び出しを4つの並列センサー発火（一致ステージ上の適用可能センサー毎に1つ）へファンアウトしうる。終端行は spawn 所要時間で交錯する —— 200ms の linter は 4s の tsc より先に終わる —— ため `findAllEvents("SENSOR_FIRED")[i]` はインデックスで `findAllEvents("SENSOR_PASSED")[i]` とペアにならない。監査をたどる消費者（`sensor_firings[]` の生成者、doctor、designer）は、8桁16進の `Fire id` 相関子で終端行を FIRED 行へ突合しなければならない。ディスパッチャは任意のファンアウト＋交錯でもこのペアリングが O(1) であり続けるよう、まさにこのために全行に `Fire id` を発火する。

### Learning Loop（3イベント）

stage-protocol §13（Learnings Ritual）が発火する。runtime-graph コンパイルは、承認直後のステージの memory.md が4つの標準見出しの下に非空エントリを1つも持たないとき `MEMORY_EMPTY` を発火する。learning-gate ツールは、ユーザーが提示された学びまたは自由記述の学びを保持したとき `RULE_LEARNED` を発火し（学び IS a practice —— ルーティング先見出しの下に `{project,team}.md` のプラクティス行として着地する）、学びがセンサーバインディングをインストールするとき `SENSOR_PROPOSED` を発火する（manifest ＋ 発生元ステージの `sensors:` frontmatter）。doctor は経時的に `MEMORY_EMPTY` 行を読み、ステージ横断で体系的に diary がスキップされていないか検出する。

| Event | When | Required Fields | Emitter |
|-------|------|-----------------|---------|
| `MEMORY_EMPTY` | ステージ承認が runtime-graph コンパイルを誘発し、当該ステージの memory.md が §13 の4見出しのいずれにも非空エントリを持たなかった | Timestamp, Stage | `tools/aidlc-runtime.ts compile` |
| `RULE_LEARNED` | learning ゲートが、保持された学びを `{project,team}.md` のルーティング先見出しの下にプラクティス行として永続化した | Timestamp, Stage, Candidate-ID, Destination, Heading, Source | `tools/aidlc-learnings.ts persist` |
| `SENSOR_PROPOSED` | learning ゲートが project 層のセンサー manifest を雛形生成し、発生元ステージの `sensors:` frontmatter にバインドした | Timestamp, Stage, Candidate-ID, Sensor ID, Manifest path, Matches, Destinations, Source | `tools/aidlc-learnings.ts persist` |

### Swarm（6イベント）

6つの swarm イベントはすべて swarm レフェリー `aidlc-swarm.ts` から発火する —— コンダクターが参照する決定論的な評決面である。レフェリーはステートレス（イテレーションカウンタなし）: `prepare` は Unit 毎の worktree を fork し `SWARM_STARTED` を発火する（コンダクターが loud な格下げを報告したときは `SWARM_DEGRADED` も）。`finalize` はコンダクターが収束したと主張する集合を再検証し、本物の合格をシリアライズしてマージし、Unit 毎のペア（`SWARM_UNIT_CONVERGED` / `SWARM_UNIT_FAILED`）、失敗 Unit 毎のバトン行（`SWARM_BATON_RETURNED`）、バッチ集計（`SWARM_COMPLETED`）を発火する。`check` サブコマンドは何も発火しない —— コンダクターのリトライ判断に資する advisory な評決である。エンジンは読み取り専用でコンダクターは監査イベントを発火しないため、決定論的ツールが swarm 分類の全体を所有する。ループとその上限はドライバ（ultracode スクリプトの `for` 上限、またはサブエージェント floor のハーネス上限）に存在しレフェリーにはないため、Unit 毎の行は `Iterations` / `Cap value` フィールドを持たない —— 記録すべきカウンタがない。

| Event | When | Required Fields | Emitter |
|-------|------|-----------------|---------|
| `SWARM_STARTED` | swarm レフェリーの `prepare` が依存関係でつながった Unit のバッチを fork した | Timestamp, Batch number, Unit names, Concurrency cap | `tools/aidlc-swarm.ts` |
| `SWARM_UNIT_CONVERGED` | swarm Unit が `finalize` ゲートで green（かつ改竄なし）に再検証された | Timestamp, Batch number, Unit name | `tools/aidlc-swarm.ts` |
| `SWARM_UNIT_FAILED` | swarm Unit が `finalize` 再検証に失敗（未主張、主張したが red、または改竄） | Timestamp, Batch number, Unit name, Reason | `tools/aidlc-swarm.ts` |
<!-- Reason for a CLAIMED-but-red / tampered unit is always the tool's own verdict (`error`); for a DECLINED (unclaimed) unit it is the conductor's typed attribution via `finalize --reasons` (`unsatisfiable` / `budget-exhausted` / `cap-exhausted`, defaulting to `cap-exhausted`) — the tool records the conductor's knowledge call, it does not judge unsatisfiability itself (D-I). -->
| `SWARM_BATON_RETURNED` | swarm Unit が、オーケストレーター仲介の協調のためコンダクターへバトンを返した | Timestamp, Batch number, Unit name, Reason | `tools/aidlc-swarm.ts` |
| `SWARM_COMPLETED` | バッチ内の全 Unit が完了（収束または失敗）。バッチをクローズ | Timestamp, Batch number, Converged count, Failed count | `tools/aidlc-swarm.ts` |
| `SWARM_DEGRADED` | `AIDLC_USE_SWARM=1` が要求されたが Workflow ツールが利用不可だったため、コンダクターがサブエージェント floor を実行した（loud-degrade） | Timestamp, Batch number, Requested driver, Fallback driver | `tools/aidlc-swarm.ts` |

## フック生成フォーマット

イベントを発火するフックは、オーケストレーター駆動の発火と同じCLIを使う: `bun .kiro/tools/aidlc-audit.ts append EVENT --field Key=Value`。フック発火イベントは第一級の分類メンバ（`ARTIFACT_CREATED`, `ARTIFACT_UPDATED`, `SUBAGENT_COMPLETED`, 全 `SESSION_*`）であり、もはや別個の「自由形式フックエントリ」フォーマットは存在しない。`cwd` にアクティブなワークフローがないフックは no-op である。session イベントはワークフローが存在するときのみ、そのワークフローの audit.md に追記される。

## フォーマット標準

- すべてのタイムスタンプ: ISO 8601 形式（YYYY-MM-DDTHH:MM:SSZ）
- エントリ毎に `date -u +"%Y-%m-%dT%H:%M:%SZ"` で新しいタイムスタンプを生成する（ツールは自動で行う）
- 追記専用 —— 既存エントリを変更・削除してはならない
- 機微データ（認証情報, PII, シークレット）を含めない
- 人間の判断はそのまま記録する —— 要約してはならない

## エントリフォーマット

### 標準フォーマット
```
## [Event Heading]
**Timestamp**: [ISO timestamp]
**Event**: [Event type from table above]
**Stage**: [Stage slug — optional, context-dependent]
**Details**: [Event-specific content]

---
```

### エラーフォーマット
```
## Error: [Brief Description]
**Timestamp**: [ISO timestamp]
**Severity**: [Critical/High/Medium/Low]
**Type**: [Parse error/Missing artifact/State corruption/Validation failure]
**Description**: [What went wrong]
**Resolution**: [Action taken]

---
```

### リカバリフォーマット
```
## Recovery: [Brief Description]
**Timestamp**: [ISO timestamp]
**Issue**: [What triggered recovery]
**Steps**: [Numbered recovery actions]
**Outcome**: [Successful/Partial/Failed]

---
```
