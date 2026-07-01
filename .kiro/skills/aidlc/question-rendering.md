# 質問の描画（Question Rendering）——Kiro CLI ハーネス付属書

このファイルは、`aidlc-common/protocols/stage-protocol.md` の「Structured questions」が要求する構造化質問を、**このハーネス** がどう描画するかを定義する。プロトコルとステージファイルはハーネス中立である: それらは *構造化質問を提示せよ* と言い、フェンス付き ` ```question ` 仕様ブロックを携える。この付属書は、その契約を具体的な機構に束ねる唯一の場所である。

## 機構

Kiro CLI には構造化質問ツールが無いため、すべての構造化質問は **チャット内の番号付き散文選択肢** として描画され、ユーザーは番号（またはフリーテキスト）で回答する。仕様は次のように描画する:

```question
prompt: "[Stage Name] complete. How would you like to proceed?"
header: Approval
multiSelect: false
options:
  - label: Approve
    description: Continue to [next stage]
  - label: Request Changes
    description: Provide revision feedback
```

は次になる:

```
**Approval** — [Stage Name] complete. How would you like to proceed?

1. **Approve** — Continue to [next stage]
2. **Request Changes** — Provide revision feedback
3. **Other** — describe what you want instead

Reply with a number (or just tell me).
```

ルール:

- **ヘッダーを太字にし**、次にプロンプト、次に仕様の順で番号付き選択肢を並べる。推奨選択肢がある質問では、それを最初に並べ、ラベルに "(Recommended)" を付す。
- **常に "Other" の逃げ道を最後の番号として付す**——仕様の options には含まれない（Claude Code では UI が提供する。ここではあなたが描画する）。
- **multiSelect: true** → 「該当するすべての番号で回答してください（例: 1, 3）」と言う。
- **回答の捕捉**: ユーザーの番号を正確な選択肢 `label` に戻し、そのラベルをそのまま記録する（プロトコル: User Input を要約しない）。選択肢に明確に一致するフリーテキスト回答はその選択肢とみなす。それ以外は "Other" 回答——プロトコルに従って扱う（議論し、最終選択を再度尋ねる）。
- **バッチング**: 質問あたりの選択肢数にハーネスの制限は無いが、バッチは読みやすく保つ——1メッセージあたり最大4問程度、選択肢が5つ以上のときは1メッセージ1問を優先する。質問の **ファイル** が権威ある記録のままである。
- **創発的選択肢なし**: 仕様の選択肢（＋Other）だけを正確に描画する。NO EMERGENT BEHAVIOR ルールは仕様だけでなく描画にも適用される。
