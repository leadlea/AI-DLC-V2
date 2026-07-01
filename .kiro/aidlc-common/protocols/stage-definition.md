# ステージ定義フォーマット（Stage Definition Format）

このファイルは、`.kiro/aidlc-common/stages/` 配下の全ステージファイルの
形を定める正式な契約（authoritative contract）である。スキーマ（`stage-schema.ts`）、
YAMLパーサ（`lib.ts` 内の `parseStageFrontmatter`）、そして YAML ステージ
ファイルは、いずれもこの文書に対して実装される。

すべてのステージ `.md` の先頭にある YAML frontmatter が正本（authoritative）である。
ビルドステップ `bun aidlc-graph.ts compile` は YAML ソースから
`.kiro/tools/data/stage-graph.json` を再生成し、ランタイムは
`lib.ts:282-289` の変更されていない `loadStageGraph()` API を通じてコンパイル済み
JSON を読み込む。CIのドリフトチェック `aidlc-graph compile --check` は、
JSON が YAML から乖離した場合にビルドを失敗させる。

---

## ファイルレイアウト（File layout）

```yaml
---
# YAML frontmatter — 14 top-level authored fields
---

# [Stage Title]

MANDATORY: Follow stage-protocol.md for approval gates, question format,
and completion messages.

## Steps
# prose body — required, always populated

## Sensors
# reserved — parser tolerates absence; populated when the sensor subsystem ships

## Learn
# reserved — parser tolerates absence; populated when the loop-driver subsystem ships
```

---

## 記述フィールド（Authored fields）

トップレベルの記述フィールドは14個（加えて `consumes[]` のサブフィールドが3個）。
optional と記したもの以外はすべて必須。`stage-schema.ts` のスキーマは
この表をそのまま（verbatim）写したものである。

| Field | Type | Required | Enum / Constraint |
|-------|------|----------|--------------------|
| `slug` | string | yes | kebab-case; ファイル名のstemと一致しなければならない |
| `phase` | string | yes | `initialization` \| `ideation` \| `inception` \| `construction` \| `operation` （小文字） |
| `execution` | string | yes | `ALWAYS` \| `CONDITIONAL` |
| `condition` | string | yes | 自由記述。`ALWAYS` には常時実行の根拠を、`CONDITIONAL` には分岐条件を記述する |
| `lead_agent` | string | yes | agent slug。`loadAgents()` 経由で `.kiro/agents/*.md` に対して動的に検証される — ハードコードされた enum は無い |
| `support_agents` | string[] | yes | 空リスト可。各要素は有効な agent slug。散文の `Supporting Agents:` から改名（フォーマットのみの改名） |
| `mode` | string | yes | `inline` \| `subagent` \| `agent-team`。`inline` と `subagent` は稼働中。**`agent-team` は予約**であり、消費側が出荷されるまでどのステージも宣言しない。`mode` を読むオーケストレーターのコードは `agent-team` を明示的に扱わなければならない（最低限 "not yet implemented" を throw する） — デフォルトパスへフォールスルーしてはならない |
| `for_each` | string | optional | artifact slug。当該artifactのインスタンスごとに1回ステージを実行する。ワークフローごとに1回実行のステージでは省略する。Doctor は上流ステージがそのartifactを produce していることを検証する |
| `workspace_requires` | boolean | optional | デフォルト `false`。`true` は、intentごとのレコードディレクトリ配下の計画ドキュメントだけでなく、ワークスペースルートにソースコードを書き込まなければならないステージを示す。その場合、ステージ完了時のartifactガード（`aidlc-state.ts` の approve/advance/finalize/complete-workflow）は、ステージが完了する前に `aidlc/` ワークスペースツリーおよびハーネスディレクトリの外にあるファイルを要求する。`produces[]` のmarkdownだけを書きコードを書かなかったステージは拒否される。現在これを宣言しているのは `code-generation` のみ |
| `produces` | string[] | yes | 空可。小文字kebabのartifact名 — ルールおよび実レジストリツールについては [Artifact Vocabulary](../../../../docs/reference/16-artifact-vocabulary.md) を参照 |
| `consumes` | object[] | yes | 空可。各要素は `{artifact, required, conditional_on?}` |
| `consumes[].artifact` | string | yes per entry | 小文字kebab |
| `consumes[].required` | boolean | yes per entry | アクティブな計画にスコープされる。`true` は「producing ステージが実行されるなら、この consume は満たされなければならない」を意味し、そのartifactが常に存在するというグローバルな表明ではない。producer をスキップするスコープ（例: `units-generation` をスキップする `bugfix`）は、その consume を無意味（moot）にする。ステージ本体が graceful degradation を処理する。予約された `when:` プリミティブが、いずれ著者により豊かな述語を表現できるようにする |
| `consumes[].conditional_on` | string | optional | `brownfield` \| `greenfield`。無条件の consume では省略する — `always` 値は無い |
| `requires_stage` | string[] | yes | 空可。各要素は既知のステージ slug。2つの役割を持つ: (1) 意味上のデータ依存。(2) 意味的なつながりは無いが表示順が固定のステージのための表示順エッジ。計算される `display_order` への主要な入力 |
| `scopes` | string[] | optional | 各要素は、対応する `.kiro/scopes/aidlc-<name>.md` ファイルを持つ scope 名。あるscopeを指名すると、そのscope下でこのステージは EXECUTE になり、不在は SKIP を示す。scope メンバーシップ行列のステージ単位の転置 — `aidlc-graph compile` が各ステージの `scopes:` を読み、コンパイル済みの EXECUTE/SKIP グリッド（`tools/data/scope-grid.json`）を出力する。3つの initialization ステージは全scopeを指名する（常に EXECUTE）。不在と `[]` は同一に扱われる |
| `inputs` | string | yes | 人間向け散文（現状の `**Inputs**:` 行を保持） |
| `outputs` | string | yes | 人間向け散文（現状の `**Outputs**:` 行を保持）。**ランタイムでは非load-bearing** — エンジンはパス解決のために `outputs:` を決して読まない。emit 時にノードの `produces[]` の artifact 名を**アクティブなintentのレコードディレクトリ**に対して解決する（下記 "Artifact paths are engine-resolved" を参照）。`outputs:` は相対的な artifact 名（あるいは `<phase>/<stage>/<name>.md` の形）として記述する。ワークスペースルート（`aidlc-docs/…` や `aidlc/spaces/…`）をハードコードしてはならない — レコードがintentごとに再ルートされた瞬間に FALSE になってしまう |

