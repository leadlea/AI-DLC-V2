---
name: refactor
depth: Minimal
keywords:
  - refactor
  - clean up
  - simplify
description: 既存コードを整理する
---

# refactor scope

挙動を変えずに既存コードを整理するための Minimal 深度。`bugfix` と同様に ideation と operation をスキップするが、functional-design を加える——リファクタリングは構造を作り直すので、保たれる挙動の設計が重要になる。

## このステージを実行し、他を省略する理由

リファクタリングは、既知のコードベースに対する構造保存型の変更である。reverse-engineering（存在するものを理解する）、requirements-analysis（保つべき挙動を確定する）、functional-design（目標とする形）、その後 code-generation と build-and-test（適用し、既存スイートが緑のままか検証する）を実行する。`bugfix` と同じ理由で発見フェーズと operation フェーズをスキップする——新製品も新しいデプロイ面も無いからだ。ウォーキングスケルトンの儀式をスキップする3つの漸進的スコープの1つである。

## メンバーシップ

キーワードトリガー: `refactor`、`clean up`、`simplify`。initialization、reverse-engineering、requirements-analysis、functional-design、code-generation、build-and-test が実行され、残りは SKIP となる。
