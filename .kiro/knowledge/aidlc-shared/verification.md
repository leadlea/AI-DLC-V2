# 自動検証 — フェーズ境界のトレーサビリティチェック

## 検証が走るタイミング

| トリガー | チェック内容 |
|---------|---------------|
| **Ideation → Inception** | Intent → Scope → Intent Backlog の整合性。すべての scope 項目に feasibility の裏付けがあること |
| **Inception → Construction** | Requirements → Stories → Architecture の整合性。すべての story が requirements にトレースされ、architecture がすべての story をカバーすること |
| **Construction → Operation** | Architecture → Code → Tests の整合性。すべての code が design にトレースされ、受け入れ基準に対するテストカバレッジがあること |
| **オンデマンド** | 人間が任意の時点で検証を要求できる |
| **ステージ完了時** | 軽量な自己チェック: この stage の出力は前 stage の出力を参照しているか |

## トレーサビリティマトリクス

検証システムは `aidlc-docs/verification/traceability.md` を生成し、次をマッピングする:
- Intent → Requirement → Story → Architecture Component → Code Module → Test Suite

ステータス表示:
- Fully traced — intent からテストまで連鎖が完全
- Partially traced — 連鎖にギャップあり（具体的なギャップを特定）
- Orphan — 上流リンクを持たない成果物が存在

## フェーズチェックの出力

各フェーズ境界チェックは `aidlc-docs/verification/phase-check-[phase].md` を生成する:
- カバレッジ率（story を持つ requirements、component を持つ stories など）
- 警告（不完全なマッピング）
- 整合性チェック（フェーズ間に矛盾がないこと）
- 人間の承認チェックボックス

## 検証プロセス

1. 完了したフェーズのすべての成果物を読む
2. トレーサビリティ連鎖を構築する
3. ギャップ、orphan、矛盾を特定する
4. 検証レポートを生成する
5. レビューのためユーザーに提示する
6. 監査に `PHASE_VERIFIED` をログする
