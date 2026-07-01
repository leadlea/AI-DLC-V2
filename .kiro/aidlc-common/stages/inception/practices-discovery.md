---
slug: practices-discovery
phase: inception
execution: CONDITIONAL
condition: 鮮度維持のため常に再実行する。brownfield はエビデンス + reverse-engineering 成果物から発見する。greenfield は org.md の既定を用いた構造化された質問でユーザーに尋ねる。
lead_agent: aidlc-pipeline-deploy-agent
support_agents:
  - aidlc-quality-agent
  - aidlc-developer-agent
  - aidlc-devsecops-agent
mode: inline
produces:
  - team-practices
  - discovered-rules
  - evidence
  - practices-discovery-timestamp
consumes:
  - artifact: code-structure
    required: false
    conditional_on: brownfield
  - artifact: technology-stack
    required: false
    conditional_on: brownfield
  - artifact: dependencies
    required: false
    conditional_on: brownfield
  - artifact: code-quality-assessment
    required: false
    conditional_on: brownfield
  - artifact: architecture
    required: false
    conditional_on: brownfield
  - artifact: business-overview
    required: false
    conditional_on: brownfield
requires_stage:
  - state-init
  - reverse-engineering
sensors:
  - required-sections
  - upstream-coverage
scopes:
  - enterprise
  - feature
  - mvp
  - infra
  - workshop
inputs: <record>/aidlc-state.md + (brownfield) reverse-engineering's 8 artifacts
outputs: "team-practices.md, discovered-rules.md, evidence.md, practices-discovery-timestamp.md (4 artifacts under this stage's record dir, engine-resolved). On affirmation, content is promoted to the harness rule layer's aidlc-team.md and aidlc-project.md."
---

# Practices Discovery（プラクティス発見）

必須: 承認ゲート、質問フォーマット、完了メッセージについては stage-protocol.md に従うこと。

このステージは、チームの働き方——way of working、walking-skeleton の方針、テストの姿勢、デプロイ、コードスタイル——を発見し、affirmation（確認）ゲートで、affirm 済みの内容をワークフロー単位の監査証跡からチームが著作するハーネス設定（`.kiro/steering/aidlc-team.md` と `.kiro/steering/aidlc-project.md`）へ昇格させる。2軸設定モデルの両方の行に書き込む唯一のステージである。行をまたぐ書き込みを正当にするのは affirmation ゲートである。

## 手順

### Step 1: 条件の確認

`<record>/aidlc-state.md` を読み、プロジェクト種別を判定する:

- **Brownfield**: インタビューの前に Step 2（マルチエージェントのエビデンススキャン）を実行する。
- **Greenfield**: Step 2 をスキップする。インタビューは `aidlc-org.md` の既定を提案回答として用い、5つの実践領域すべてを尋ねる。

いずれの場合も、Step 3（インタビュー）と Steps 4-7 は常に実行する。

### Step 2: 発見（Brownfield のみ） — 並列マルチエージェントディスパッチ

オーケストレーターは、1つのアシスタントメッセージで4つの `Task` 呼び出しを発行する（並列バッチパターン。Construction の並列 Bolt ディスパッチを反映）。各エージェントは独立しており——相互のデータフローはないため、逐次ディスパッチには根拠がない。各エージェントは自身の KB を読み、エビデンスをスキャンし、所見を返す。

1. **aidlc-pipeline-deploy-agent**（lead） — `.kiro/knowledge/aidlc-pipeline-deploy-agent/branching-strategies.md` を読む。git 履歴（ブランチ名、マージパターン、寿命）、CI 設定、デプロイ頻度をスキャンする。返すもの: ブランチ戦略の一致、デプロイ頻度、環境トポロジー。

2. **aidlc-quality-agent** — テスト方法論についての KB を読む。テストフレームワークの選択、カバレッジツール、CI ゲート、テスト／コード比、最近のテストコミットをスキャンする。返すもの: テストの姿勢（TDD vs 事後）、カバレッジ下限、CI のブロック／警告挙動。