---

## 計算フィールド（Computed fields、記述しない）

`stage-graph.json` に現れるが、YAML で記述するのではなくコンパイルステップで
導出される2つのフィールド。

| Field | Derivation |
|-------|------------|
| `display_order` | `<phase-prefix>.<sequence>`。フェーズ接頭辞: `initialization=0`, `ideation=1`, `inception=2`, `construction=3`, `operation=4`。シーケンス: このフェーズにフィルタした `requires_stage` エッジのトポロジカルソート、並列ステージは slug のアルファベット順でタイブレーク |
| `name` | slug のタイトルケース（ハイフン → スペース）、またはステージファイルの H1 見出し |

---

## 記述例（Worked example）

`scope-definition` ステージの YAML frontmatter。新しいステージを記述する際の
コピペ用テンプレートとして使うとよい。`stage-schema.ts` のスキーマは
同じ形に対して検証する。

```yaml
---
slug: scope-definition
phase: ideation
execution: ALWAYS
condition: Always executes — defines the scope boundary and prioritized backlog
lead_agent: aidlc-product-agent
support_agents:
  - aidlc-delivery-agent
mode: inline
produces:
  - scope-document
  - intent-backlog
  - scope-definition-questions
consumes:
  - artifact: intent-statement
    required: true
  - artifact: feasibility-assessment
    required: false
  - artifact: constraint-register
    required: false
requires_stage:
  - intent-capture
scopes:
  - enterprise
  - feature
  - mvp
inputs: Intent statement, feasibility assessment, constraint register
outputs: scope-document.md, intent-backlog.md, scope-definition-questions.md (under this stage's record dir, engine-resolved)
---
```

注意: `display_order` は無い（計算される）、`for_each` も無い（ステージは
ワークフローごとに1回実行 — フィールド省略）。`outputs:` 行は artifact を
ルート付きパスではなく相対的な**名前**として記す — ルートはエンジンが解決する（下記参照）。

---

## Artifact パスはエンジンが解決する（どのステージ `.md` もルートをハードコードしない）

