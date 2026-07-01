# Security Guide

## OWASP Top 10（アプリケーションセキュリティのチェックリスト）

すべてのアプリケーションで、各カテゴリに対する防御を検証する:

1. **Broken Access Control（アクセス制御の不備）**: すべてのエンドポイントで認可を強制する。デフォルトで拒否する。オブジェクトレベルのアクセスを検証する（IDOR防止）。ディレクトリリスティングを無効化する。ログアウト時にセッションを無効化する。

2. **Cryptographic Failures（暗号化の失敗）**: 転送中の全データにTLS 1.2以上を使う。保存時に機微データを暗号化する（AES-256）。パスワードを平文で保存しない（saltを付けたbcrypt/argon2を使う）。独自の暗号を作らない。データの機微度を分類し、それに応じて保護する。

3. **Injection（インジェクション）**: すべてのデータベースクエリをパラメータ化する（文字列連結をしない）。クエリにはORMのメソッドを使う。すべての入力を検証・サニタイズする。Content Security Policyヘッダーを適用する。出力はコンテキストに応じてエンコードする（HTML、URL、JavaScript、CSS）。

4. **Insecure Design（安全でない設計）**: 設計時に脅威モデリングを行う（後付けではなく）。ユーザーごとにリソース消費を制限する。安全な設計パターンを使う（後述）。ビジネスロジックとセキュリティ制御を分離する。

5. **Security Misconfiguration（セキュリティ設定ミス）**: デフォルトアカウントとパスワードを削除する。不要な機能・サービスを無効化する。セキュリティヘッダーを設定する（HSTS、CSP、X-Frame-Options、X-Content-Type-Options）。依存関係にパッチを当て続ける。クラウドサービスの設定をレビューする（S3バケットポリシー、セキュリティグループ）。

6. **Vulnerable Components（脆弱なコンポーネント）**: software bill of materials（SBOM）を維持する。依存関係を週次でスキャンする。依存関係のバージョンをピン留めする。重大なCVEの緊急パッチ適用プロセスを持つ。未使用の依存関係を削除する。

7. **Authentication Failures（認証の失敗）**: ログインにレート制限を実装する（1分あたり5回）。パスワードの複雑さを強制する（12文字以上、一般的なパスワード禁止）。MFAをサポートする。安全なセッション管理を使う（HttpOnly、Secure、SameSiteクッキー）。通知付きのアカウントロックアウトを実装する。

8. **Data Integrity Failures（データ整合性の失敗）**: ソフトウェア更新とCI/CDパイプラインの整合性を検証する。署名済みアーティファクトを使う。信頼できないソースからのデータを検証する。デシリアライゼーションを保護する（ユーザーからのシリアライズオブジェクト受け入れを避ける）。

9. **Logging & Monitoring Failures（ロギングと監視の失敗）**: 認証イベント（成功と失敗）をログする。アクセス制御の失敗をログする。入力検証の失敗をログする。機微データ（パスワード、トークン、PII）はログしない。ログを集中管理された改ざん耐性のあるストレージへ送る。疑わしいパターンに対するアラートを設定する。

10. **SSRF（Server-Side Request Forgery）**: サーバーサイドリクエスト用のURLを検証・ホワイトリスト化する。内部ネットワーク（169.254.x.x、10.x.x.x、172.16-31.x.x）へのリクエストをブロックする。サーバー起点のリクエストではHTTPリダイレクトを無効化する。サーバーサイドリクエストの生のエラーメッセージを露出しない。

## STRIDE Threat Modeling（STRIDE脅威モデリング）

各コンポーネントとデータフローについて評価する:

| Threat | Question | Example Mitigation |
|--------|----------|-------------------|
| **S**poofing | 攻撃者がユーザーやサービスになりすませるか? | Authentication, mutual TLS, API keys |
| **T**ampering | データが転送中・保存中に改ざんされうるか? | Input validation, checksums, signed tokens |
| **R**epudiation | ユーザーが操作を否認できるか? | Audit logging, non-repudiation controls |
| **I**nformation Disclosure | 機微データが漏洩しうるか? | Encryption, access controls, data masking |
| **D**enial of Service | システムを利用不能にできるか? | Rate limiting, autoscaling, circuit breakers |
| **E**levation of Privilege | ユーザーが不正な権限を得られるか? | Least privilege, RBAC enforcement, input validation |

## Authentication & Authorization Patterns（認証・認可のパターン）

### Authentication（認証）
- **Session-based**: HttpOnly/Secure/SameSiteクッキーを使うサーバーサイドセッション。サーバーレンダリングのWebアプリに最適。
- **JWT**: 短い有効期限（アクセス15分、リフレッシュ7日）のステートレストークン。SPAとAPIに最適。アクセストークンはメモリに、リフレッシュトークンはHttpOnlyクッキーに保存する。
- **API Keys**: サービス間通信向け。定期的にローテーションする。最小権限にスコープする。
- **OAuth2/OIDC**: サードパーティ認証の委譲向け。PKCE付きのauthorization code flowを使う。implicit flowは決して使わない。

### Authorization（認可）
- **RBAC（Role-Based）**: ロールに権限を、ユーザーにロールを割り当てる。明確な階層に向く。
- **ABAC（Attribute-Based）**: ユーザー・リソース・アクション・環境の属性に基づいてルールを評価する。複雑でコンテキスト依存のポリシーに向く。
- **Object-Level**: リクエストしたユーザーが、要求された特定リソースへのアクセス権を持つことを常に検証する。クライアント提供の所有権主張を決して信用しない。

## Data Protection Requirements（データ保護要件）

データを階層に分類し、制御を適用する:

| Tier | Examples | At Rest | In Transit | Access | Retention |
|------|----------|---------|------------|--------|-----------|
| Public | Marketing content | 不要 | HTTPS preferred | Open | Indefinite |
| Internal | Business docs | Encrypted volume | HTTPS required | Authenticated | Per policy |
| Confidential | PII, financial | AES-256, key rotation | TLS 1.2+ required | Role-restricted | Minimized |
| Restricted | Passwords, keys | HSM/KMS, separate storage | mTLS | Named individuals | Shortest possible |

## Secure Coding Practices Checklist（セキュアコーディング実践チェックリスト）

コードレビューでは次を検証する:
- [ ] すべてのユーザー入力を検証している（型、長さ、範囲、フォーマット）
- [ ] SQLクエリをパラメータ化している（文字列補間なし）
- [ ] 出力をコンテキストに応じてエンコードしている（HTML、URL、JS）
- [ ] 保護対象の各エンドポイントで認証をチェックしている
- [ ] アクセス対象の特定リソースについて認可をチェックしている
- [ ] 機微データをログしていない（パスワード、トークン、PII）
- [ ] エラーメッセージが内部詳細を露出しない（スタックトレース、SQLエラー）
- [ ] ファイルアップロードを検証している（型、サイズ、マルウェアスキャン）
- [ ] CORSが期待するオリジンのみを許可するよう設定されている
- [ ] 認証と高コストな操作にレート制限を適用している
- [ ] シークレットを環境/シークレットマネージャーから読み込み、ハードコードしていない