3. **aidlc-developer-agent** — コードパターンについての KB を読む。命名規約、層の分離（handlers/services/repositories）、エラーハンドリング（Result<T,E> vs 例外）、ファイル構成をスキャンする。返すもの: コードスタイルのルール、アーキテクチャ境界。

4. **aidlc-devsecops-agent** — CI/セキュリティについての KB を読む。リンティング設定、SAST/DAST ツール、シークレットスキャン、依存関係更新の自動化をスキャンする。返すもの: セキュリティの姿勢、lint/format ルール、サプライチェーン管理。

**ディスパッチの形**: 4つの `Task` 呼び出しを含む単一のアシスタントメッセージ。サブエージェントのペルソナと KB は自動的に読み込まれる——手動で注入してはならない。`<record>/aidlc-state.md` と関連する reverse-engineering 成果物を文脈として渡す。Step 3 へ進む前に4つの所見すべてを収集する。

### Step 3: インタビュー（常に）

5つの実践領域を浮かび上がらせる構造化された質問を提示する。各領域は `aidlc-team.md` のセクション見出しに1対1で対応する: Way of Working、Walking Skeleton、Testing Posture、Deployment、Code Style。

**Brownfield**: ギャップのみを尋ねる——Step 2 のエビデンスでは判定できなかった回答（例: walking-skeleton の方針はコードからはほとんど見えない。リスク許容度はチームの判断である）。エビデンスが決定的だった箇所は、Step 2 の所見から選択肢テキストを事前入力する。

**Greenfield**: 5つの実践領域すべてを尋ねる。提案回答テキストのソースとして `aidlc-org.md` のセクション内容を用いる。`aidlc-org.md` と `aidlc-team.md` は同じ Title Case の見出しセット（`## Way of Working`、`## Walking Skeleton`、`## Testing Posture`、`## Deployment`、`## Code Style`）を共有する——一致する見出しで `extractMarkdownSection` 経由で読む。

**再実行時の事前入力**: `aidlc-team.md` に affirm 済みの内容が既にある場合、各セクションを `extractMarkdownSection(content, "## Way of Working")` 等で読み、既存テキストを既定の選択肢として提示する。

各質問を提示する**前**に `bun .kiro/tools/aidlc-log.ts decision` でログする。ユーザーが応答した後、各回答を `bun .kiro/tools/aidlc-log.ts answer` でログする。

### Step 4: 統合

`<record>/inception/practices-discovery/` に4つの成果物を書く:

1. **team-practices.md** — 記述的、チームの語り口。`aidlc-team.md` の見出しに一致する5つのセクション（`## Way of Working`、`## Walking Skeleton`、`## Testing Posture`、`## Deployment`、`## Code Style`）。各セクションは Step 2 のエビデンス + Step 3 の回答を統合した、1〜3文の平易な散文。

2. **discovered-rules.md** — 矯正的、エージェント向け。2つのセクション: `## Mandated`（`ALWAYS …` 形式のルール）と `## Forbidden`（`NEVER …` 形式のルール）。1行に1ルール。ルールは、ユーザーが厳格な制約を表明したインタビュー回答から導く（例:「サービス境界をまたいで例外を投げることは決してない」→ `NEVER throw exceptions across service-layer boundaries`）。

3. **evidence.md** — エージェントごとの所見サマリー。何をスキャンし、何を推論し、何を尋ねたかを記録する。再実行のための鮮度トレイルを提供する。

4. **practices-discovery-timestamp.md** — 1行のみ: `Discovered: <ISO-8601 timestamp> at commit <hash>`。将来の doctor チェックが陳腐化判定に用いる。

