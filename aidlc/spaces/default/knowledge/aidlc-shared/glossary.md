# AI-DLC 日本語化 用語集・翻訳ガイドライン

このファイルは、AI-DLCハーネス本体（`.kiro/` 配下）を日本語で磨き上げるための
チーム共通リファレンス。目的は2つ。

1. **訳語のブレを防ぐ**（英→日 対訳表）
2. **エンジンを壊す翻訳を防ぐ**（DO NOT TRANSLATE 凍結リスト）

ハーネスは決定論的ステートマシンであり、特定の文字列を機械的に照合する。
散文（人間向け説明）は訳してよいが、**機械トークンは1文字も変えてはいけない**。

---

## 0. 大原則（3行）

- 散文は訳す。機械トークンは凍結する。判断に迷ったら凍結する。
- 各バッチ翻訳後に必ず `bun .kiro/tools/aidlc-utility.ts doctor` を実行し、回帰を確認する。
- 凍結トークンを訳語化したい場合は「コード側（.ts/.json）と同時に」変える。markdownだけ訳すと壊れる。

---

## 1. DO NOT TRANSLATE（凍結リスト＝翻訳禁止）

以下は実コードが文字列等価比較・正規表現・JSON.parse で照合する。**英語表記のまま固定**。

### 1.1 stageスラッグ（32個 / ファイル名stemと一致必須）
```
workspace-scaffold  workspace-detection  state-init
intent-capture  market-research  feasibility  scope-definition
team-formation  rough-mockups  approval-handoff
reverse-engineering  practices-discovery  requirements-analysis
user-stories  refined-mockups  application-design  units-generation
delivery-planning  functional-design  nfr-requirements  nfr-design
infrastructure-design  code-generation  build-and-test  ci-pipeline
deployment-pipeline  environment-provisioning  deployment-execution
observability-setup  incident-response  performance-validation
feedback-optimization
```
ファイル名（`<slug>.md`）も凍結。スキル名 `aidlc-<slug>` も同様。

### 1.2 scope名（9個）
```
bugfix  enterprise  feature  infra  mvp  poc  refactor  security-patch  workshop
```

### 1.3 scope検出キーワード（英単語のまま凍結。和訳すると検出が壊れる）
| scope | keywords |
|---|---|
| bugfix | fix, bug, broken |
| poc | proof of concept, prototype, poc, spike |
| infra | infrastructure, deploy, infra |
| mvp | mvp, minimum viable |
| refactor | refactor, clean up, simplify |
| security-patch | security, CVE, vulnerability, patch |
| workshop | workshop, lab, training |
| enterprise | （なし） |
| feature | （なし） |

### 1.4 frontmatterキー名（stageファイル）
```
slug  phase  execution  condition  lead_agent  support_agents  mode
produces  consumes  requires_stage  sensors  scopes  reviewer
reviewer_max_iterations  inputs  outputs  for_each  workspace_requires
```
予約キー（使用するとエラー）: `when  on_failure  blocks_on  timeout  retry`

### 1.5 enum値（凍結）
- phase: `initialization  ideation  inception  construction  operation`
- execution: `ALWAYS  CONDITIONAL`
- mode: `inline  subagent  agent-team`
- conditional_on: `brownfield  greenfield`
- depth / testStrategy: `Minimal  Standard  Comprehensive`

### 1.6 sensor
- frontmatterキー: `id  kind  command  default_severity  description  category  matches  input_schema  output_schema  timeout_seconds`
- 固定値: `kind: deterministic` / `default_severity: advisory`
- sensor id（= ファイル名 `aidlc-<id>.md`）: `required-sections  upstream-coverage  linter  type-check`
- 出力JSONキー: `pass  h2_count  headings  findings_count  edge_block  template  template_expected  template_missing  config_warning`
- edge_block状態値: `ok  absent  malformed  cyclic` / template状態値: `applied  ineligible`

