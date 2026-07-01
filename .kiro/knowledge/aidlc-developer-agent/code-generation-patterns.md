# コード生成パターン

## 目的
クリーンで保守しやすいコードを生成するための基準とパターン。これらの原則は言語を問わず適用され、生成コードがプロトタイプ品質ではなく本番相当であることを保証する。

## クリーンコードの原則

### 命名
- **変数**: 型ではなく、何を保持するかを表す。`str1` や `data` ではなく `customerEmail` を使う。
- **関数**: 動詞で何をするかを表す。`process()` や `doWork()` ではなく `calculateShippingCost()` を使う。
- **真偽値**: `is`, `has`, `can`, `should` の接頭辞を使う。`active` や `flag` ではなく `isActive` を使う。
- **定数**: 真の定数には SCREAMING_SNAKE_CASE を使う。`num` ではなく `MAX_RETRY_COUNT` を使う。
- **クラス**: 名詞を使う。`ProcessOrders` や `OrderHelper` ではなく `OrderProcessor` を使う。

### 関数
- 1 つのことを行う。関数名に「and」が含まれるなら 2 つの関数に分ける。
- パラメータ数を少なく保つ（0〜3 が理想。3 を超えるならパラメータオブジェクトが必要な兆候）。
- 振る舞いを切り替える真偽値パラメータを避け、明確に名付けた 2 つの関数を使う。
- ガード節では早期リターンしてネストの深さを減らす。

### ファイル
- 1 ファイルにつき主要な概念は 1 つ（1 クラス、1 モジュール、1 コンポーネント）。
- ファイルは 300 行未満に保つ。それより長いなら、その概念は責務を持ちすぎている可能性が高い。
- 関連ファイルは種別ではなく機能でまとめる（後述の「コードの構成」を参照）。

## SOLID 原則の適用

### 単一責任（S）
各モジュール/クラスは変更理由を 1 つだけ持つ。
```
// Bad: UserService handles auth, profile, and notifications
// Good: AuthService, ProfileService, NotificationService
```

### 開放/閉鎖（O）
既存コードを変更せずに振る舞いを拡張する。インターフェースとコンポジションを使う。
```
// Bad: Adding a new payment type requires modifying PaymentProcessor
// Good: PaymentProcessor accepts a PaymentStrategy interface; add new strategies without touching the processor
```

### リスコフの置換（L）
サブタイプは、振る舞いを壊すことなく基底型と置換可能でなければならない。メソッドのオーバーライドが契約を変えるなら、その継承階層は誤っている。

### インターフェース分離（I）
どのクライアントも、使わないメソッドに依存すべきではない。大きなインターフェースより、小さく焦点を絞ったインターフェースを優先する。
```
// Bad: interface Repository { find, save, delete, export, import, backup }
// Good: interface Readable { find }, interface Writable { save, delete }
```

### 依存関係逆転（D）
高レベルモジュールは具象実装ではなく抽象に依存する。依存は渡し込み、内部で構築しない。
```
// Bad: class OrderService { db = new PostgresDB() }
// Good: class OrderService { constructor(db: Database) }
```

## エラー処理のパターン

### Result 型（推奨）
想定される失敗に対して例外を投げるのではなく、成功/失敗を明示的に返す。
```typescript
type Result<T, E> = { ok: true; value: T } | { ok: false; error: E };

function parseEmail(input: string): Result<Email, ValidationError> {
  if (!isValidEmail(input)) {
    return { ok: false, error: new ValidationError('Invalid email format') };
  }
  return { ok: true, value: new Email(input) };
}
```

### try-catch の階層
例外を使うときは、この階層に従う:
1. **具体的な例外を先に捕捉する** — 既知で回復可能なエラーを処理する
2. **未知の例外は伝播させる** — `Exception` や `Error` を広く捕捉しない
3. **境界で捕捉する** — API ハンドラ、イベントプロセッサ、CLI エントリポイントは catch-all に適した場所
4. **例外を黙って握りつぶさない** — `catch (e) {}` はバグを隠す