4つの成果物を書いた後、`bun .kiro/tools/aidlc-state.ts practices-event --type discovered --field "Sources Scanned: <list>" --field "Drafts: team-practices.md, discovered-rules.md"` 経由で `PRACTICES_DISCOVERED` を発火する（このツールは監査発火をラップし、audit-first 不変条件に従ってイベントをツール所有のまま保つ）。

### Step 5: Affirmation ゲート

`stage-protocol.md` チェックリストへの準拠:

1. affirmation 質問の**前**に `bun .kiro/tools/aidlc-state.ts gate-start practices-discovery`。
2. affirmation 質問について `bun .kiro/tools/aidlc-log.ts decision`。
3. 構造化された質問が `team-practices.md` と `discovered-rules.md` をレビュー用に提示する。選択肢:
   - **Approve** — affirm 済みの内容を `.kiro/steering/aidlc-team.md` と `.kiro/steering/aidlc-project.md` へ昇格する（Step 6）。
   - **Edit-then-approve** — ユーザーが `<record>/inception/practices-discovery/` 内の成果物を修正し、その後このゲートへ再入する。
   - **Reject and rewrite** — ドラフトを破棄し、Step 2（brownfield の場合）を再実行するか Step 3 を再開する。
4. ユーザーが回答した後 `bun .kiro/tools/aidlc-log.ts answer`。
5. `bun .kiro/tools/aidlc-orchestrate.ts report --stage practices-discovery --result approved --user-input "<exact label>"`（または `bun .kiro/tools/aidlc-state.ts reject practices-discovery --feedback "<text>"`）——所有するツールを通して gate-approved/gate-rejected の監査イベントを自動発火する。

### Step 6: 昇格（Approve の場合のみ）

affirm 済みの内容を、ワークフロー単位の監査証跡からチームが著作するハーネス設定へ行をまたいで昇格する処理は、単一のツールサブコマンドへ委譲される。オーケストレーターは対象ファイルを直接読み書きしない——`aidlc-state.ts practices-promote` が read+splice+write をアトミックに行い、成功時に `PRACTICES_AFFIRMED`、失敗時に `PRACTICES_OVERRIDE` を発火する。これにより行をまたぐ書き込みは決定論的に保たれ、LLM の判断経路の外に置かれる。

実行する:

```
bun .kiro/tools/aidlc-state.ts practices-promote \
  --team-practices <record>/inception/practices-discovery/team-practices.md \
  --discovered-rules <record>/inception/practices-discovery/discovered-rules.md \
  --affirming-user "<user>"
```

このサブコマンドは:

- 両方のドラフトと両方の対象ファイル（`.kiro/steering/aidlc-team.md` と `.kiro/steering/aidlc-project.md`）を読む。入力のいずれかが欠けていれば、書き込み前に fail closed する。
- `aidlc-team.md` について: 5つのセクション（`## Way of Working`、`## Walking Skeleton`、`## Testing Posture`、`## Deployment`、`## Code Style`）それぞれに `replaceSection` を適用する。ドラフトに無いセクションは、ライブファイルのそのセクションを変更しない（部分的な再実行に有用）。
- `aidlc-project.md` について: ドラフトの `## Mandated` と `## Forbidden` セクションからルールを解析し、それぞれに `appendUnderHeading` を適用し、`(affirmed YYYY-MM-DD)` を刻印する。ルールは実行ごとに蓄積されるため、ここでは置換ではなく追記が正しい。
- `aidlc-project.md` を先に、`aidlc-team.md` を後に書く。
- 成功時に `PRACTICES_AFFIRMED`、失敗時に `PRACTICES_OVERRIDE`（失敗理由をフィールドに）を発火する。`PRACTICES_OVERRIDE` の場合、サブコマンドは非ゼロで終了する——オーケストレーターはこれを停止として扱うこと: Step 7 の状態更新へ進んではならない。ユーザーは失敗に対処した後 affirmation ゲートへ再入する。

### Step 7: 発火 + 状態の更新

