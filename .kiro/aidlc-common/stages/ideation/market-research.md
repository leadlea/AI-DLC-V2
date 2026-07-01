---
slug: market-research
phase: ideation
execution: CONDITIONAL
condition: イニシアチブが対外的な市場ポジショニング、または build-vs-buy（自社開発か購入か）の検討を伴う場合に実行する。社内ツール、バグ修正、リファクタリングの場合はスキップする。
lead_agent: aidlc-product-agent
support_agents: []
mode: inline
produces:
  - competitive-analysis
  - market-trends
  - build-vs-buy
  - market-research-questions
consumes:
  - artifact: intent-statement
    required: true
requires_stage:
  - intent-capture
sensors:
  - required-sections
  - upstream-coverage
scopes:
  - enterprise
  - feature
inputs: Intent statement from intent-capture stage
outputs: competitive-analysis.md, market-trends.md, build-vs-buy.md, market-research-questions.md (under this stage's record dir, engine-resolved)
---

# Market Research & Competitive Analysis（市場調査と競合分析）

必須: 承認ゲート、質問フォーマット、完了メッセージについては stage-protocol.md に従うこと。

## 手順

### Step 1: エージェントペルソナの読み込み

aidlc-product-agent のペルソナを `agents/aidlc-product-agent.md` から、知識を `.kiro/knowledge/aidlc-product-agent/` から読み込む。

### Step 2: 先行コンテキストの読み込み

- intent statement を `<record>/ideation/intent-capture/` から読む
- イニシアチブの市場に関連する側面を特定する

### Step 3: 明確化のための質問の生成

`<record>/ideation/market-research/market-research-questions.md` を作成し、次の質問を記述する:
- 市場に存在する競合製品や競合ソリューションは何か？
- それらの強み・弱み・価格モデルは何か？
- 関連する業界トレンドや規制の変化は何か？
- 顧客が当然備わっているべきと考える要素（table-stakes）と、差別化要素は何か？
- 社内向けイニシアチブの場合: 既存ツール、SaaS製品、オープンソースの代替手段はあるか？
- build-vs-buy-vs-partner（自社開発・購入・提携）の判断軸は何か？
- どの市場規模、または到達可能なオーディエンスを狙うか？

stage-protocol.md の質問フロー（Guide Me / Edit File / Chat）に従う。

### Step 4: 回答の収集と分析

すべての回答に対して曖昧性検出と矛盾分析を実行する。

### Step 5: 成果物の生成

回答と調査に基づいて、競合分析、市場トレンドレポート、build-vs-buy 評価、差別化戦略ブリーフを作成する。

### Step 6: 状態の更新

`<record>/aidlc-state.md` で market-research を `[x]` completed にする。

### Step 7: 完了の提示と承認の要求

完了絵文字: :bar_chart:
レビュー経路: `<record>/ideation/market-research/`
標準の承認ゲート（Approve / Request Changes）。

## Sensors

このステージの出力は `<record>/ideation/market-research/` 配下のmarkdown成果物である。

インポートされたセンサーがそれらの出力を検査する:

- **`required-sections`** は、出力がレジストリ既定（H2見出し2個以上）を含むか検証する。失敗時: 見出し不足で `SENSOR_FAILED` が発火し、詳細が `<record>/.aidlc-sensors/<stage-slug>/required-sections-<iso>.md` に書き出される。
- **`upstream-coverage`** は、出力の散文がこのステージの `consumes:` frontmatter に宣言された各成果物を参照しているか検証する。失敗時: 上流参照の不足で `SENSOR_FAILED` が発火し、参照されていない各成果物を列挙する（このステージは `intent-statement` を consume する）。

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
