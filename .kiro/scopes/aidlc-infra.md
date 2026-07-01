---
name: infra
depth: Standard
keywords:
  - infrastructure
  - deploy
  - infra
description: インフラの変更
---

# infra scope

インフラ変更のための Standard 深度。グラフの後半に寄りかかる唯一のスコープである: ideation とアプリケーションコードの construction ステージをスキップし、代わりに practices-discovery、NFR 設計パス、infrastructure-design、CI パイプライン、そして operation の完全なデプロイ＋可観測性セットを実行する。

## このステージを実行し、他を省略する理由

インフラ作業は製品機能に関するものではないので、ideation、user-stories、application-design、units-generation、code-generation はスキップされる。それはシステムがどうプロビジョニングされ運用されるかに関するものなので、operation ステージ（deployment-pipeline、environment-provisioning、deployment-execution、observability-setup）と、それらに供給する NFR・インフラ設計が EXECUTE になる。これは `reverse-engineering` が SKIP になる唯一のスコープであり——インフラ変更はアプリケーションのソースではなくデプロイトポロジーから始まる——operation フェーズを実行する enterprise/feature 以外で唯一のスコープである。

## メンバーシップ

キーワードトリガー: `infrastructure`、`deploy`、`infra`。initialization、practices-discovery、requirements-analysis、NFR＋インフラ設計ステージ、ci-pipeline、そして deployment/provisioning/observability の operation ステージが実行される。