Step 6 が成功した後（サブコマンドが `{"emitted":"PRACTICES_AFFIRMED",...}` を出力し 0 で終了する）:

1. `PRACTICES_AFFIRMED` は Step 6 のサブコマンドが既に発火している——再発火してはならない。
2. `<record>/aidlc-state.md` の `Practices Affirmed Timestamp` を `bun .kiro/tools/aidlc-state.ts set "Practices Affirmed Timestamp=NOW"` 経由で更新する（`NOW` リテラルは現在の ISO 8601 タイムスタンプに展開される。このフィールドは v7 状態テンプレートの一部）。
3. INCEPTION フェーズブロックで practices-discovery を `[x]` completed にする。

Step 6 が失敗した場合（サブコマンドが `PRACTICES_OVERRIDE` を発火し非ゼロで終了した場合）、Step 7 を完全に中止する。タイムスタンプを更新せず、ステージを完了にしない。ユーザーは失敗に対処した後ゲートへ再入する。

stage-protocol.md の完了テンプレートを使用する:
- 完了サマリーを伴うアナウンス
- 生成した4つの成果物 + 2つの行またぎ昇格先のサマリー
- レビュー経路: `<record>/inception/practices-discovery/` と `.kiro/steering/aidlc-team.md` と `.kiro/steering/aidlc-project.md`
- 選択肢付きの構造化された承認質問: Approve（Requirements Analysis へ進む）／ Request Changes

## Sensors

このステージの出力は `<record>/inception/practices-discovery/` 配下のmarkdown成果物である。

インポートされたセンサーがそれらの出力を検査する:

- **`required-sections`** は、出力がレジストリ既定（H2見出し2個以上）を含むか検証する。失敗時: 見出し不足で `SENSOR_FAILED` が発火し、詳細が `<record>/.aidlc-sensors/<stage-slug>/required-sections-<iso>.md` に書き出される。
- **`upstream-coverage`** は、出力の散文がこのステージの `consumes:` frontmatter に宣言された各成果物を参照しているか検証する。このステージは上流成果物を宣言していない。センサーは実行されるが、既定では未参照入力ゼロと報告する。

## Learn

このステージの実行中は、
`<record>/<phase>/<stage>/memory.md` に継続的なログを維持する（ステージ開始時に存在しなければ作成する）。
次の4つの標準見出しの下にエントリを追記する:

- **Interpretations** — ステージの散文が曖昧だった箇所で行った選択
- **Deviations** — ステージの散文から意図的に逸脱した箇所とその理由
- **Tradeoffs** — 検討した代替案と、その選択理由
- **Open questions** — 次回実行前に確認すべき事項や、不確実な文脈

各エントリは ISO 8601 タイムスタンプで記述する:
`- 2026-05-20T10:14:32Z — <要約>; <文脈>`

承認ゲートの前に memory.md を読み、候補を構造化された質問として提示する。
ユーザーが残す各エントリは、`stage-protocol.md` §13 に従って適切な
ハーネスの宛先へ書き込む——このステージファイルには決して書かない:

- 規範的ルール → `.kiro/steering/aidlc-phase-<phase>.md`（フェーズ単位）
  または `.kiro/steering/aidlc-<org|team|project>.md`（横断的）
- 検証チェック → 新しいマニフェスト `.kiro/sensors/aidlc-<id>.md`
  （capability descriptor のみ——`applies_to` は不要）。新しい id を
  該当ステージの `sensors: [...]` frontmatter リストに追加して配線する

何も浮上しない、またはユーザーがすべてスキップした場合は、ゲートへ進む。memory.md
ファイルはステージの恒久的な記録の一部として成果物ディレクトリに残る。

ステージファイルは不変のフレームワーク成果物である——この儀式はハーネスへ書き込み、
このファイルには書き込まない。次回このステージが実行されるとき、新しいルールと
センサーは自動的に読み込まれる。
