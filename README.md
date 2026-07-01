# AI-DLC Workflows v2 — 日本語ローカライズ版（Kiro IDE ハーネス）

[awslabs/aidlc-workflows](https://github.com/awslabs/aidlc-workflows) の **v2（aidlc 2.1.4）/ `dist/kiro-ide` ハーネス** を日本語化した非公式の派生物です。
散文（説明・手順・ルール・ペルソナ）を日本語に翻訳し、決定論エンジンが照合する**機械トークンは英語のまま凍結**しています。

> **Disclaimer / 免責**: これは AWS の公式配布物ではありません。AI-DLC 方法論および元コードは Amazon.com, Inc.（考案: Raja SP @ AWS）によるもので、[MIT No Attribution (MIT-0)](./LICENSE) で公開されています。本リポジトリはその日本語ローカライズであり、AWS とは無関係です。

---

## これは何か

AI-DLC（AI-Driven Development Life Cycle）は、AI駆動のソフトウェア開発を反復可能・追跡可能なフェーズに構造化しつつ、要所で人間が判断を持つ方法論です。v2 は **決定論エンジン型ハーネス**で、`aidlc-orchestrate.ts` が「次の1手」を1つだけ返し、AI（コンダクター）はそれを実行して報告する、というフォワーディングループで動きます。

- 対象ハーネス: **Kiro IDE**（`.kiro/` + `aidlc/` + `AGENTS.md`）
- バージョン: aidlc 2.1.4
- 健全性検査: `--doctor` **31 passed / 0 failed**（翻訳後も回帰なし）

## 何を翻訳し、何を凍結したか

| 対象 | 方針 |
|---|---|
| 散文（skills / stages / protocols / scopes / knowledge / agents / AGENTS.md） | **日本語に翻訳** |
| ステージスラッグ・scope名・keyword・frontmatterキー・enum値・agent名・artifact名・監査イベント名・チェックボックス字形・`[Answer]:`・`units:`・sensor id・自動生成テーブル・コマンド・パス・コードブロック | **英語のまま凍結**（エンジンが機械的に照合するため） |

翻訳・凍結の詳細ルールと英日対訳表は
[`aidlc/spaces/default/knowledge/aidlc-shared/glossary.md`](./aidlc/spaces/default/knowledge/aidlc-shared/glossary.md) を参照。

## クイックスタート

```bash
# 前提: bun を PATH に導入
#   macOS/Linux: curl -fsSL https://bun.sh/install | bash
#   Windows:     powershell -c "irm bun.sh/install.ps1 | iex"
# 注意: 非対話シェルは ~/.zshenv / ~/.bashrc を読む（~/.zshrc は読まない）

# 健全性確認
bun .kiro/tools/aidlc-utility.ts doctor      # 31 passed / 0 failed を確認

# Kiro IDE で開始（作りたいものを記述、スコープは自動検出）
/aidlc 電卓アプリを作りたい
```

Kiro IDE では `.kiro/settings/cli.json` により `aidlc` がデフォルトエージェントになります。設定・フックを読み直すため、初回はウィンドウのリロード（Developer: Reload Window）を推奨します。

## 磨き込みのルール（重要）

1. 散文は自由に改善してよい。ただし**機械トークン（glossary §1）は英語のまま凍結**。迷ったら凍結。
2. stage の `condition:` を変えたら**必ず再コンパイル**: `bun .kiro/tools/aidlc-graph.ts compile` → `compile --check`（`doctor` 単体ではドリフトを検知できない）。
3. scope を変えたら `bun .kiro/tools/aidlc-utility.ts scope-table --check`。
4. 各バッチの最後に `bun .kiro/tools/aidlc-utility.ts doctor` で回帰確認。

## 元プロジェクト / Upstream

- Methodology & original harness: [awslabs/aidlc-workflows](https://github.com/awslabs/aidlc-workflows)（`v2` ブランチ, `dist/kiro-ide`）
- 方法論の解説: [AWS DevOps Blog — AI-Driven Development Life Cycle](https://aws.amazon.com/blogs/devops/ai-driven-development-life-cycle/)

## License

[MIT No Attribution (MIT-0)](./LICENSE) — Copyright Amazon.com, Inc. or its affiliates.
日本語ローカライズ部分も同ライセンスで提供します。
