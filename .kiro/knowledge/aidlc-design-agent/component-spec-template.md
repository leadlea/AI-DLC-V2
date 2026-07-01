# コンポーネント仕様テンプレート

このテンプレートは、`interaction-spec.md`（ステージ 1.5 Refined Mockups）や、詳細な UI コンポーネント定義を必要とするあらゆるステージでの、コンポーネント単位の仕様記述に使う。

---

## [Component Name]

| Field | Value |
|---|---|
| Component | [name] |
| Description | [目的を一言で] |
| Category | [input / display / layout / navigation / feedback] |

### States

| State | Description | Trigger |
|---|---|---|
| default | 初期描画状態 | page load |
| hover | 要素上にカーソルがある | mouseover |
| focus | キーボードフォーカス | Tab key / click |
| disabled | 非インタラクティブ | prop disabled=true |
| loading | 非同期処理の待機中 | async op in progress |
| error | 検証エラーまたはシステムエラー | validation failure |
| empty | 表示するデータがない | no data |

### Props / Inputs

| Prop | Type | Required | Default | Description |
|---|---|---|---|---|
| [prop-name] | [string \| boolean \| number \| object] | [yes/no] | [値 または —] | [何を制御するか] |

### Responsive Behaviour

| Breakpoint | Behaviour |
|---|---|
| mobile (<768px) | [レイアウト/表示の変化] |
| tablet (768–1024px) | [レイアウト/表示の変化] |
| desktop (>1024px) | [デフォルトレイアウト] |

### Accessibility

| Requirement | Implementation |
|---|---|
| ARIA role | [role — 例: button, listbox, dialog] |
| Keyboard interaction | [Tab でフォーカス、Enter/Space で作動、Escape で解除] |
| Label / aria-label | [可視ラベル、aria-label、または aria-labelledby の方針] |
| Contrast ratio | WCAG AA（テキスト 4.5:1、UI コンポーネント 3:1） |
| Screen reader | [何が、いつ読み上げられるか] |
| Focus management | [開く/閉じる/作動時にフォーカスがどこへ移るか] |

### Usage Example

```
<ComponentName
  prop="value"
  onAction={handler}
/>
```

---
