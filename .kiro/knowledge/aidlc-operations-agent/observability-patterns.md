# Observability Patterns

メトリクス・ログ・トレースを通じてシステムの挙動に可視性を組み込み、迅速な診断と予兆検知を可能にする。

## オブザーバビリティの3本柱

### 1. Metrics（メトリクス）
時系列で集計される数値の測定値。カーディナリティが低くコストも低い。アラートやダッシュボードに最適。
- **種類**: Counter（常に増加）、Gauge（増減する）、Histogram（値の分布）。
- **AWS**: CloudWatch Metrics、Lambda/ECSからのカスタムメトリクス用に CloudWatch Embedded Metric Format（EMF）。
- カスタムのビジネスメトリクスを発行する: 分あたりの注文数、時間あたりの決済失敗数、日あたりのサインアップ数。

### 2. Logs（ログ）
個別イベントのタイムスタンプ付き記録。カーディナリティが高く、量も多い。
- 一貫したフィールドを持つ構造化ログ（JSON）を使う: `timestamp`、`level`、`requestId`、`service`、`message`。
- ヘッダーで伝播させる共有の `requestId` や `traceId` を使い、サービス間でログを相関させる。
- **AWS**: CloudWatch Logs。サービスと環境ごとにLog Groupを分ける。

### 3. Traces（トレース）
複数サービスを通るリクエストのエンドツーエンド経路。レイテンシの内訳と依存関係を示す。
- **AWS**: 分散トレーシングにX-Ray。AWSサービスへのSDK呼び出しを自動計装する。
- ビジネスロジック、DBクエリ、外部HTTP呼び出しにはカスタムセグメントを計装する。
- トレースマップでサービス依存を可視化し、レイテンシのボトルネックを特定する。

## 4つのゴールデンシグナル（Google SRE）

すべてのサービスで次の4つのシグナルを監視する。

1. **Latency（レイテンシ）**: リクエストを処理するまでの時間。パーセンタイル（p50、p95、p99）で測る。成功と失敗のリクエストは分けて追跡する。
2. **Traffic（トラフィック）**: システムへの需要。APIなら秒間リクエスト数、キューなら秒間メッセージ数、WebSocketならアクティブ接続数。
3. **Errors（エラー）**: 失敗したリクエストの割合。明示的なエラー（5xx）と暗黙的なエラー（誤った応答、タイムアウト、リトライ）の両方を含める。
4. **Saturation（飽和度）**: システムがどれだけ埋まっているか。CPU使用率、メモリ使用量、ディスクI/O、コネクションプール使用率、Lambdaの同時実行数対予約済み同時実行数。

## CloudWatch のダッシュボードとアラーム

### ダッシュボード設計
- サービスごとに1つのダッシュボード。上部にゴールデンシグナルを置く。
- 依存の健全性を含める: 下流サービスのレイテンシ、DB接続、キュー深さ。
- 派生メトリクスには CloudWatch Metrics Math を使う: エラー率 = errors / (errors + successes) * 100。
- 一貫性のため、サービス間でダッシュボードのレイアウトを標準化する。

### アラーム設定
- 原因ではなく症状にアラームを掛ける。「CPU > 80%」ではなく「エラー率 > 1%」で警告する。
- ノイズを減らすため複合アラームを使う。複数条件が同時に真のときだけ警告する。
- 適切な評価期間を設定する: 一時的なスパイクで発火する単一データポイントのアラームを避ける。安定のため `3 out of 5 datapoints` を使う。
- アラームアクションを定義する: SNS通知、Lambda修復、OpsCenterアイテム作成。
- 重大度階層: P1（オンコール呼び出し）、P2（Slack警告、数時間以内に修正）、P3（チケット、スプリント内に修正）。

## X-Ray 分散トレーシング

- API Gateway、Lambda、ECS、SQS でX-Rayトレーシングを有効化する。
- X-Ray SDKでアプリケーションロジック用のカスタムサブセグメントを作る。
- 主要な次元にアノテーション（インデックス化・検索可能）を付ける: `customerId`、`orderStatus`、`region`。
- デバッグ詳細にはメタデータ（インデックスされない）を付ける: リクエスト/レスポンスのボディ、クエリパラメータ。
- X-Rayグループとフィルタ式で特定条件に一致するトレースを探す: `service("payment-service") AND responsetime > 3`。

## CloudWatch Logs Insights クエリ

運用トラブルシューティングに有用なクエリパターン。

```
# Error rate over time
filter @message like /ERROR/
| stats count() as errors by bin(5m)

# Slowest requests
filter @duration > 1000
| sort @duration desc
| limit 20

# Request count by status code
parse @message '"statusCode":*,' as statusCode
| stats count() by statusCode

# Cold start impact (Lambda)
filter @type = "REPORT"
| stats avg(@duration), max(@duration), avg(@initDuration) by bin(10m)
```

## 異常検知

- CloudWatch Anomaly Detection はMLでベースラインを確立し、逸脱に対して警告する。
- 安定したパターンを持つレイテンシとエラー率のメトリクスで有効化する。
- 許容できる分散に基づいて検知バンドの幅を設定する（2標準偏差がよくある初期値）。
- 異常検知と静的しきい値を組み合わせる: 異常検知は緩やかなドリフトを、静的しきい値は急性の障害を捉える。

## ログの集約と保持

- すべてのログを一貫した命名でCloudWatch Logsへ送る: `/aws/lambda/{service}`、`/ecs/{cluster}/{service}`。
- Log Groupごとに保持ポリシーを設定する: 開発は30日、ステージングは90日、本番は1〜3年（またはコンプライアンス要件に応じて）。
- 長期保持とコスト最適化のためにS3へアーカイブする。90日より古いログにはGlacierを使う。
- マルチアカウント構成では、CloudWatchのクロスアカウントログ集約を検討する。

## 合成監視（Synthetic Monitoring）

- CloudWatch Synthetics のカナリア: スケジュール（1〜5分ごと）でスクリプト化されたチェックを実行する。
- 重要なユーザー導線をテストする: ログイン、注文、ダッシュボード閲覧。
- カナリアはAWS管理のインフラから実行され、実ユーザーが報告する前に問題を検知する。
- カナリア失敗にはP1重大度で警告する。ユーザー向け経路が壊れていることを意味するため。
- UI主体のアプリケーションでは視覚的監視（スクリーンショット比較）を使う。