### 1.7 agent名（14個）
```
aidlc  aidlc-product-agent  aidlc-architect-agent  aidlc-design-agent
aidlc-delivery-agent  aidlc-aws-platform-agent  aidlc-compliance-agent
aidlc-developer-agent  aidlc-pipeline-deploy-agent  aidlc-quality-agent
aidlc-devsecops-agent  aidlc-operations-agent  aidlc-product-lead-agent
aidlc-architecture-reviewer-agent
```
予約擬似agent: `orchestrator`（SKILL.mdでは `(orchestrator)` 表記）

### 1.8 agents/*.json のキー・機能値
- キー: `name  description  prompt  tools  allowedTools  toolsSettings  allowedCommands  deniedCommands  allowedPaths  trustedAgents  resources  model  hooks  $schema`
- tool名: `fs_read  fs_write  execute_bash  todo_list  thinking  subagent`
- `allowedCommands`/`deniedCommands`の正規表現、`allowedPaths`のパス、`resources`のURI、`model`値（`claude-opus-4.8`）は凍結
- ※ `description` と `prompt` の**本文（散文）は翻訳可**

### 1.9 artifact名（produces/consumes の値 = ファイル名stem）
`intent-statement  requirements  stories  scope-document  components
services  decisions  architecture  component-inventory  technology-stack
unit-of-work-dependency` など、`stage-graph.json` の produces 全件。X→X.md 規約で
ファイル名に直結するため凍結。

