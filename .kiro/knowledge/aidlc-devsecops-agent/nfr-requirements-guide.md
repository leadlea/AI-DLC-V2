# NFR Requirements Guide

## Performance Requirement Benchmarking（性能要件のベンチマーク）

### How to Define Performance Requirements（性能要件の定義方法）
すべての性能要件は次を明記しなければならない:
- **Metric**: 何を計測するか（応答時間、スループット、リソース使用量）
- **Target**: 定量的なしきい値
- **Percentile**: ターゲットが適用されるパーセンタイル（p50、p95、p99）
- **Load condition**: どの同時実行数/トラフィックの下でターゲットが成立すべきか
- **Measurement method**: メトリクスをどこでどう計測するか

### Common Performance Targets by Application Type（アプリケーション種別ごとの一般的な性能目標）

| Application Type | Metric | Target | Percentile | Notes |
|-----------------|--------|--------|------------|-------|
| Web application (interactive) | Page load time | < 2s | p95 | First contentful paint |
| REST API (synchronous) | Response time | < 200ms | p99 | Excludes network transit |
| Search query | Result delivery | < 500ms | p95 | Including ranking |
| Batch processing | Throughput | N records/min | Average | 許容できる最低レートを定義 |
| Real-time messaging | End-to-end latency | < 100ms | p99 | From send to delivery |
| File upload | Processing time | < 5s per MB | p95 | Post-upload processing |

### Performance Anti-Requirements（性能のアンチ要件）
非現実的な期待は明示的に排除する:
- 「システムは速くあるべき」（計測不能）
- 「すべてのページが即座に読み込まれる」（ターゲットもパーセンタイルもない）
- 「無制限のユーザーを処理する」（容量の境界がない）

次のように置き換える:「ダッシュボードページは500同時ユーザーの下でp95で3秒未満で読み込まれる。」

## Scalability Assessment Frameworks（スケーラビリティ評価フレームワーク）

### Capacity Planning Template（キャパシティプランニングのテンプレート）

| Dimension | Current | 6-Month Target | 12-Month Target | Scaling Mechanism |
|-----------|---------|---------------|-----------------|-------------------|
| Concurrent users | N | N * X | N * Y | Horizontal auto-scaling |
| Data volume | N GB | N * X GB | N * Y GB | Partitioning strategy |
| Requests per second | N | N * X | N * Y | Load balancer + replicas |
| Storage growth rate | N GB/month | N * X GB/month | N * Y GB/month | Tiered storage policy |

### Scalability Requirement Format（スケーラビリティ要件のフォーマット）
```
NFR-SCALE-NNN: [Scalability Requirement]
Current baseline: [measured current capacity]
Target capacity: [required capacity at specific timeline]
Growth model: [linear, exponential, seasonal, step-function]
Scaling approach: [horizontal, vertical, partitioning, caching]
Cost constraint: [infrastructure cost must remain below $X/month at target scale]
Degradation policy: [what degrades first when approaching capacity limits]
```

### Scaling Decision Matrix（スケーリング判断マトリクス）

| Signal | Scale Up | Scale Out | Optimize First |
|--------|----------|-----------|----------------|
| CPU consistently > 70% | Single-instance workloads | Stateless services | 非効率なアルゴリズムを確認 |
| Memory pressure | In-memory processing | Distributed cache | メモリリークを確認 |
| I/O wait > 30% | Faster storage tier | Read replicas, sharding | クエリ最適化、インデックス |
| Queue depth growing | Faster consumers | More consumer instances | バッチサイズの調整 |
| Connection pool exhausted | Larger pool size | Connection multiplexing | コネクションリークの調査 |

## Reliability Target-Setting（信頼性目標の設定）

### SLA/SLO/SLI Hierarchy（SLA/SLO/SLIの階層）

| Term | Definition | Example | Who Defines |
|------|-----------|---------|-------------|
| **SLI** (Indicator) | 計測されるメトリクス | Successful requests / total requests | Engineering |
| **SLO** (Objective) | SLIに対する内部目標 | 30日間で99.95%の成功率 | Engineering + Product |
| **SLA** (Agreement) | 外部との契約上のコミットメント | 金銭的ペナルティ付きの99.9%稼働率 | Business + Legal |

**ルール**: SLOはSLAより厳しくなければならない。SLAが99.9%なら、内部バッファを確保するためSLOを99.95%に設定する。

### Availability Targets and Their Implications（可用性目標とその含意）

| Availability | Downtime / Year | Downtime / Month | Requires |
|-------------|-----------------|-------------------|----------|
| 99% (two nines) | 3.65 days | 7.3 hours | 基本的な監視、手動リカバリ |
| 99.9% (three nines) | 8.76 hours | 43.8 minutes | 自動再起動、ヘルスチェック、アラート |
| 99.95% | 4.38 hours | 21.9 minutes | Multi-AZ、自動フェイルオーバー、負荷分散 |
| 99.99% (four nines) | 52.6 minutes | 4.38 minutes | マルチリージョンactive-active、ゼロダウンタイムデプロイ |
| 99.999% (five nines) | 5.26 minutes | 26.3 seconds | 完全自動化・広範な冗長化 |

### Recovery Objectives（リカバリ目標）

