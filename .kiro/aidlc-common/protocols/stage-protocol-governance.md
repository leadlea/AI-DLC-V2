# Stage Protocol: Phase Boundary Verification

このファイルはフェーズ遷移時（Ideation, Inception, Construction の各終了時）に読み込む。注意: initialization→ideation の遷移にはガバナンス境界チェックは無い。
これは `stage-protocol.md` の補足である——メインのプロトコルは引き続き適用される。

> 修正を耐久性のあるルールとして捕捉することは、`stage-protocol.md` の §13 Learnings Ritual（`aidlc-learnings.ts` を介した tool-as-actor ループ）が担当し、ここでは扱わない。このファイルはフェーズ境界のトレーサビリティ検証のみを扱う。

---

## 13. Phase Boundary Verification

各フェーズ遷移（Ideation→Inception（approval-handoff→reverse-engineering）、Inception→Construction（delivery-planning→functional-design）、Construction→Operation（ci-pipeline→deployment-pipeline））で、トレーサビリティ検証を実行する。

### 検証するタイミング
- 各フェーズの最後のステージが承認された後
- 次のフェーズの最初のステージが始まる前
- ユーザーが `/aidlc --status` で検証を要求した場合、随時

### 検証プロセス
1. `.kiro/knowledge/aidlc-shared/verification.md` から検証方法論を読む
2. フェーズ固有のトレーサビリティチェックを実行する
3. 結果を `<record>/verification/[phase-boundary]-verification.md` に書く
4. 検証が失敗した場合、先へ進む前に問題をユーザーに提示する:
   - 欠落したトレーサビリティリンク（例: 設計の無い要件）
   - 孤立した成果物（要件の無い設計）
   - フェーズ出力間の不整合
5. `PHASE_VERIFIED` イベントを `<record>/audit/<host>-<clone>.md` にログする

### フェーズ境界チェック
**Ideation → Inception**: インテントが捕捉され、スコープが定義され、実現可能性が確認され、イニシアティブが承認されている
**Inception → Construction**: 全要件が設計へトレースされ、ユニットが定義され、デリバリープランが承認されている
**Construction → Operation**: 全ユニットが構築・テストされ、CI パイプラインが構成され、インフラが設計されている
