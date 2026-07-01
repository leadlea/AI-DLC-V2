# テストガイド

## テストピラミッド

以下の比率（おおよそ）でテストを構築する:
```
         /  E2E  \          ~5%   (slow, expensive, high confidence)
        / Integration \      ~20%  (moderate speed, cross-component)
       /     Unit       \    ~75%  (fast, isolated, high volume)
```

### Unit Tests
- 単一の関数/メソッド/クラスを分離してテストする
- すべての外部依存（データベース、ネットワーク、ファイルシステム）をモックする
- ミリ秒単位で実行。コミットごとに走らせる
- 対象: 非自明なロジックを持つすべての public 関数
- 命名: `test_[function]_[scenario]_[expected_result]`

### Integration Tests
- 2 つ以上のコンポーネント間の相互作用をテストする
- 実用的な範囲で実依存を使う（テスト用データベース、ローカルキュー）
- 秒単位で実行。PR ごとに走らせる
- 対象: API エンドポイント、サービス対リポジトリの相互作用、メッセージフロー
- コンポーネント間のコントラクト検証に注力する

### End-to-End Tests
- フルスタックを通じた完全なユーザーワークフローをテストする
- デプロイ済み（またはコンテナ化された）環境を使う
- 分単位で実行。リリース前に走らせる
- 対象: クリティカルなビジネスワークフローのみ（ログイン、コア CRUD、決済）
- e2e テストは最大 20〜30 件。それ以上は統合テストのカバレッジ不足を示す

## ピラミッドを超えたテスト種別

### パフォーマンステスト
- **Load test**: 想定される同時ユーザーを持続時間だけ流す（ベースラインを確立する）
- **Stress test**: 障害するまで負荷を増やす（破綻点を見つける）
- **Soak test**: 数時間にわたる持続負荷（メモリリーク、コネクション枯渇を見つける）
- メトリクス: 応答時間（p50、p95、p99）、スループット、エラーレート、リソース使用率

### セキュリティテスト
- **SAST**: 既知の脆弱性パターンに対するソースコードの静的解析
- **DAST**: 稼働中アプリケーションの動的テスト（インジェクション、XSS、認証バイパス）
- **Dependency scan**: サードパーティパッケージを CVE データベースと照合する
- ブロッキング品質ゲートとして CI パイプラインに統合する

### コントラクトテスト
- API コンシューマの期待がプロバイダの実装と一致することを検証する
- Pact などのコンシューマ駆動コントラクトフレームワークを使う
- 完全な統合環境とは独立して実行する
- マイクロサービスやマルチチームのプロジェクトで不可欠

### アクセシビリティテスト
- 自動: WCAG 違反を検出する axe-core または pa11y
- 手動: キーボードナビゲーション、スクリーンリーダーでのウォークスルー
- 自動チェックは CI で、手動チェックはリリース前に実行する

## 深度に応じたテストボリューム

テストボリュームは、アクティブなテスト戦略に応じてスケールする（デフォルトは深度レベル、`--test-strategy` で上書き可能）。上記のピラミッド比率は、各レベルのボリューム上限内での割合を定める:

| Strategy | Tests per Component | Test Types | Total (typical) |
|----------|-------------------|------------|-----------------|
| Minimal (Nyquist) | 1 per requirement + happy-path floor | Unit only | ~5-15 |
| Standard | 5-8 | Unit + integration | ~20-50 |
| Comprehensive | 10-15 | Unit + integration + E2E + perf + security | ~50-100+ |

- **Minimal** は要件駆動モデルを使う（コンポーネントごとではなく、要件ごとに 1 テスト）。ピラミッドは適用されない — unit テストのみ。
- **Standard** と **Comprehensive** はコンポーネント単位モデルを使う。生成されるセット内でピラミッド比率（75/20/5）が適用される。
- すべてのレベルはソフトなガイドライン。文脈が要求すれば LLM は上限を超えてよい（例: Minimal 深度でのセキュリティクリティカルなコード）。

権威あるガイダンスは stage-protocol.md §8「Test Strategy」を参照。

## テストケース設計テンプレート

```
Test ID: TC-[NNN]
Requirement: [FR/NFR ID]
Title: [descriptive name]
Priority: [P0/P1/P2]
Type: [unit/integration/e2e/performance/security]
Preconditions: [setup required]
Steps:
  1. [action]
  2. [action]
Expected Result: [verifiable outcome]
Cleanup: [teardown required]
```

## 品質ゲートの定義

### Gate 1: コードレビュー（マージ前）
- すべての unit テストがパスする
- 新規の linter 警告がない
- コードカバレッジが低下しない
- セキュリティスキャンで high/critical の問題が見つからない

### Gate 2: 統合（main へのマージ後）
- すべての integration テストがパスする
- コントラクトテストがパスする
- パフォーマンスのベースラインが後退していない（>10% の劣化 = 失敗）

### Gate 3: リリース準備（デプロイ前）
- ステージング環境ですべての e2e テストがパスする
- アクセシビリティの自動チェックがパスする
- オープンな P0/P1 欠陥がない
- ステークホルダーの受け入れサインオフを取得済み

## テストデータ戦略

- **Factories**: 妥当なデフォルト値でテストオブジェクトを生成し、テストごとに上書きする
- **Fixtures**: テストスイート前に読み込む静的データ（参照データ、ルックアップテーブル）
- **Builders**: 複雑なテストシナリオを構築するための流暢な（fluent）API
- **Synthetic**: パフォーマンステスト向けの生成データ（現実的なボリュームと分布）
- **Isolation**: 各テストが自身のデータを所有する。テスト間で可変状態を共有しない。
- **Cleanup**: テストは自身の後始末をする。ロールバックするデータベーストランザクションを使う。

## 欠陥レポート形式

```
Defect ID: BUG-[NNN]
Severity: [Critical/High/Medium/Low]
Component: [affected component]
Summary: [one-line description]
Reproduction Steps:
  1. [step]
  2. [step]
Expected: [what should happen]
Actual: [what actually happens]
Environment: [OS, browser, version, config]
Evidence: [logs, screenshots, error messages]
```
