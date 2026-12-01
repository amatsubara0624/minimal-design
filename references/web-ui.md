# DADS風Web UI

Webサイト、Webアプリ、HTML、操作可能なモックアップを作成・編集するときに読む。DADS-inspiredの簡潔な実装指針であり、これだけでDADS準拠やWCAG準拠を保証しない。

## 実装方針

1. 既存の技術構成とデザイン規約を確認し、必要な箇所だけ変更する。
2. 見出し、ランドマーク、リスト、表、フォームなどを意味に合うHTMLで組み立てる。
3. ブラウザ標準の操作を維持し、キーボード、拡大、文字変更、狭い画面へ対応する。
4. 視覚トークンを適用し、通常、hover、active、focus、error、visitedなど実在する状態を確認する。
5. 最終画面を複数幅でレンダリングし、見た目と操作の両方を検証する。

DADS-conformantが求められる場合は、対象コンポーネントごとに現行の公式ドキュメントを読み、次の公式実装からユーザーの技術構成に合うものを選ぶ。

- HTML: https://github.com/digital-go-jp/design-system-example-components-html
- React / Tailwind CSS: https://github.com/digital-go-jp/design-system-example-components-react

公式実装を参考にしても、既存のフレームワークを勝手に置き換えたり、関連しないコンポーネントまで導入したりしない。

## CSSの開始点

既存トークンがない小規模な成果物では、次を初期値として必要なものだけ使う。ユーザーのブランドがある場合は、値ではなく意味役割を維持して差し替える。

```css
:root {
  --surface: #fff;
  --surface-subtle: #f2f2f2;
  --surface-key: #e8f1fe;
  --text: #1a1a1a;
  --text-muted: #4d4d4d;
  --key: #0017c1;
  --key-strong: #00118f;
  --link: #00118f;
  --visited: #8b008b;
  --active: #c74700;
  --border: #949494;
  --divider: #cccccc;
  --focus: #ffd43d;
  --error: #ec0000;
  --success: #197a4b;

  --font-sans: "Noto Sans JP", -apple-system, BlinkMacSystemFont, sans-serif;
  --font-mono: "Noto Sans Mono", monospace;
  --space-1: 0.5rem;
  --space-2: 1rem;
  --space-3: 1.5rem;
  --space-4: 2.5rem;
  --space-5: 4rem;
}

html {
  font-family: var(--font-sans);
}

body {
  margin: 0;
  color: var(--text);
  background: var(--surface);
  font-size: 1rem;
  line-height: 1.7;
  letter-spacing: 0.02em;
}

a:any-link {
  color: var(--link);
  text-decoration: underline;
  text-underline-offset: 0.18em;
}

a:visited { color: var(--visited); }
a:active { color: var(--active); }

:focus-visible {
  outline: 4px solid #000;
  outline-offset: 2px;
  box-shadow: 0 0 0 2px var(--focus);
}
```

外部Webフォントが読み込めない場合でもレイアウトが破綻しないフォールバックを持たせる。フォントを固定するために文字画像を使わない。

## コンポーネントの最小ルール

### ナビゲーションとリンク

- リンク先が推測できる文言を使い、「こちら」「詳しく」だけをリンクにしない。
- 下線を基本とし、色だけでリンクを示さない。visited状態も残す。
- 現在位置、外部リンク、新しいタブ、ダウンロードなど、判断に必要な状態をテキストまたはアクセシブルなラベルで示す。

### ボタン

- ボタンには動詞を含む短いラベルを持たせ、主ボタンは1領域に原則1つにする。
- クリック・タップ領域は44×44 CSS px以上を基準にする。
- 重要度を塗り、アウトライン、テキストの構造でも表し、色だけに依存しない。
- 操作できない理由がある場合は、安易にdisabledへせず、利用者が理由と解決方法を理解できる設計を検討する。

### フォーム

- 入力欄ごとに常時見えるラベルを置く。placeholderをラベルや入力条件の代わりにしない。
- 入力例、条件、単位はサポートテキストとして入力前から表示する。
- 必須・任意の表記をフォーム全体で統一する。
- エラーは対象の近くで、何が問題でどう直すかを具体的に説明する。赤だけで示さない。
- コピー＆ペーストやパスワードマネージャーなど、標準的な入力支援を妨げない。

### 開閉・移動するUI

- 重要情報は初期状態で見えるようにする。カルーセルは他の表現が適さない場合だけ使う。
- アコーディオンに重要な警告、主行動、手続きに不可欠な条件を隠さない。
- 動きは意味がある場合に限り、`prefers-reduced-motion`を尊重する。自動再生や不要な視差効果を既定にしない。
- モーダルやメニューを開いた後のフォーカス移動、閉じ方、元の位置への復帰を設計する。

### レスポンシブ

- 画面幅ではなく内容が崩れる位置で切り替える。初期確認の目安として375px、768px、1440pxを使える。
- 横スクロールが必要な表は、項目名や現在位置を失わないようにする。
- 200%拡大でもテキスト、操作、エラー、ナビゲーションを欠落させない。

## 実画面QA

- キーボードだけで、DOM順と意味の通る順序で操作できる。
- すべてのフォーカス対象が黒と黄など高視認のインジケーターを持つ。
- テキストは背景に対して4.5:1以上、重要なUI境界は3:1以上を確保する。
- ボタン、リンク、入力、選択、エラー、完了が色なしでも区別できる。
- 長い日本語本文は全角40文字程度を目安に折り返し、本文行高は1.5以上を保つ。
- 画像を非表示にしても情報と操作が失われない。意味のある画像には目的に合う代替テキストがある。
- 主要なタスクを最初から最後まで実行し、見た目だけでなく動作を確認する。

## 出典

このリファレンスは、2026-08-22時点のデジタル庁デザインシステムβ版 v2.17.1および公式HTMLコードスニペットをもとに編集・要約したもの。

- https://design.digital.go.jp/dads/foundations/color/accessibility/
- https://design.digital.go.jp/dads/foundations/typography/accessibility/
- https://design.digital.go.jp/dads/foundations/link-text/accessibility/
- https://design.digital.go.jp/dads/components/button/accessibility/
- https://design.digital.go.jp/dads/components/input-text/accessibility/
- https://github.com/digital-go-jp/design-system-example-components-html

出典：デジタル庁デザインシステムウェブサイト https://design.digital.go.jp/dads/ をもとに作成。
