# AWS CDK ベストプラクティス

## 目的
AWS Cloud Development Kit を用いて、保守しやすく・セキュアで・テスト可能なインフラを構築するためのガイドライン。これらのプラクティスは CDK v2 と TypeScript（多くのチームで推奨される言語）を前提とする。

## コンストラクトのレベル

### L1 (Cfn Resources)
- CloudFormation リソースの直接ラッパー（例: `CfnBucket`）
- L2 コンストラクトが必要なプロパティを公開していない場合にのみ使う
- 全プロパティの手動設定が必要（デフォルト値なし）

### L2 (Curated Constructs)
- 妥当なデフォルトを備えた AWS 管理のコンストラクト（例: `Bucket`, `Function`, `Table`）
- ヘルパーメソッドを含む（例: `bucket.grantRead(lambda)`）
- ほとんどのユースケースで推奨される。AWS のベストプラクティスがエンコードされている
### L3 (Patterns)
- 複数リソースを組み合わせた高レベルのコンストラクト（例: `LambdaRestApi`）
- パターンがニーズに完全に合致する場合に使う
- 大幅なカスタマイズが必要なら避け、L2 に降りる

## コンストラクト設計パターン

### 単一責務
カスタムコンストラクトは1つの論理的な単位（サービス、データパイプラインの1段階、監視スタック）を表すべき。無関係なリソースをまとめて構築するコンストラクトは作らない。

### Props インターフェースパターン
```typescript
export interface OrderServiceProps {
  readonly vpc: ec2.IVpc;
  readonly table: dynamodb.ITable;
  readonly environment: string;         // 'dev' | 'staging' | 'prod'
  readonly alarmTopic?: sns.ITopic;     // optional props use ?
}

export class OrderService extends Construct {
  public readonly api: apigateway.RestApi;  // expose outputs as public readonly

  constructor(scope: Construct, id: string, props: OrderServiceProps) {
    super(scope, id);
    // ...
  }
}
```

### ルール
- 依存はprops経由で受け取る（依存性注入）。共有リソースをコンストラクト内で生成しない
- propsには具象型ではなくインターフェース型（`IVpc`, `ITable`）を使う。クロススタック参照が可能になる
- 出力は public readonly プロパティとして公開し、利用側のコンストラクトから使えるようにする
- オプションのpropsには、デフォルト挙動を説明するドキュメントを添える

## スタック構成

### 推奨構造
```
/infrastructure
  /bin
    app.ts              # CDK app entry point, environment configuration
  /lib
    /constructs         # Reusable L3 constructs
      order-service.ts
      monitoring.ts
    /stacks
      network-stack.ts      # VPC, subnets, security groups
      data-stack.ts         # DynamoDB, S3, RDS
      compute-stack.ts      # Lambda, ECS, API Gateway
      monitoring-stack.ts   # CloudWatch, alarms, dashboards
  /test
    order-service.test.ts
    data-stack.test.ts
```

### スタック分割のガイドライン
- ライフサイクルでスタックを分ける。一緒に変わるリソースは同じスタックに置く
- ステートフルなリソース（データベース、S3バケット）は、ステートレス（Lambda、API Gateway）とは別スタックに置く
- ステートフルなスタックはめったに変わらず、ステートレスなスタックは頻繁にデプロイされる
- クロススタック参照は控えめに使う。デプロイ結合を生むため

## 環境を意識したスタック

### パターン
```typescript
// bin/app.ts
const app = new cdk.App();
const env = app.node.tryGetContext('env') || 'dev';

const config = {
  dev:     { instanceType: 't3.small', minCapacity: 1, maxCapacity: 2 },
  staging: { instanceType: 't3.medium', minCapacity: 2, maxCapacity: 4 },
  prod:    { instanceType: 't3.large', minCapacity: 3, maxCapacity: 10 },
}[env];

new ComputeStack(app, `ComputeStack-${env}`, {
  env: { account: process.env.CDK_DEFAULT_ACCOUNT, region: 'us-east-1' },
  config,
});
```

