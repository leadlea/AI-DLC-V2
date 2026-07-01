---
name: mvp
depth: Standard
keywords:
  - mvp
  - minimum viable
description: 運用を省き、コアを出荷する
---

# mvp scope

Standard 深度だが、コアを速く出荷するためにワークフローの前後を刈り込む。ideation は縮小された儀式で走り（market-research なし、team-formation なし、approval-handoff なし）、operation フェーズ全体はスキップされる——MVP は製品を証明するのであって、まだ本番運用の重みを担わない。

## このステージを実行し、他を省略する理由

完全な inception と construction のパスは EXECUTE のまま: MVP も設計・コード・テストを必要とする本物のソフトウェアである。スキップするのは、スケール時にのみ報われる発見のオーバーヘッド（market-research、team-formation）と、最初の証明を過ぎた製品に属する operation ステージ（deployment-pipeline、environment-provisioning、deployment-execution、observability-setup、incident-response、performance-validation、feedback-optimization）である。MVP が卒業したら `feature` または `enterprise` に昇格する。

## メンバーシップ

キーワードトリガー: `mvp`、`minimum viable`。initialization、縮小された ideation セット、inception のすべて、construction のビルド経路が走る。operation は丸ごとスキップされる。
