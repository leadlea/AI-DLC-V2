# Reverse Engineering Artifact Templates

## 出力構造

すべてのRE成果物は `aidlc/spaces/<active-space>/codekb/<repo>/` 配下に作成される。これはインテント間で共有される永続的なリポジトリ単位のコード知識ベースであり、`codekb-path --repo <repo>` ツールが解決するスペースレベルのディレクトリである。

### 必須の成果物

1. **business-overview.md** — ビジネスドメインの文脈、目的、主要機能
2. **architecture.md** — システムアーキテクチャ、パターン、コンポーネント間の関係、Mermaid図
3. **code-structure.md** — パッケージ/モジュール構成、ファイル分類、コードパターン
4. **api-documentation.md** — 外部・内部のAPI境界面、エンドポイント、契約
5. **component-inventory.md** — 責務と依存関係を含む完全なコンポーネント一覧
6. **technology-stack.md** — 言語、フレームワーク、ライブラリとそのバージョン
7. **dependencies.md** — 外部依存、パッケージ間の内部依存
8. **code-quality-assessment.md** — テストカバレッジ、リンティング、CI/CD、ドキュメント品質、技術的負債
9. **reverse-engineering-timestamp.md** — リバースエンジニアリングの実施記録（日付、可能ならコミットハッシュ、分析範囲）

### Developer Code Scan Template

```markdown
## Developer Code Scan Results

### Packages Found
- [package name] — [type] — [language] — [purpose]

### Build System
- **Type**: [build system]
- **Config Files**: [list]
- **Build Dependencies**: [package → package relationships]

### APIs Discovered
- [API type] — [location] — [endpoints/methods count]

### Frameworks & Libraries
- [name] — [version] — [purpose]

### Test Coverage
- **Test Directories**: [list]
- **Test Frameworks**: [list]
- **Coverage Config**: [present/absent]

### Code Quality Indicators
- **Linting**: [tool and config location]
- **CI/CD**: [pipeline files found]
- **Documentation**: [README presence, doc comments quality]

### Technical Debt Signals
- [signal description and location]
```

### Architecture Synthesis Template

```markdown
## Architecture Analysis

### System Overview
[High-level description of the system]

### Architectural Style
[Monolithic / Microservices / Serverless / Hybrid — with evidence]

### Component Relationships
[Mermaid diagram showing component interactions]

### Data Flow
[How data moves through the system]

### Key Design Decisions
[Notable architectural choices and their implications]

### Improvement Opportunities
[Areas where the architecture could be strengthened]
```
