---
name: poc
depth: Minimal
keywords:
  - proof of concept
  - prototype
  - poc
  - spike
description: 実現可能性を素早く検証する
---

# poc scope

実現可能性を素早く検証することを狙った Minimal 深度のスコープ。動くコードに
到達する最小経路を除き、ほぼすべてを省略する。インテントを捕捉し、既存コードを
リバースエンジニアリングし、要件を引き出し、その上で生成とテストを行う。
設計の儀式も、運用も、デリバリー計画も行わない。

## このステージを実行し、他を省略する理由

PoC（概念実証）が答えるべき問いは1つ——「これは実現できるか？」。そのため、
答えに到達するステージだけを残す: intent-capture、reverse-engineering、
requirements-analysis、code-generation、build-and-test。残り
（application-design、units-generation、nfr 関連、operation フェーズ）を
あえて捨てるのが要点で、スパイクは使い捨てだからだ。答えが「はい」なら、
`feature`／`mvp` に再スコープし、本番ビルドでフルのアークを回す。

## メンバーシップ

キーワードトリガー: `proof of concept`、`prototype`、`poc`、`spike`。
初期化（initialization）と薄い feasibility 経路は実行し、それ以外はすべて
SKIP となる。
