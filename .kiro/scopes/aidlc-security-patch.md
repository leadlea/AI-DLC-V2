---
name: security-patch
depth: Minimal
keywords:
  - security
  - CVE
  - vulnerability
  - patch
description: CVE 対応
---

# security-patch scope

CVE や脆弱性に素早く対応するための Minimal 深度。狭い経路を通す: コードを理解し（reverse-engineering）、セキュリティ要件を捕捉し（nfr-requirements）、修正してテストし（code-generation、build-and-test）、その後デプロイステージを通して出荷し、パッチが実際に本番に届くようにする。

## このステージを実行し、他を省略する理由

セキュリティパッチは緊急かつ漸進的で、デプロイされなければならない。発見と設計の儀式全体（ideation、application-design、units-generation、nfr-design、infrastructure-design）をスキップする——変更が限定的だからだ——が、`bugfix` と違って deployment-pipeline と deployment-execution を EXECUTE のまま保つ——デプロイされないパッチは脆弱性を塞がない。セキュリティ制約を記録するために nfr-requirements を実行する。ウォーキングスケルトンの儀式をスキップする3つの漸進的スコープの1つである。

## メンバーシップ

キーワードトリガー: `security`、`CVE`、`vulnerability`、`patch`。initialization、reverse-engineering、nfr-requirements、code-generation、build-and-test、deployment-pipeline、deployment-execution が実行され、残りは SKIP となる。