ステージは相対的な artifact **名**（その `produces[]`）を emit する。エンジンは
ディレクティブのemit時に、それらを正規の書き込みパスへ**アクティブなintentのレコード
ディレクトリ**に対して解決する — `aidlc/spaces/<space>/intents/<YYMMDD>-<label>/<phase>/<stage>/<name>.md`
（ワークスペース化前のプロジェクトは初回タッチ時にこのレイアウトへ移行される — 移行後に
フラットルート解決パスは存在しない）。リゾルバは `aidlc-orchestrate.ts` の
`resolveArtifactPath` / `memoryPathFor` で、アクティブなintentの相対レコードディレクトリ
（`aidlc-lib.ts` の `relativeRecordDir`）と連結される。**どのステージ `.md` もワークスペース
ルートをハードコードしない** — `outputs:` frontmatter および "Create `…/…`" のような散文は
人間向けドキュメントにすぎない。エンジンはコンダクターに解決済みの `produces[]` パスを渡す。
ステージファイル内のルート付きパスのliteralは、振る舞いの契約ではなくドキュメントのバグと
みなすこと。

---

## 本体コンパートメント（Body compartments）

3つのコンパートメントを、この順序で宣言する。現在 populate されているのは
`## Steps` のみ。`## Sensors` と `## Learn` は、将来のリリースが populate する
予約された見出しスロットである。

| Compartment | Today | Future | Parser rule |
|-------------|-------|--------|-------------|
| `## Steps` | 必須、populate済み | 変更なし | 常に存在する |
| `## Sensors` | 予約、不在 | populate される（決定論的センサー） | パーサは不在を許容する |
| `## Learn` | 予約、不在 | populate される（ループドライバ、observerルール） | パーサは不在を許容する |

**本体構造ルール:** 既存の本体コンテンツはすべて `## Steps` の下にあり、
それ以外には無い。パーサは `## Sensors` と `## Learn` 見出しの不在を許容する。

---

## コンパイル + ドリフト不変条件（Compile + drift invariant）

`aidlc-graph compile` は全ステージの YAML ソースを読み、
`.kiro/tools/data/stage-graph.json` を再生成する。消費側は引き続き
`loadStageGraph()` 経由でコンパイル済み JSON を読む。

`aidlc-graph compile --check` はメモリ上でコンパイルを再実行し、チェックインされた
JSON と差分を取り、異なれば非ゼロで exit する。CIは変更ごとにこれを実行する。
チェックが通ればドリフトは起こり得ない。

`aidlc-graph` がこの契約を実装する。ライブラリとCLIについては、ハーネスツール
ディレクトリの `aidlc-graph.ts` を参照（8つのexport: loadGraph, producersOf,
consumersOf, topoSort, findCycles, subgraphForScope, validateScope,
artifactsRegistry。加えて compile、compile --check、7つのクエリサブコマンド）。

---

## 将来の拡張 — 予約名前空間（Future extensions — reserved namespace）

現在は稼働していないが、意図的に予約されているフィールド。どのステージも
これらを宣言せず、スキーマは未知のキーを拒否する。ここで命名しておくことで、
将来のコントリビュータの追加が、計画済みプリミティブと衝突するのを防ぐ。

| Key | Purpose |
|-----|---------|
| `when` | 散文の `condition` の構造化された代替。`consumes[].conditional_on` を置き換え、`consumes[].required` のscope認識セマンティクスを、より豊かな述語（例: `producer-in-plan`、`mode == brownfield`）へ一般化する |
| `on_failure` | 宣言的なエラー回復（jump-back、調整済み入力でのretry）。リビジョンのセマンティクスを `stage-protocol-recovery.md` の散文から移す |
| `blocks_on` | データ読み取りを伴わない完了依存。現状で過負荷な `requires_stage`（「あなたの出力を consume する」と「あなたの後に実行する」を混同している）を分割する |
| `timeout`, `retry` | 実行バジェット。ステージ frontmatter ではなく、センサーバインディングとループ設定に置く（Claude Code の task-API 設計を踏襲 — プリミティブレベルの retry/timeout は無い） |

予約名前空間パターンの先例:
`docs/reference/06-hooks-and-tools.md` は監査イベント名
`ERROR_LOGGED` と `RECOVERY_COMPLETED` を同じやり方で宣言している。

**`mode` の消費側契約:** `mode` フィールドを読むオーケストレーターのコードは
`agent-team` を明示的に扱わなければならない。最低限、"mode agent-team not
yet implemented" を throw すること。デフォルトの実行パスへフォールスルーしては
ならない — enum 拡張時の silent fallthrough は、レビューで指摘される既知の foot-gun である。

---

## 相互参照（Cross-references）

- `stage-protocol.md` — ランタイムの実行挙動（承認ゲート、質問フロー、状態追跡）。
  本仕様はファイルフォーマットを扱い、stage-protocol は挙動を扱う。
- `SKILL.md` — オーケストレーターのルーティングとディスパッチ。
- `docs/reference/15-stage-definition.md` — コントリビュータ向けの物語版（narrative counterpart）。