### ルール
- アカウントIDやリージョンをハードコードしない。環境変数またはコンテキストを使う
- 全環境で同じコードを使い、差分はconfigでパラメータ化する
- 本番スタックは明示的な `env`（アカウント + リージョン）を指定する。デフォルトに頼らない

## CDK テスト

### アサーションテスト（きめ細かい検証）
```typescript
test('DynamoDB table has encryption enabled', () => {
  const app = new cdk.App();
  const stack = new DataStack(app, 'TestStack');
  const template = Template.fromStack(stack);

  template.hasResourceProperties('AWS::DynamoDB::Table', {
    SSESpecification: {
      SSEEnabled: true,
    },
  });
});
```

### スナップショットテスト（リグレッション検知）
```typescript
test('stack matches snapshot', () => {
  const app = new cdk.App();
  const stack = new DataStack(app, 'TestStack');
  const template = Template.fromStack(stack);
  expect(template.toJSON()).toMatchSnapshot();
});
```
- 意図的な変更を加えたあとは、スナップショットを意図的に更新する（`jest --updateSnapshot`）
- プルリクエストでスナップショット差分をレビューする。インフラの変更内容が正確にわかる

### 何をテストするか
- セキュリティプロパティ: 暗号化の有効化、パブリックアクセスのブロック、最小権限ポリシー
- 重要な設定: 保持ポリシー、バックアップ設定、オートスケーリングのパラメータ
- リソース数: 期待される Lambda 関数・テーブル・キューの数
- CDK 内部や CloudFormation の実装詳細はテストしない

## セキュリティのデフォルト

### 暗号化
- S3: `encryption: s3.BucketEncryption.S3_MANAGED`（最低限）または機微データにはKMS
- DynamoDB: `encryption: dynamodb.TableEncryption.AWS_MANAGED`（デフォルト）またはカスタマー管理KMS
- SQS: 機微なメッセージ内容には `encryption: sqs.QueueEncryption.KMS`
- EBS: アカウント設定でデフォルト暗号化を有効化する

### アクセス制御
- S3: `blockPublicAccess: s3.BlockPublicAccess.BLOCK_ALL`（公開静的コンテンツを配信する場合を除き常に）
- Lambda: IAMポリシーを手書きせず `grant*` メソッドを使う
- API Gateway: すべてのルートに認可を付ける（IAM、Cognito、または Lambda authorizer）

### ロギング
- S3: 専用のロギングバケットへのアクセスログを有効化する
- API Gateway: アクセスログと実行ログを有効化する
- Lambda: ログは自動的にCloudWatchへ送られる。保持期間を設定する（`logRetention: logs.RetentionDays.ONE_MONTH`）

### 最小権限
```typescript
// Good: specific grant
table.grantReadData(lambdaFunction);

// Bad: overly broad
lambdaFunction.addToRolePolicy(new iam.PolicyStatement({
  actions: ['dynamodb:*'],
  resources: ['*'],
}));
```

## コンプライアンス向け CDK Aspects

### 目的
Aspects はツリー内の全コンストラクトを訪問し、リソースを検証・警告・変更できる。

```typescript
class EncryptionChecker implements cdk.IAspect {
  public visit(node: IConstruct): void {
    if (node instanceof s3.CfnBucket) {
      if (!node.bucketEncryption) {
        Annotations.of(node).addError('S3 bucket must have encryption enabled');
      }
    }
  }
}

// Apply to the entire app
Aspects.of(app).add(new EncryptionChecker());
```

### よく使うコンプライアンス Aspects
- すべてのS3バケットが暗号化とパブリックアクセスブロックを備えているか検証する
- すべてのDynamoDBテーブルでポイントインタイムリカバリが有効か検証する
- すべてのLambda関数に予約済み同時実行数が設定されているか検証する
- すべてのセキュリティグループが 0.0.0.0/0 のインバウンドを許可していないか検証する
- すべてのリソースに必須のコスト配分タグを付ける
