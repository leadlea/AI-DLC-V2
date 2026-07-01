# NFR Performance and Scalability Guide

> このガイドは、Security Engineer（NFR Requirementsステージの主担当エージェント）が保持する完全な NFR Requirements Guide を補完する。NFR Requirements・NFR Design ステージでインフラ中心の貢献を行うために、DevOps Engineer が必要とする性能・スケーラビリティのセクションを提供する。

## 性能要件のベンチマーク

### 性能要件の定義方法
すべての性能要件は次を明記しなければならない。
- **Metric**: 何を測るか（応答時間、スループット、リソース使用量）
- **Target**: 定量的なしきい値
- **Percentile**: 目標が適用されるパーセンタイル（p50、p95、p99）
- **Load condition**: どの同時実行数/トラフィックのもとで目標が成立すべきか
- **Measurement method**: メトリクスをどこでどう取得するか

### アプリケーション種別ごとの代表的な性能目標

| アプリケーション種別 | Metric | Target | Percentile | 備考 |
|-----------------|--------|--------|------------|-------|
| Webアプリ（対話的） | ページ読み込み時間 | < 2s | p95 | First contentful paint |
| REST API（同期） | 応答時間 | < 200ms | p99 | ネットワーク転送を除く |
| 検索クエリ | 結果の返却 | < 500ms | p95 | ランキングを含む |
| バッチ処理 | スループット | N records/min | 平均 | 許容できる最低レートを定義する |
| リアルタイムメッセージング | エンドツーエンドのレイテンシ | < 100ms | p99 | 送信から配信まで |
| ファイルアップロード | 処理時間 | < 5s per MB | p95 | アップロード後の処理 |

### 性能アンチ要件
不合理な期待は明示的に除外する。
- 「システムは速くあるべき」（測定不能）
- 「すべてのページが即座に読み込まれる」（目標もパーセンタイルもない）
- 「無制限のユーザーを扱う」（キャパシティの境界がない）

次のように置き換える: 「ダッシュボードページは、500同時ユーザー下でp95で3秒未満に読み込まれる。」

## スケーラビリティ評価フレームワーク

### キャパシティプランニングのテンプレート

| 次元 | 現状 | 6か月後の目標 | 12か月後の目標 | スケーリング手段 |
|-----------|---------|---------------|-----------------|-------------------|
| 同時ユーザー数 | N | N * X | N * Y | 水平オートスケーリング |
| データ量 | N GB | N * X GB | N * Y GB | パーティショニング戦略 |
| 秒間リクエスト数 | N | N * X | N * Y | ロードバランサ + レプリカ |
| ストレージ増加率 | N GB/month | N * X GB/month | N * Y GB/month | 階層型ストレージポリシー |

### スケーラビリティ要件のフォーマット
```
NFR-SCALE-NNN: [Scalability Requirement]
Current baseline: [measured current capacity]
Target capacity: [required capacity at specific timeline]
Growth model: [linear, exponential, seasonal, step-function]
Scaling approach: [horizontal, vertical, partitioning, caching]
Cost constraint: [infrastructure cost must remain below $X/month at target scale]
Degradation policy: [what degrades first when approaching capacity limits]
```

### スケーリング判断マトリクス

| シグナル | Scale Up | Scale Out | まず最適化 |
|--------|----------|-----------|----------------|
| CPUが一貫して > 70% | 単一インスタンスのワークロード | ステートレスサービス | 非効率なアルゴリズムを確認 |
| メモリ逼迫 | インメモリ処理 | 分散キャッシュ | メモリリークを確認 |
| I/O wait > 30% | 高速なストレージ層 | リードレプリカ、シャーディング | クエリ最適化、インデックス |
| キュー深さが増大 | 高速なコンシューマ | コンシューマインスタンスを増やす | バッチサイズの調整 |
| コネクションプール枯渇 | プールサイズを拡大 | コネクション多重化 | コネクションリークの調査 |