| Objective | Definition | How to Set |
|-----------|-----------|------------|
| **RTO** (Recovery Time Objective) | サービス復旧までの許容最大時間 | ダウンタイム1時間あたりのビジネス影響に基づく |
| **RPO** (Recovery Point Objective) | 許容できるデータ損失の最大幅 | データ再作成または損失のコストに基づく |
| **MTTR** (Mean Time to Recovery) | 障害からの復旧までの平均時間 | 運用で計測。目標はRTO未満とすべき |
| **MTBF** (Mean Time Between Failures) | 障害間の平均時間 | 運用で計測。信頼性投資を左右する |

## Observability Requirements（可観測性の要件）

### Three Pillars Specification（3本柱の仕様）

#### Metrics Requirements（メトリクス要件）
各コンポーネントについて定義する:
- **Business metrics**: コンバージョン率、処理売上、アクティブユーザー
- **Application metrics**: リクエストレート、エラーレート、レイテンシ（REDメソッド）
- **Infrastructure metrics**: CPU、メモリ、ディスク、ネットワーク（USEメソッド）
- **Retention**: 各メトリクス層をどれだけ保持するか（1分粒度を7日、5分を30日、1時間を1年）

#### Logging Requirements（ロギング要件）
| Log Level | When to Use | Retention | Indexing |
|-----------|------------|-----------|---------|
| ERROR | 対応を要する回復不能な障害 | 90 days | 全文インデックス |
| WARN | 回復可能な問題、劣化した挙動 | 30 days | 全文インデックス |
| INFO | 重要なビジネスイベント、状態遷移 | 30 days | 構造化フィールドのみ |
| DEBUG | トラブルシューティング用の診断詳細 | 7 days | 非インデックス（保存のみ） |

#### Tracing Requirements（トレーシング要件）
- すべてのサービス境界にまたがる分散トレース
- W3C Trace Contextヘッダーによるトレースコンテキスト伝播
- サンプリング戦略: エラーは100%、通常トラフィックは10%（量に応じて調整）
- トレース保持: 完全な詳細で7日、トレースメタデータで30日

### Alerting Requirements Template（アラート要件のテンプレート）
各アラートについて:
```
Alert: [descriptive name]
SLI: [which service level indicator]
Threshold: [when to fire -- e.g., error rate > 1% for 5 minutes]
Severity: [page (wake someone up) | ticket (next business day) | log (informational)]
Runbook: [link to response procedure]
Notification: [who gets notified via which channel]
Auto-remediation: [if any automated response is triggered]
```

### Observability Anti-Patterns to Avoid（避けるべき可観測性のアンチパターン）
- 症状ではなく原因にアラートする（CPU使用率ではなくエラーレートにアラートする）
- サービス境界にまたがる相関ID（correlation ID）が欠落している
- 機微データ（PII、認証情報、トークン）をロギングする
- ノイズの多いしきい値によるアラート疲れ（デプロイ前にチューニングする）
- オーナー不在のダッシュボード乱立（すべてのダッシュボードにオーナーが必要）

## Security Requirement Templates（セキュリティ要件のテンプレート）

### Authentication Requirements（認証要件）
```
NFR-AUTH-NNN: [Authentication Requirement]
Method: [OAuth 2.0, JWT, session-based, API key, mTLS]
Token lifetime: [access token TTL, refresh token TTL]
MFA requirement: [none, optional, required for admin, required for all]
Session management: [max concurrent sessions, idle timeout, absolute timeout]
Password policy: [min length, complexity, rotation, breach detection]
```

### Authorization Requirements（認可要件）
```
NFR-AUTHZ-NNN: [Authorization Requirement]
Model: [RBAC, ABAC, ACL, policy-based]
Roles: [list of roles and their permission boundaries]
Resource granularity: [organization, team, user, resource-level]
Delegation: [can users delegate permissions, under what constraints]
Audit: [which authorization decisions are logged]
```

### Data Protection Requirements（データ保護要件）
```
NFR-DATA-NNN: [Data Protection Requirement]
Classification: [public, internal, confidential, restricted]
Encryption at rest: [algorithm, key management, rotation schedule]
Encryption in transit: [TLS version, cipher suites, certificate management]
PII handling: [identification, masking, pseudonymization, retention limits]
Data residency: [geographic constraints, cross-border transfer rules]
Backup encryption: [separate key, recovery testing frequency]
```

### Compliance Requirements（コンプライアンス要件）
```
NFR-COMP-NNN: [Compliance Requirement]
Framework: [GDPR, SOC 2, HIPAA, PCI-DSS, ISO 27001]
Scope: [which components/data are in scope]
Controls: [specific controls required — access logging, encryption, retention]
Audit frequency: [continuous, quarterly, annual]
Evidence requirements: [what documentation/logs must be maintained]
```

### Security Anti-Requirements（セキュリティのアンチ要件）
非現実的な期待は明示的に排除する:
- 「システムは安全であるべき」（計測不能）
- 「脆弱性ゼロ」（不可能 — 許容リスクを定義する）
- 「軍事グレードの暗号化」（未定義 — アルゴリズムと鍵長を指定する）

次のように置き換える:「すべてのAPIエンドポイントはRS256署名のJWT認証を要求する。アクセストークンは15分で失効する。リフレッシュトークンは7日で失効し、単回使用である。」
