# ユーザーストーリーのパターン

## 目的
素早くデリバリできる程度に小さく、工数を正当化できる程度に価値があり、曖昧さなくテストできる程度に明確なユーザーストーリーを書く。

## 標準フォーマット
```
As a [role], I want to [action], so that [benefit].
```

「so that（〜のために）」の節が最も重要である。これは価値を言語化することを強制する。ベネフィットを述べられないなら、そのストーリーが本当に必要か問い直す。

## INVEST基準

すべてのストーリーは6つの基準を満たすべきである。

- **Independent（独立）** — 他のストーリーに依存せず開発・デリバリできる
- **Negotiable（交渉可能）** — 詳細は議論の余地がある。ストーリーは契約書ではない
- **Valuable（価値がある）** — ユーザーまたはビジネスに価値を届ける（「データベースをセットアップする」ではない）
- **Estimable（見積もり可能）** — 必要な工数をチームが妥当に見積もれる
- **Small（小さい）** — 1スプリント内で完了できる（理想は1〜3日の作業量）
- **Testable（テスト可能）** — 明確な受け入れ基準が曖昧さなく「完了」を定義する

## ストーリー分割のパターン

ストーリーが大きすぎる場合、次のいずれかのパターンで分割する。

### 1. ワークフローの各ステップ
複数ステップのプロセスを個々のステップに分割する。
- 「ユーザーがチェックアウトを完了する」→ カートに追加、配送先入力、支払い入力、注文確認、確認メール受信

### 2. ビジネスルールのバリエーション
各ビジネスルールを個別のストーリーに切り出す。
- 「送料を計算する」→ 国内一律料金、国内重量ベース、国際配送、送料無料しきい値

### 3. データのバリエーション
扱うデータの種類や複雑さで分割する。
- 「顧客データをインポートする」→ CSVからインポート、APIからインポート、重複排除付きインポート、バリデーションエラー付きインポート

### 4. インターフェースのバリエーション
プラットフォームや操作モードで分割する。
- 「ユーザーがダッシュボードを見る」→ デスクトップレイアウト、モバイルレスポンシブレイアウト、キーボード操作対応版

### 5. 操作 / CRUD
作成・参照・更新・削除を別々のストーリーに分割する。
- Read（最もシンプルで即座に価値が出る）から始め、次に Create、Update、Delete の順

### 6. パフォーマンス / スケール
「動かす」ことと「速くする」ことを分ける。
- ストーリー1: 「ユーザーが商品を検索する（基本クエリ、1000件未満）」
- ストーリー2: 「ユーザーが100万件超のカタログを200ms未満のレスポンスで検索する」

## 受け入れ基準: Given/When/Then

### フォーマット
```
Given [precondition / initial state]
When [action / trigger]
Then [expected outcome / observable result]
```

### 例
```
Story: As a customer, I want to reset my password, so that I can regain access to my account.

AC 1:
Given I am on the login page
When I click "Forgot password" and enter my registered email
Then I receive a password reset link within 5 minutes

AC 2:
Given I have received a password reset link
When I click the link after 24 hours
Then I see a message that the link has expired with an option to request a new one

AC 3:
Given I am resetting my password
When I enter a password shorter than 8 characters
Then I see a validation error and the password is not changed
```

### ヒント
- ストーリーあたり受け入れ基準は3〜6件書く。少なすぎると曖昧、多すぎるとストーリーが大きすぎる兆候
- ハッピーパスだけでなく、必ずサッドパス（エラー、エッジケース、タイムアウト）も含める
- 受け入れ基準はテスト可能な表明である。QAがそのまま自動化できるべき

## 避けるべきアンチパターン

### 大きすぎる（実はエピック）
- **兆候**: 「As a user, I want a complete reporting system」
- **対処**: 個別のレポートに分割し、さらに各レポートをフィルタ／エクスポート／スケジュールで分割する

### 技術的すぎる（実装ストーリー）
- **兆候**: 「As a developer, I want to migrate the database to PostgreSQL」
- **対処**: ユーザー価値で言い換える。「As a user, I want search results in under 200ms」（これが移行を必要とする）

### 価値の記述がない
- **兆候**: 「As a user, I want to click the submit button」— 「so that」がない
- **対処**: 「なぜユーザーが気にするのか？」を問い続け、意味のあるベネフィットにたどり着く

### 複合ストーリー（タイトルに AND）
- **兆候**: 「As a user, I want to search AND filter AND sort results」
- **対処**: 検索・フィルタ・並べ替えの3つに分割し、それぞれ独立してデリバリ可能にする

### 解決策を指定している
- **兆候**: 「As a user, I want a dropdown menu with checkboxes」
- **対処**: UIではなくニーズを記述する。「As a user, I want to select multiple categories to narrow results」

## ストーリーマッピング

ストーリーを2次元のマップに整理する。
- **横軸**: ユーザージャーニーの各ステップ（左から右へ）
- **縦軸**: 優先度（上＝必須、下＝あると嬉しい）

マップに横線を引いてMVPを定義する。線より上のものが最初に出荷される。これにより、個別のストーリー一覧では見落とすジャーニーの抜けが明らかになる。

## 着手可能条件（Definition of Ready）チェックリスト
- [ ] ストーリーが標準フォーマットに従い、明確な価値記述がある
- [ ] INVEST基準を満たしている
- [ ] Given/When/Then で受け入れ基準を3〜6件書いている
- [ ] 依存関係を特定し、解消または受容している
- [ ] UXデザインをレビュー済み（UIに関わる場合）
- [ ] チームがストーリーを見積もり済み
