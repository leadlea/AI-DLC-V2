---
slug: delivery-planning
phase: inception
execution: ALWAYS
condition: 常に実行する — Inception の総仕上げ（capstone）ステージであり、Construction と Operation 向けの詳細な実行プランを生成する
lead_agent: aidlc-delivery-agent
support_agents:
  - aidlc-architect-agent
mode: inline
produces:
  - bolt-plan
  - team-allocation
  - risk-and-sequencing-rationale
  - external-dependency-map
  - delivery-planning-questions
consumes:
  - artifact: requirements
    required: true
  - artifact: stories
    required: false
  - artifact: mockups
    required: false
  - artifact: components
    required: true
  - artifact: unit-of-work
    required: true
  - artifact: unit-of-work-dependency
    required: true
  - artifact: unit-of-work-story-map
    required: false
  - artifact: team-practices
    required: false
requires_stage:
  - units-generation
sensors:
  - required-sections
  - upstream-coverage
scopes:
  - enterprise
  - feature
  - mvp
  - workshop
inputs: All Inception artifacts (requirements, stories, mockups, architecture, units)
outputs: bolt-plan.md, team-allocation.md, risk-and-sequencing-rationale.md, external-dependency-map.md, delivery-planning-questions.md (under this stage's record dir, engine-resolved)
---

# Delivery Planning（デリバリープランニング）

必須: 承認ゲート、質問フォーマット、完了メッセージについては stage-protocol.md に従うこと。

## 手順

### Step 1: エージェントペルソナの読み込み

aidlc-delivery-agent のペルソナを `agents/aidlc-delivery-agent.md` から、知識を `.kiro/knowledge/aidlc-delivery-agent/` から読み込む。
ビルド順序の検証のために aidlc-architect-agent を読み込む。

### Step 2: 先行コンテキストの読み込み

Inception フェーズの全成果物を読む:
- requirements を `<record>/inception/requirements-analysis/` から
- user stories を `<record>/inception/user-stories/` から
- application design を `<record>/inception/application-design/` から
- units を `<record>/inception/units-generation/` から
- team formation を `<record>/ideation/team-formation/` から（存在する場合）

**practices-discovery が実行済みの場合**、`.kiro/steering/aidlc-team.md` を `extractMarkdownSection` 経由で読み、Bolt 計画に影響する3つのセクションを取得する:
- `## Branching` — Construction の worktree における base/target ブランチとマージ戦略
- `## Walking Skeleton` — 最初の Bolt を最小のエンドツーエンドスライス（ゲート付き、ユーザー承認を別途要する）にするか、通常の Bolt にするか
- `## Deployment` — Bolt の並列実行 vs 直列実行の方針と承認ゲートの選好

これらの affirm 済み（チームが確認した）実践を `bolt-plan.md` の作成時に用いる。`aidlc-team.md` が空の場合（practices-discovery をスキップ）、`rules/aidlc-org.md` のスコープ既定にフォールバックする。

### Step 3: 明確化のための質問の生成

このステージは Bolt シーケンス——Construction を通して Unit of Work を実行する順序——を計画する。2.7 は依存 DAG（トポロジー）を生成し、2.8 はその中を通る経路を選ぶ。経済的価値は DAG からは導けない——それは人間による価値判断である。

**このステージの定義:**
- **Bolt** — `stage-protocol.md` の用語集に従う:「Construction 内のデプロイ可能な作業単位——ステージ 3.1–3.7 を1回通過するもの」。1つの Bolt は1つ以上の Unit of Work を包含し、Construction の各ステージを1回通る。
- **Confidence hypothesis（確信仮説）** — その Bolt を出荷することで検証または反証される観測可能な振る舞い（例:「1k-rps 負荷下でレイテンシが 200ms 未満を維持する」「ユーザーがサポートチケットなしでサインアップを完了する」「イベントパイプラインが 10倍のバーストに耐える」）。
- **WSJF**（Reinertsen / SAFe） — Weighted Shortest Job First。シーケンススコア =（ユーザー・ビジネス価値 + 時間的緊急度 + リスク低減価値）÷ ジョブサイズ。スコアが高いものから先に出荷する。
- **Walking skeleton（ウォーキングスケルトン）**（Cockburn） — 最初の Bolt は、アーキテクチャが機能することを証明する、全アーキテクチャ層に触れる最小のエンドツーエンドスライスである。機能は後続の Bolt で追加する。

`<record>/inception/delivery-planning/delivery-planning-questions.md` を質問とともに作成する。戦略的な質問（プロジェクトごとに1つの回答）:

- どのシーケンシングヒューリスティックを適用するか: risk-first、value-first、walking-skeleton-first、hybrid のいずれか。hybrid の場合、どのヒューリスティックをどの Bolt に適用するか明記する。
- WSJF 形式のスコアリングモデルを使うか。使う場合、リスク・価値・ジョブサイズの重み付けは。
- Bolt の粒度は何か——1 Bolt あたり1 Unit、関連する Unit を束ねて1 Bolt、それとも Unit をまたぐ薄いスライスか。
- 複数の Bolt を Construction で並列実行できるか、それともパイプラインは厳密に直列か。
- 外部依存（API、データの可用性、承認、外部チームの引き継ぎ）はあるか。ゲート対象の各項目について、所有者・リードタイム・どの Bolt をブロックするか・緩和策／回避策を捕捉する。
- 最も早く取り組むべき主要リスク項目は何か。

Bolt ごとの質問（aidlc-delivery-agent が成果物生成中にこれらをループし、計画内の Bolt ごとに1セットの回答を得る）:

- この Bolt はどの Unit of Work を束ねるか。
- この Bolt は walking skeleton か。そうなら、どのアーキテクチャ層を証明するか。
- この Bolt の Definition of Done は何か。
- この Bolt の confidence hypothesis は何か——出荷することで何を証明するか。
- どの mob（チーム）がこの Bolt を所有するか。（1.5 が実行された場合は 1.5 のチームを参照する。1.5 が SKIP の場合——mvp、workshop——は全 Bolt を aidlc-developer-agent に既定で割り当てる。）

NOTE: Bolt シーケンシングは経済的なものであり、トポロジー的なものではない。risk-first または walking-skeleton-first の論拠が正当化する場合、Bolt 順序は 2.7 のトポロジカル順序から逸脱してよい。逸脱は `risk-and-sequencing-rationale.md` に捕捉しなければならない。

NOTE: このステージは Bolt シーケンスを計画する。どの AIDLC ステージをどの深度で実行するかは決定しない——それは `/aidlc` スキルのスコープ選択が扱う。

stage-protocol.md の質問フローに従う。

### Step 4: 回答の収集と分析

選ばれた Bolt シーケンスが 2.7 の依存 DAG を尊重しているか検証する（aidlc-architect-agent の入力を得て）。トポロジカル順序からの逸脱があればフラグを立て、rationale 成果物で正当化できるようにする。

### Step 5: 成果物の生成

`<record>/inception/delivery-planning/` に4つの成果物を作成する:

- `bolt-plan.md` — 順序付けられた Bolt のシーケンス。各 Bolt エントリ: 含まれる Unit of Work、該当する場合は walking-skeleton マーカー、その Bolt の Definition of Done、confidence hypothesis（「この Bolt を出荷すると何が証明されるか」）、想定されるデモ。
- `team-allocation.md` — Bolt とチーム（mob）の割り当て。1.5 が実行された場合は 1.5 のチームを参照する（enterprise、feature）。1.5 が SKIP の場合（mvp、workshop）は、全 Bolt が aidlc-developer-agent（AI）によって実行されると記す。チーム数 > 1 の場合、これは Program Board に相当する。
- `risk-and-sequencing-rationale.md` — Bolt 順序の背後にある理由: WSJF 形式のスコアリング、risk-first の論拠、walking-skeleton-first の論拠、または value-first の論拠。用いたヒューリスティック（Cohn、Reinertsen CD3、または SAFe WSJF）を参照する。
- `external-dependency-map.md` — ゲート対象の項目（外部 API、データ可用性の時間枠、承認のリードタイム、外部チームの引き継ぎ）を、それらを消費する Bolt に対応付ける。完全に AI で完結する場合は軽量または空でよい。

### Step 6: フェーズ境界の検証

Inception → Construction の検証チェックを実行する:
- Requirements → Stories → Architecture の整合
- すべての story が requirements にトレースできる
- architecture がすべての story をカバーしている
- 結果を `<record>/verification/phase-check-inception.md` に書き出す

### Step 7: 状態の更新

`<record>/aidlc-state.md` で delivery-planning を `[x]` completed にする。
Lifecycle Phase を CONSTRUCTION に更新する。

### Step 8: 完了の提示と承認の要求

完了絵文字: :calendar:
レビュー経路: `<record>/inception/delivery-planning/`
承認ゲート: Approve（Construction へ進む）／ Request Changes。

## Sensors

このステージの出力は `<record>/inception/delivery-planning/` 配下のmarkdown成果物である。

インポートされたセンサーがそれらの出力を検査する:

- **`required-sections`** は、出力がレジストリ既定（H2見出し2個以上）を含むか検証する。失敗時: 見出し不足で `SENSOR_FAILED` が発火し、詳細が `<record>/.aidlc-sensors/<stage-slug>/required-sections-<iso>.md` に書き出される。
- **`upstream-coverage`** は、出力の散文がこのステージの `consumes:` frontmatter に宣言された各成果物を参照しているか検証する。失敗時: 上流参照の不足で `SENSOR_FAILED` が発火し、参照されていない各成果物を列挙する（このステージは `requirements`、`stories`、`mockups`、`components`、`unit-of-work`、`unit-of-work-dependency`、`unit-of-work-story-map`、`team-practices` を consume する）。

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
