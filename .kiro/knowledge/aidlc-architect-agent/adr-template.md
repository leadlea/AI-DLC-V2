# アーキテクチャ決定記録（ADR）

## 目的
ADR は重要なアーキテクチャ上の決定、それを駆動した文脈、そして代替案の中からある選択肢を選んだことの帰結を記録する。アーキテクチャがなぜ現在の形になっているのかを説明する「決定の日誌」を作り出す。

## ADR を作成するタイミング

次のような決定のときに ADR を作成する。
- 一度実装すると元に戻すのが難しい（データベースの選択、API 契約、フレームワーク）
- 複数のチームやコンポーネントに影響する
- コスト、性能、セキュリティに大きな影響がある
- 議論があった — 意見の相違があったなら、その理由を文書化する必要がある
- 過去のアーキテクチャの方向性を変更する

次の場合は ADR を作成しない。
- 日常的な実装上の選択（変数名、コードフォーマット）
- 簡単に元に戻せる決定
- チームのガイドラインに既に文書化されている標準的な慣行

## ADR テンプレート

```markdown
# ADR-[NUMBER]: [Title - Short Descriptive Name]

## Status
[Proposed | Accepted | Deprecated | Superseded by ADR-XXX]

## Date
[YYYY-MM-DD]

## Context
What is the issue or situation that motivates this decision? Describe the forces
at play: technical constraints, business requirements, team capabilities, timeline
pressures, and any other factors influencing the decision.

Be specific. Include:
- What problem are we solving?
- What constraints exist (budget, timeline, team skill, compliance)?
- What quality attributes matter most (performance, security, maintainability)?
- What existing decisions or systems does this interact with?

## Decision
State the decision clearly and concisely. Use active voice:
"We will use PostgreSQL as the primary data store for the order management service."

Not: "It was decided that PostgreSQL might be a good option."

## Consequences

### Positive
- What becomes easier, faster, or better as a result of this decision?
- What risks are mitigated?

### Negative
- What becomes harder or more expensive?
- What new risks are introduced?
- What capabilities are foreclosed?

### Neutral
- What trade-offs are we accepting?
- What follow-up decisions will be needed?

## Alternatives Considered

### Alternative 1: [Name]
- Description: Brief explanation of this option
- Pros: What would this have given us?
- Cons: Why did we reject it?

### Alternative 2: [Name]
- Description: Brief explanation of this option
- Pros: What would this have given us?
- Cons: Why did we reject it?

## References
- Links to relevant RFCs, design documents, benchmark results, or discussions
```

## 採番規約

ゼロ埋めした連番を使う。
```
ADR-001-use-postgresql-for-orders.md
ADR-002-adopt-event-driven-integration.md
ADR-003-select-react-for-frontend.md
```

### 命名ルール
- 連番、決して再利用しない（廃止された場合でも）
- 番号の後ろに kebab-case の説明的なサフィックス
- 専用の `/docs/adr/` または `/architecture/decisions/` ディレクトリに保存する
- すべての ADR をステータスと一行要約付きで列挙する `index.md` を用意する

## ADR のライフサイクル

### Proposed
決定が議論中。ADR はレビューとフィードバックのために公開されたドラフト。プルリクエストやアーキテクチャレビュー会議に含める。

### Accepted
決定が承認され、従うべきもの。実装を進めてよい。承認日と承認者を記録する。

### Deprecated
決定はもはや関連しない — 適用先のシステムや機能が削除された。歴史的文脈のために ADR は残すが、明確に印を付ける。

### Superseded
新しい決定がこれを置き換えた。新しい ADR へリンクする。
```
## Status
Superseded by [ADR-015](./ADR-015-migrate-to-dynamodb.md)
```
置き換える側の ADR は元のものを参照すべきである。
```
## Context
This decision supersedes [ADR-003](./ADR-003-select-postgresql.md) because...
```

## ベストプラクティス

### 文章の質
- 文脈を持たない将来の読者に向けて書く — 決定がなされた後にチームへ加わった人を想定する
- WHAT だけでなく WHY に焦点を当てる — コードは何が作られたかを示す。ADR はなぜそうしたかを説明する
- トレードオフについて正直であること — どの決定にも欠点がある。それを文書化することが信頼を築く
- 可能なら定量データを含める（ベンチマーク結果、コスト見積もり、負荷テストの数値）

### プロセス
- 実装の後ではなく前に ADR を作成する — それはドキュメントではなく意思決定のツールである
- ADR は、影響を受けるコードと並べてプルリクエストでレビューする
- ADR を四半期ごとに見直す — 状況の変化に応じて更新が必要なものもある
- ADR は簡潔に保つ — 1〜2ページが理想。長すぎるならスコープが広すぎる兆候

### よくある間違い
- 事後にドキュメントとして ADR を書く（本来は決定を駆動すべきもの）
- 代替案を省く（決定が熟考されていないように見える）
- 否定的な帰結を記録しない（誤った自信を生む）
- ADR を細かくしすぎる（実装の詳細に ADR は不要）
- ステータス更新をせず ADR を陳腐化させる

## ADR インデックスの例

| ADR | Title | Status | Date |
|-----|-------|--------|------|
| 001 | Use PostgreSQL for order management | Accepted | 2024-01-15 |
| 002 | Adopt event-driven integration between services | Accepted | 2024-02-01 |
| 003 | Select React with TypeScript for frontend | Accepted | 2024-02-10 |
| 004 | Use JWT for API authentication | Superseded by 012 | 2024-03-01 |
| 005 | Deploy to AWS ECS Fargate | Accepted | 2024-03-15 |
