# 機能設計ガイド

## ビジネスロジックのモデリング

### ロジック分解のアプローチ
複雑なビジネスロジックは、組み合わせ可能なレイヤーに分解する。

1. **入力検証レイヤー**: データ形式・範囲・必須項目を検証する
2. **ビジネスルールレイヤー**: ドメインルール・制約・計算を適用する
3. **状態遷移レイヤー**: エンティティのライフサイクルと妥当な状態変化を管理する
4. **副作用レイヤー**: 通知・監査ログ・連携をトリガーする

### ビジネスルール仕様のフォーマット
各ルールについて以下を文書化する。
```
Rule ID: BR-NNN
Name: [descriptive name]
Trigger: [when this rule is evaluated]
Condition: [the logical expression]
Action: [what happens when condition is true]
Exception: [what happens when condition is false or invalid]
Priority: [execution order when multiple rules apply]
Source: [requirement ID or stakeholder that defined this rule]
```

### ルール競合の解決
同一の操作に複数のルールが適用される場合。
- **優先順位付け**: 優先度の高いルールを先に実行する
- **先勝ち（First-match wins）**: 最初に一致したルールで評価を打ち切る
- **全一致・累積（All-match accumulate）**: 一致した全ルールを適用する（互いに矛盾しないこと）
- 採用した戦略は、ルールグループごとに必ず文書化する

## ドメインエンティティ設計

### エンティティ識別のチェックリスト
以下に該当する場合、エンティティとしてモデル化する。
- 時間を通じて持続する一意の識別性を持つ
- 明確な状態を持つライフサイクルを持つ
- システムの複数の箇所から参照される
- 振る舞いを律するビジネスルールを持つ
- 他のエンティティとの関連に参加する

### エンティティ仕様テンプレート

| Attribute | Type | Required | Constraints | Default | Notes |
|-----------|------|----------|-------------|---------|-------|
| id | UUID | Yes | System-generated | Auto | Primary identifier |
| status | Enum | Yes | [valid values] | Initial | See state machine |
| ... | ... | ... | ... | ... | ... |

### 関連の種類と設計ルール
- **1対1**: アクセスパターンに応じて埋め込むか分離する（常に一緒に問い合わせる場合は埋め込み）
- **1対多**: 親がコレクションを所有し、子は親をIDで参照する
- **多対多**: 独自の属性（タイムスタンプ・ステータス）を持つ中間エンティティを使う
- カスケード動作を必ず定義する。親を削除したとき子はどうなるか？
- 参照整合性の制約を明示的に文書化する

## ビジネスルール仕様のパターン

### 計算ルール
計算値については以下を指定する。
- **数式**: 変数定義を伴う計算式
- **精度**: 丸めルール・小数桁数・通貨の扱い
- **エッジケース**: ゼロ除算・オーバーフロー・null入力
- **例**: 入力と期待出力を伴う、少なくとも3つの計算例

### 検証ルール
各入力フィールドについて。
| Field | Type | Required | Min | Max | Pattern | Custom Rule |
|-------|------|----------|-----|-----|---------|-------------|
| email | string | Yes | 5 | 254 | RFC 5322 | Must be unique |
| amount | decimal | Yes | 0.01 | 999999.99 | 2 decimal places | Must not exceed account balance |

### 認可ルール
操作ごとのアクセス制御を文書化する。
```
Operation: [Create/Read/Update/Delete] [Entity]
Allowed Roles: [role list]
Additional Conditions: [ownership check, status check, time window]
Denied Response: [error code and message]
Audit: [whether to log access attempts]
```

## ワークフロー設計の方法論

### ワークフロー仕様テンプレート
各ビジネスワークフローについて。

1. **トリガー**: ワークフローを開始させるもの（ユーザー操作・スケジュールイベント・外部シグナル）
2. **前提条件**: ワークフロー開始前に真でなければならないこと
3. **ステップ**: 判断点を含む、順序付けられたアクションのリスト
4. **アクター**: 各ステップを実行する主体（ユーザー・システム・外部サービス）
5. **事後条件**: ワークフローが正常完了したときに真でなければならないこと
6. **エラー経路**: 各ステップが失敗したときの挙動
7. **タイムアウト動作**: いずれかのステップでワークフローが停滞したときの挙動

### 状態機械（ステートマシン）設計
複雑なライフサイクルを持つエンティティについて。

| Current State | Event | Guard Condition | Next State | Actions |
|--------------|-------|-----------------|------------|---------|
| Draft | Submit | All required fields populated | Pending Review | Notify reviewer, log event |
| Pending Review | Approve | Reviewer has authority | Approved | Notify submitter, update timestamps |
| Pending Review | Reject | Rejection reason provided | Draft | Notify submitter with reason |
| Approved | Activate | Start date reached | Active | Enable functionality |
| Active | Expire | End date reached | Expired | Disable functionality, notify owner |
| Any | Cancel | Cancellation policy met | Cancelled | Notify stakeholders, release resources |

### 状態機械の検証ルール
- すべての状態が初期状態から到達可能であること
- すべての非終端状態が少なくとも1つの出力遷移を持つこと
- 終端状態（Cancelled, Expired, Completed）は出力遷移を持たない
- 暗黙の遷移を作らない。すべての状態変化には明示的なイベントが必要
- ガード条件はテスト可能であること（主観的な基準を含めない）

## 機能設計ドキュメントの構成

各機能設計仕様は以下のように構成する。
1. **概要**: 機能の目的と範囲
2. **エンティティ**: 属性と関連を含むデータモデル
3. **ビジネスルール**: 優先度を含む完全なルールセット
4. **ワークフロー**: 判断点を含むステップバイステップのプロセス
5. **状態機械**: 状態を持つエンティティのライフサイクル図
6. **インターフェース**: 各操作の入出力仕様
7. **検証**: フィールド単位・フィールド横断の検証ルール
8. **エラーカタログ**: コードとメッセージを含む全エラー条件
9. **トレーサビリティ**: 要件へのマッピング（FR-NNN 参照）