### エラーメッセージ
- 何が起きたか、なぜ起きたか、ユーザー/開発者が何をできるかを含める
- 関連する文脈（ID、入力値、実行中の操作）を含める
- ユーザー向けエラーに内部の実装詳細を露出しない

## ロギング基準

### ログレベル
- **ERROR**: 対応が必要な失敗が発生した。診断に十分な文脈を含める。
- **WARN**: 想定外だが処理済みの事象。進行中の問題を示す可能性がある。
- **INFO**: 重要なビジネスイベント（注文受付、ユーザー登録、決済処理）。操作ごとに 1 件。
- **DEBUG**: 開発向けの詳細な診断情報。いかなるレベルでも機密データをログに残さない。

### 構造化ロギング
```json
{
  "level": "INFO",
  "message": "Order placed successfully",
  "orderId": "ord-123",
  "customerId": "cust-456",
  "totalAmount": 99.99,
  "timestamp": "2024-01-15T10:30:00Z",
  "correlationId": "req-789"
}
```

### ルール
- 操作の境界（開始、成功、失敗）でログを出す — ループ内では出さない
- サービス間トレースのために相関/リクエスト ID を含める
- 決してログに残さないもの: パスワード、トークン、API キー、PII、クレジットカード番号
- 本番ログは自由記述文字列ではなく構造化形式（JSON）を使う

## 境界での入力検証

### 境界の定義
信頼できない発生源からデータがシステムへ入るすべての信頼境界で、入力を検証する:
- API リクエストハンドラ（HTTP, gRPC, GraphQL）
- イベント/メッセージのコンシューマ（SQS, Kafka, EventBridge）
- ファイルアップロードプロセッサ
- CLI 引数パーサ
- 外部システムからのデータベースクエリ結果

### 検証戦略
```
External Input → Validate at boundary → Convert to domain type → Domain logic uses typed values
```

### 何を検証するか
- **存在**: 必須フィールドが存在し、null/空でない
- **型**: 値が期待される型（string, number, date）である
- **範囲**: 数値が許容範囲内、文字列が長さ制限内
- **形式**: メール、URL、日付、電話番号が期待パターンに一致する
- **ビジネスルール**: 値が文脈上で有効（状態遷移、参照整合性）

### 検証の後
データが境界を通過してドメイン型に変換されたら、内部コードで再検証してはならない。境界を信頼する。これによりドメインロジックはクリーンに保たれ、ビジネスルールに集中できる。

## コードの構成

### 機能単位（推奨）
```
/src
  /orders
    order.ts              # domain model
    order-service.ts      # business logic
    order-repository.ts   # data access
    order-handler.ts      # API handler
    order.test.ts         # tests
  /customers
    customer.ts
    customer-service.ts
    ...
```

### レイヤー単位（中〜大規模プロジェクトでは避ける）
```
/src
  /models        # all domain models from all features
  /services      # all services from all features
  /repositories  # all repositories from all features
  /handlers      # all handlers from all features
```

### 機能単位が優れている理由
- 関連コードが同じ場所にまとまる — 「orders」への変更は 1 つのディレクトリ内のファイルに触れる
- 1 つのディレクトリを見れば機能の範囲を理解しやすい
- 後のマイクロサービス切り出しを支援する（各機能ディレクトリが候補になる）
- レイヤー単位の構成は、関連コードをプロジェクト全体に散らばらせる

## コード生成チェックリスト
- [ ] 命名規約に従っている（説明的、一貫、略語なし）
- [ ] 関数が小さく単一目的である
- [ ] エラー処理が明示的である（Result 型、または境界での捕捉）
- [ ] すべての信頼境界で入力を検証している
- [ ] 操作の境界で構造化ロギングを行っている
- [ ] シークレット、URL、設定値をハードコードしていない
- [ ] 依存が内部構築ではなく注入されている
- [ ] 生成したすべてのコードにテストが付随している
- [ ] コードがレイヤーではなく機能で構成されている
