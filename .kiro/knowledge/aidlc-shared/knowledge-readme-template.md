# チームナレッジ（Team Knowledge）

ここに markdown ファイルを追加すると、プロジェクト向けに AI-DLC エージェントの振る舞いを拡張できる。

## 仕組み

これらのディレクトリに置かれたファイルは、各ステージでエージェントに読み込まれる（組み込みの方法論の後に）。用途:
- 会社のコーディング標準・規約
- アーキテクチャ上の決定と技術スタックの選好
- ドメイン固有の用語とビジネスルール
- プロジェクト固有のパターン・アンチパターン

## ディレクトリ構成

> この表はスナップショット —— 正式なマッピングは各エージェントの frontmatter（`.kiro/agents/*.md`）にある。

| Directory | 用途 | 例となるファイル |
|-----------|---------|---------------|
| `shared/` | チーム全体の標準 | coding-standards.md, api-conventions.md |
| `aidlc-architect-agent/` | アーキテクチャ上の決定 | tech-stack.md, infrastructure-preferences.md |
| `aidlc-developer-agent/` | コーディングパターン | db-conventions.md, error-handling.md |
| `aidlc-quality-agent/` | テスト標準 | test-strategy.md, coverage-requirements.md |
| `aidlc-design-agent/` | UX/UI ガイドライン | design-system.md, accessibility.md |
| `aidlc-product-agent/` | プロダクト文脈 | roadmap.md, personas.md |
| `aidlc-devsecops-agent/` | セキュリティポリシー | security-baseline.md, compliance-rules.md |
| `aidlc-operations-agent/` | 運用ランブック | monitoring.md, incident-response.md |
| `aidlc-compliance-agent/` | コンプライアンス標準 | data-governance.md, audit-requirements.md |
| `aidlc-aws-platform-agent/` | クラウドインフラ | account-structure.md, service-limits.md |
| `aidlc-pipeline-deploy-agent/` | CI/CD 設定 | pipeline-standards.md, deployment-gates.md |
| `aidlc-delivery-agent/` | プロジェクト管理 | sprint-cadence.md, definition-of-done.md |

## フォーマット

ディレクトリに置かれた `.md` ファイルはすべて読み込まれる。特別な命名は不要。ファイルは焦点を絞る —— 1ファイル1トピックが最も扱いやすい。