### 1.10 状態・監査・ディレクティブの固定トークン
- チェックボックス字形: `[ ]  [-]  [?]  [R]  [x]  [S]`
- 状態語: `pending  in-progress  awaiting-approval  revising  completed  skipped`
- 状態ファイルのフィールド名: `Status  Active Agent  Current Stage  Next Stage  Last Completed Stage  Completed  Lifecycle Phase  Construction Autonomy Mode`、Status値: `Running  Completed`
- ステータス値: `EXECUTE  SKIP`
- 監査イベント名: `GATE_APPROVED  STAGE_STARTED  WORKFLOW_COMPLETED  PHASE_COMPLETED  PHASE_VERIFIED  SENSOR_FIRED  SENSOR_FAILED  BOLT_STARTED  BOLT_COMPLETED  BOLT_FAILED  AUTONOMY_MODE_SET  ERROR_LOGGED  AUDIT_MERGED` ほか
- ディレクティブkind: `run-stage  dispatch-subagent  invoke-swarm  ask  print  error  done  parked  present-gate`
- 回答タグ: `[Answer]:`（`<slug>-questions.md` ファイル名規約も凍結）
- YAMLエッジブロック: ` ```yaml ` フェンス内の `units:` / `depends_on:` / `name:` キー

### 1.11 SKILL.md の自動生成領域
`<!-- BEGIN: ... -->` 〜 `<!-- END ... -->` で囲まれた **scope grid 表** と **Stage Graph 表** は
ツールが生成し、doctorがdrift check（`scope-table --check`, `graph compile --check`）する。
**手編集禁止**。表セル内のslug/agent名/scope名/EXECUTE/SKIPは凍結。

---

## 2. 翻訳してよい層（散文）

- stageファイル（`.kiro/aidlc-common/stages/**/*.md`）の**frontmatter以下の本文**
- stage frontmatter の `condition:` の**値**（例: "Execute when ..." → "新規コンポーネントが必要な場合に実行する"）
- scopeファイル（`.kiro/scopes/aidlc-*.md`）の**本文**と frontmatter `description:` の値
- knowledge（`.kiro/knowledge/**/*.md`）の本文
- agentペルソナ（`.kiro/agents/*.md`）の本文、agents/*.json の `description`/`prompt` 本文
- skills（`.kiro/skills/*/SKILL.md`）の説明文（※自動生成テーブルのセルは除く）
- protocols（`.kiro/aidlc-common/protocols/*.md`）の本文
- H2見出し（`## `）: 現状テンプレート0個のため翻訳可（required-sectionsはH2が2個以上かのみ判定）。
  **注意**: 将来テンプレート（`memory/templates/<artifact>.md`）を作る場合、テンプレ側の `## 見出し` と
  stage出力の `## 見出し` がバイト一致必須になる。その時はテンプレと出力を同時更新する。

---

## 3. 訳語 対訳表（ブレ防止 / 散文中の用語統一）

機械トークンは英語のまま残し、説明文中で初出時に和訳を併記する方針。

| 英語 | 日本語（推奨） | 備考 |
|---|---|---|
| stage | ステージ | スラッグは英語のまま |
| phase | フェーズ | enum値は英語のまま |
| scope | スコープ | scope名は英語のまま |
| gate / approval gate | ゲート / 承認ゲート | |
| conductor | コンダクター（指揮役） | |
| orchestrator / engine | オーケストレーター / エンジン | |
| directive | ディレクティブ（指示） | kindは英語のまま |
| sensor | センサー | idは英語のまま |
| artifact | 成果物（アーティファクト） | 名前は英語のまま |
| lead agent | 主担当エージェント | |
| support agent | 補助エージェント | |
| reviewer | レビュア | |
| greenfield / brownfield | 新規開発 / 既存改修 | enum値は英語のまま |
| Unit of Work | 作業単位（Unit of Work） | |
| Bolt | Bolt（実装バッチ） | コード上の語は英語のまま |
| walking skeleton | ウォーキングスケルトン | |
| audit trail | 監査証跡 | |
| record dir | レコードディレクトリ | パスは英語のまま |
| depth | 深度（depth） | Minimal/Standard/Comprehensive は英語のまま |
| test strategy | テスト戦略 | |
| feedforward / feedback | フィードフォワード / フィードバック | |
| intent | インテント（意図） | |
| space | スペース | |
| swarm / fan-out | スウォーム / ファンアウト | |
| drift check | ドリフトチェック | |
| guardrail | ガードレール | |
| brownfield scan | 既存コードスキャン | |

---

## 4. 翻訳の進め方（運用ルール）

1. **バッチ単位で訳す**（knowledge → stages/protocols → skills/agents/scopes → TS/JSON文字列）。
2. **stageファイルの `condition:` を訳したら、必ず再コンパイルする**（重要）:
   ```
   bun .kiro/tools/aidlc-graph.ts compile          # 翻訳をコンパイル済みグラフへ反映
   bun .kiro/tools/aidlc-graph.ts compile --check   # ドリフトが無いか確認（出力なし＝OK）
   ```
   コンパイル済み `stage-graph.json` は `condition:` のテキストを保持するため、
   ソースだけ訳すとドリフトする。**`doctor` 単体ではこのドリフトを検知できない**点に注意。
3. scopeファイルを訳したら、scope表のドリフトを確認:
   ```
   bun .kiro/tools/aidlc-utility.ts scope-table --check   # 出力なし＝OK
   ```
   （scopeの `description:` は HELP_TEXT 実行時表示のみで SKILL.md には埋め込まれない＝安全）
4. 各バッチの最後に必ず:
   ```
   bun .kiro/tools/aidlc-utility.ts doctor
   ```
   を実行し、`Schema validation` / `Graph references` / `Scope validation` /
   `Keyword overlap` / `Rule drift` が緑のままか確認する。
5. frontmatterは原則触らない。触るのは `condition:` と scopeの `description:` の値のみ。
6. コードブロック内のコマンド・パス・識別子は訳さない。
7. 迷ったら §1 を見る。§1 に該当すれば凍結。

---

## 5. ロールバック

英語版ベースラインは `.aidlc-i18n-backup/` に tarball で保全済み。
```
tar xzf .aidlc-i18n-backup/kiro-en-baseline-<timestamp>.tar.gz
```
で `.kiro` / `aidlc/spaces/default/memory` / `AGENTS.md` を英語版へ復元できる。
