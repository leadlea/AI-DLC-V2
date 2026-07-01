---
name: bugfix
depth: Minimal
keywords:
  - fix
  - bug
  - broken
description: 特定のバグを修正する
---

# bugfix scope

既存コードベースの特定の1つのバグを修正するための Minimal 深度。ideation を完全にスキップし（発見すべき新製品は無い）、現在のコードを理解するために reverse-engineering を実行し、修正の要件を引き出し、その上で生成とテストを行う。

## このステージを実行し、他を省略する理由

バグ修正は既知のシステムに対する漸進的な作業である。存在するものを理解し（reverse-engineering）、「修正済み」が何を意味するかを述べ（requirements-analysis）、変更して検証する（code-generation、build-and-test）必要がある。market-research、user-stories、application-design、operation フェーズは不要である——それらは新規の機能に属する。このスコープは、ウォーキングスケルトンの儀式をスキップする3つの漸進的スコープの1つである（`refactor` と `security-patch` と並んで）。ブートストラップすべきものが無いためだ。

## メンバーシップ

キーワードトリガー: `fix`、`bug`、`broken`（ワード境界で照合されるので "debug" や "fixture" はトリガーしない）。initialization、reverse-engineering、requirements-analysis、code-generation、build-and-test が実行され、残りは SKIP となる。
