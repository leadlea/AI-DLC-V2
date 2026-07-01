# REST API 設計ガイド

一貫性があり、予測可能で、進化に耐える HTTP API を設計するための実践的な原則。

## URL 命名規約

- コレクションには複数形の名詞を使う: `/orders`, `/users`, `/products`
- 所有関係はリソースのネストで表現する: `/users/{userId}/orders/{orderId}`
- URL は浅く保つ（最大 2〜3 階層）。関係が弱いときはフラットにする
- 複数単語のセグメントは kebab-case を使う: `/orderItems` ではなく `/order-items`
- URL に動詞を使わない。アクションは HTTP メソッドで表現する
- フィルタ・ソート・ページネーションはクエリパラメータで表現する: `/orders?status=pending&sort=-createdAt`

## HTTP メソッドのセマンティクス

| メソッド | 目的 | 冪等 | 安全 |
|--------|---------|------------|------|
| GET | リソースの取得 | Yes | Yes |
| POST | リソースの作成、または処理の起動 | No | No |
| PUT | リソースの全体置換 | Yes | No |
| PATCH | リソースの部分更新 | No* | No |
| DELETE | リソースの削除 | Yes | No |

CRUD に対応しないアクションには POST を使う: `POST /orders/{id}/cancel`。

## ステータスコードの使い分け

- **200 OK** — GET, PUT, PATCH、またはアクション POST の成功
- **201 Created** — リソースを作成した POST の成功。Location ヘッダを含める
- **204 No Content** — レスポンスボディを伴わない DELETE または PUT の成功
- **400 Bad Request** — 構文不正、またはフィールド値が無効
- **401 Unauthorized** — 認証資格情報が欠落または無効
- **403 Forbidden** — 認証済みだが権限が不足している
- **404 Not Found** — リソースが存在しない
- **409 Conflict** — 状態の競合（重複、バージョン不一致）
- **422 Unprocessable Entity** — 構文は正しいがビジネスルールに違反
- **429 Too Many Requests** — レート制限を超過。Retry-After ヘッダを含める
- **500 Internal Server Error** — 未処理のサーバ障害

## エラーレスポンスの形式

すべてのエラーで一貫したエンベロープを使う。機械可読なコード、人間可読なメッセージ、任意でフィールド単位の詳細を含める:

```json
{
  "error": {
    "code": "VALIDATION_FAILED",
    "message": "One or more fields failed validation.",
    "details": [
      { "field": "email", "reason": "Must be a valid email address." }
    ],
    "requestId": "abc-123"
  }
}
```

トレーサビリティのため、常にリクエスト ID を含める。

## ページネーションのパターン

- **オフセット方式**: `?offset=20&limit=10` — 単純だが、OFFSET のコストにより大規模データセットで性能が劣化する。
- **カーソル方式**: `?cursor=eyJpZCI6MTAwfQ&limit=10` — 最後に見たキーを不透明なトークンとしてエンコードする。DynamoDB や大規模データセットで推奨。
- ページネーションのメタデータはレスポンスボディで返す: `nextCursor`, `hasMore`, `totalCount`（計算コストが低い場合）。

## バージョニング戦略

- **URL パスバージョニング**（`/v1/orders`）— 最も明示的で、利用者にとって最も扱いやすい。公開 API に推奨。
- **ヘッダバージョニング**（`Accept: application/vnd.myapi.v2+json`）— URL はきれいになるが、発見しにくい。
- クエリパラメータによるバージョニング（`?version=2`）は避ける。フィルタリングと契約選択が混同される。
- 破壊的変更を導入するときだけバージョンを上げる。追加的な変更（新しい任意フィールド）は新バージョンを必要としない。

## OpenAPI と AsyncAPI

- OpenAPI 3.1 の仕様を信頼できる唯一の情報源（source of truth）として維持する。そこからサーバスタブとクライアント SDK を生成する。
- イベント駆動 API（SNS, EventBridge, SQS）には AsyncAPI を使い、メッセージスキーマとチャネルバインディングを文書化する。
- 仕様はコードと同じリポジトリに置き（`docs/openapi.yaml`）、CI で spectral や redocly-cli を使って検証する。

## HATEOAS の考慮

- レスポンスに `_links` を含め、関連するアクションやリソースへクライアントを誘導する。
- 遷移可能な状態が変化する複雑なステートマシン（注文のライフサイクルなど）で有用。
- 内部マイクロサービス間 API では、HATEOAS はしばしば不要なオーバーヘッドになる。発見可能性が重要な公開 API やパートナー向け API に限定する。
