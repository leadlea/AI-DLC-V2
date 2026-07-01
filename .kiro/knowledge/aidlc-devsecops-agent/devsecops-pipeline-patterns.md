# DevSecOps Pipeline Patterns

セキュリティをCI/CDパイプラインの各ステージへ統合し、検知を左（開発初期）へシフトし、自動化されたゲートで強制する。

## Shift-Left Security Principles（セキュリティの左シフト原則）

- 脆弱性はできるだけ早く見つける。デプロイ後ではなく、IDE内、コミット時、CI中に見つける。
- セキュリティチェックは初期ステージでは高速かつ非ブロッキング（警告）にし、後段のステージで強制的（ゲート）にする。
- セキュリティの検出事項はバグと同じように扱う。通常のスプリントサイクル内で追跡・優先度付け・修正する。
- セキュリティは門番機能ではなく、共有された責任である。ツールと教育で開発者を支援する。

## SAST — Static Application Security Testing（静的アプリケーションセキュリティテスト）

**目的**: ソースコードを実行せずに脆弱性を解析する。

**ツール**:
- **Amazon CodeGuru Reviewer**: Java・Python向けのML駆動コードレビュー。CodeCommitとGitHubに統合する。
- **SonarQube / SonarCloud**: 多言語対応の静的解析。セキュリティ・信頼性・保守性をカバーする。
- **Semgrep**: 軽量なパターンベースのスキャン。高速で、カスタムルールに対応し、チーム標準の強制に向く。
- **Bandit**（Python）、**ESLint security plugins**（JavaScript/TypeScript）。

**パイプライン統合**:
- すべてのプルリクエストでSASTを実行する。検出事項はPRコメントまたはアノテーションとして報告する。
- 深刻度のしきい値を定義する。Critical/Highの検出ではマージをブロックし、Mediumでは警告する。
- 受容したリスク用の抑制ファイルを維持する（正当化理由と失効日を添える）。

## DAST — Dynamic Application Security Testing（動的アプリケーションセキュリティテスト）

**目的**: 稼働中のアプリケーションに細工したリクエストを送り、実行時の脆弱性を見つける。

- 本番ではなく、ステージングまたは短命な環境に対して実行する。
- ツール: OWASP ZAP（オープンソース）、Burp Suite（商用）、ネットワークスキャン用のAWS Inspector。
- テスト環境へのデプロイ後に、CDパイプラインへ統合する。
- DASTはSASTを補完する。それぞれ異なる脆弱性クラスを捕捉する。

## Dependency Vulnerability Scanning（依存関係の脆弱性スキャン）

**目的**: サードパーティライブラリと推移的依存関係に含まれる既知のCVEを検出する。

**ツール**:
- **Amazon Inspector**: EC2インスタンス・Lambda関数・ECRイメージのソフトウェア脆弱性をスキャンする。
- **Snyk**: 開発者中心。npm・pip・Maven・Goモジュールに対応。修正PRを提供する。
- **Dependabot**（GitHubネイティブ）: 脆弱性アラート付きの自動依存関係更新PR。
- **npm audit / pip-audit / cargo audit**: ローカルでの手早いチェック向けの言語レベル組み込みツール。

**パイプライン統合**:
- 毎ビルドでスキャンする。既知のエクスプロイトがあるCritical/High深刻度のCVEではビルドを失敗させる。
- サプライチェーンの透明性のため、SyftまたはTrivyでSBOM（Software Bill of Materials）を生成する。
- 少なくとも月次で依存関係をレビュー・更新する。DependabotやRenovateで自動化する。

## IaC Security Scanning（IaCセキュリティスキャン）

**目的**: デプロイ前にInfrastructure-as-Code内の設定ミスを検出する。

**ツール**:
- **cfn-lint**: CloudFormationリンター。構文とベストプラクティスを検証する。
- **cfn-nag**: CloudFormationの静的解析。過度に緩いIAMポリシーや暗号化されていないリソースを見つける。
- **Checkov**: マルチフレームワークスキャナー（CloudFormation、Terraform、CDK、Kubernetes）。カスタムルールを持つpolicy-as-code。
- **cdk-nag**: CDKネイティブ。CDKコンストラクトをAWS SolutionsルールおよびNIST/HIPAAパックと照合する。

**パイプライン統合**:
- `cdk synth` や `cfn deploy` の前にIaCスキャンを実行する。High検出でパイプラインを失敗させる。
- cdk-nagをCDK Aspectとして使い、違反をデプロイ後ではなく合成（synthesis）時に捕捉する。
- 例外ルールはコード内に（帯域外ではなく）維持し、正当化理由コメントを必須にする。

## Secret Detection（シークレット検出）

**目的**: 認証情報・APIキー・トークンがソース管理へコミットされるのを防ぐ。

**ツール**:
- **git-secrets**（AWS Labs）: AWS認証情報に一致するパターンをブロックするpre-commitフック。
- **truffleHog**: git履歴を走査し、高エントロピー文字列や既知のシークレットパターンを検出する。
- **Gitleaks**: 高速で設定可能。CIとpre-commitに対応。優れたデフォルトルールセット。
- **GitHub secret scanning**: GitHubリポジトリ組み込み。既知プロバイダのシークレットがコミットされるとアラートする。

**ベストプラクティス**:
- すべての開発者マシンでシークレット検出のpre-commitフックをインストールする。
- 見逃したpre-commitフックのバックアップとして、CIでシークレットスキャンを実行する。
- シークレットがコミットされた場合: 直ちに失効させ、ローテーションし、その後git履歴をクリーンにする。
- シークレットはAWS Secrets ManagerまたはSSM Parameter Storeに保存し、コードや環境ファイルには決して置かない。

## Container Image Scanning（コンテナイメージスキャン）

**目的**: コンテナイメージ内のOSレベル・アプリケーションレベルの脆弱性を検出する。

- **Amazon ECR image scanning**: Basic（Clairベース）とEnhanced（Inspector駆動）のスキャン。
- **Trivy**: 包括的なオープンソーススキャナー。OSパッケージ・言語ライブラリ・IaCファイルをカバーする。
- ECRへのpush時とデプロイ前にイメージをスキャンする。Critical検出があるイメージのデプロイはブロックする。
- 攻撃対象領域を減らすため、最小限のベースイメージ（distroless、Alpine）を使う。
- 新たに公開されたCVEを取り込むため、週次でイメージを再ビルド・再スキャンする。

## Security Gates in CI/CD（CI/CDのセキュリティゲート）

各パイプラインステージで明確な合否基準を定義する:

| Stage | Gate | Action on Failure |
|-------|------|-------------------|
| Commit | Secret detection | コミットをブロック（pre-commitフック） |
| PR | SAST scan | Critical/Highでマージをブロック |
| Build | Dependency scan | エクスプロイトのあるCriticalでビルドを失敗 |
| Build | IaC scan | Highでビルドを失敗 |
| Deploy to staging | DAST scan | 本番への昇格をブロック |
| Deploy to prod | Image scan | Criticalでデプロイをブロック |
| Post-deploy | Inspector continuous scan | アラートしチケットを作成 |

例外は、セキュリティチームの承認を要し自動で失効する期限付きの免除（waiver）として自動化する。
