# ルールファイルの読み取り

> **対象読者**: `.kiro/steering/` からチームが affirm（確認・採択）した
> プラクティスを読む必要のあるすべてのエージェント。
> **このファイルの所有者**: framework。
> `aidlc-pipeline-deploy-agent/branching-strategies.md` およびプラクティスを
> 意識した挙動を採用する他エージェントから参照される。

ルール名前空間は、ワークフロー開始時に strict-additive（厳密加算）な5層チェーン
`org → team → project → phase → stage` を通じて解決される。`aidlc-org.md` は
framework デフォルトを保持し、`aidlc-team.md` はこのチームが affirm した
プラクティスを持ち（practices-discovery が投入する）、`aidlc-project.md` は
プロジェクト単位の特殊化を加え、`aidlc-phase-<phase>.md` は stage の frontmatter
`phase: <name>` フィールドが対応する phase ルールのファイル名へのプル・インポートに
なるためアタッチされる。stage ルール（`aidlc-stage-<slug>.md`）は将来のための予約。
コンパイルは解決済みチェーンを各 stage ノードの `rules_in_context` に焼き込む。
適用可能なルールはすべてチェーンに現れ、実行時に脱落するものは無い。
このファイルは、これらの層を安全に読む方法を説明する。

---

## 1. 空テンプレートの検出

ルールセクションが **空** であるとは、その本文の空行以外の全行が `<!--` で始まるか、
空白のみである状態を指す。テンプレートは affirm 後の状態例を示す HTML コメントの
プレースホルダを同梱している。チームがプラクティスを affirm するまでは、この規則により
すべてのセクションが空となる。

セクションを読んで空だった場合は、次の層へフォールバックする（§ 3 参照）。
例示された散文をパースしてはならない。コメントは人間の読み手のためのものであり、
エージェントの推論のためではない。

空セクションの例:

```
## Way of Working

<!-- Populated by practices-discovery affirmation. Example after affirmation:
"We squash-merge to `main`. Trunk-based; feature branches resolve in 1-2 days." -->
```

投入済みセクションの例:

```
## Way of Working

We squash-merge to `main`. Trunk-based; feature branches resolve in 1-2 days.
```

本文の1行目が `<!--` であることが空のシグナル、本文の2行目が散文であることが
投入済みのシグナルである。

---

## 2. 意味トピックによるマッチング

見出しの形は `aidlc-team.md`、`aidlc-org.md`、およびそれらを消費する
per-agent KB の間でドリフトしうる。**トピック** でマッチさせること。完全一致の
見出し文字列ではマッチさせない。

**way of working / branching / merge** トピックの場合:
- `## Way of Working` 見出しの完全一致を優先する。
- `branch`、`merge`、`way` を含む任意の `## ` 見出しにフォールバックする
  （大文字小文字を区別しない）。

**walking skeleton** トピックの場合:
- `## Walking Skeleton` を優先する。
- `skeleton` を含む任意の見出しにフォールバックする（大文字小文字を区別しない）。

**testing** トピックの場合:
- `## Testing Posture` を優先する。
- `test` を含む任意の見出しにフォールバックする（大文字小文字を区別しない）。

**deployment** トピックの場合:
- `## Deployment` を優先する。
- `deploy` または `release` を含む任意の見出しにフォールバックする
  （大文字小文字を区別しない）。

**code style** トピックの場合:
- `## Code Style` を優先する。
- `style` または `format` を含む任意の見出しにフォールバックする
  （大文字小文字を区別しない）。

複数の候補見出しがフォールバックでマッチする場合は、ドキュメント順で最初に
出現するものを優先する。

---

## 3. フォールバックチェーン

各トピックについて、層を順にたどり、最初に見つかった非空セクションを返す:

1. **`.kiro/steering/aidlc-team.md`** — チームが affirm したプラクティス。
   一次ソース。
2. **`.kiro/steering/aidlc-org.md`** — チームの語り口で書かれた framework
   デフォルト。常に投入済み。
3. **ハードコードされたデフォルト** — 両方の層が空のときのみ使用される
   （practices-discovery 実行前の greenfield 初回、またはプロジェクトが
   practices-discovery を SKIP した場合）。

ハードコードされたデフォルトは以下:

| トピック | デフォルト |
|---|---|
| Way of Working | trunk-based development; base `main`, target `main`; squash-merge |
| Walking Skeleton | always run on greenfield scopes (mvp, enterprise, feature); skip on bugfix, refactor, security-patch |
| Testing Posture | TDD encouraged but not enforced; the test-strategy axis governs volume |
| Deployment | trunk-based with on-merge staging deploy; production gate is human-approved |
| Code Style | defer to project linter/formatter configuration |

フォールバックチェーンが層3まで降りる必要が生じたら、`PRACTICES_SECTION_EMPTY`
（advisory-only）を emit し、doctor および下流の可観測性が、affirm 済みチーム
プラクティスではなく framework デフォルトで動作しているプロジェクトをフラグ
できるようにする。

---

## 4. 読み取りプロトコル（擬似コード）

```
def read_practice(topic):
  for layer in [aidlc-team.md, aidlc-org.md]:
    section = match_section(layer, topic)  # § 2
    if section and not is_empty(section):  # § 1
      return section
  return hardcoded_default(topic)          # § 3
```

このプロトコルは意図的に同期的で副作用を持たない。エージェントはツール呼び出しを
形づくるときにこれを呼び、オーケストレーターは質問プロンプトを形づくるときに
これを呼ぶ。両方のサーフェスが同じフォールバックチェーンを使うため、ディスパッチを
またいでユーザーに見える挙動が一貫する。

---

## 5. 具体例 — aidlc-pipeline-deploy-agent が way-of-working を読む

オーケストレーターは Bolt 作成時に `aidlc-pipeline-deploy-agent` をディスパッチする。
このエージェントの仕事は、チームの意図を `aidlc-worktree create --slug
<slug> --base <branch>` へマッピングすることである。次を読む:

1. `aidlc-team.md` の `## Way of Working` → 空（新規テンプレート）。
2. `aidlc-org.md` の `## Way of Working` → "trunk-based; base `main`, target
   `main`; squash-merge"。
3. オーケストレーターに `{base: "main", strategy: "squash"}` を、エージェントの
   `aidlc-worktree` 呼び出しと併せて返す。

もし `aidlc-team.md` の `## Way of Working` が "We use GitFlow with
`develop` as the integration branch" と読めていたら、エージェントはそれを
`--base develop` にマッピングする。同じフォールバックチェーンで、投入済みの層が勝つ。

もし両方の層が空だった場合（practices-discovery を SKIP したプロジェクト）、
エージェントは `PRACTICES_SECTION_EMPTY` を emit し、ハードコードされた
デフォルト `{base: "main", strategy: "squash"}` を適用する。doctor がこれを
可視化するので、チームは後で自分たちのプラクティスを取り込みたければ
practices-discovery を実行できる。
