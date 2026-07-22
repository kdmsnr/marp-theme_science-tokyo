# Marp Theme for Science Tokyo

Science Tokyoの16:9 PowerPointテンプレートを参照して作成した、Marp用のテーマとスターターデッキです。公式テンプレートの濃紺・サブカラー、游ゴシック、斜めのグラフィック、ロゴ配置をMarp向けに整理しています。

## 使い方

### 推奨：リポジトリ一式を使う

このテーマはCSSのほかにロゴと背景画像を使用するため、`themes/science-tokyo.css`だけではなく`assets/`も必要です。最も簡単なのは、このリポジトリ一式を複製して使う方法です。

Node.js 20以降を用意し、依存パッケージをインストールします。

```sh
npm install
```

ブラウザでプレビューするには次を実行します。

```sh
npm run dev
```

`sample.md`には、用意しているすべてのレイアウトとMarp記法を収録しています。新しい資料を作る場合は`sample.md`を複製し、不要なスライドを削除してください。このリポジトリにはMarp CLI用の`.marprc.yml`とVS Code用の`.vscode/settings.json`が含まれているため、追加のテーマ登録は不要です。

複製した資料を`slides.md`とした場合は、次のように書き出せます。

```sh
npx marp slides.md --pdf --output slides.pdf
npx marp slides.md --pptx --output slides.pptx
```

### 既存のプロジェクトで使う

既存のプロジェクトには、次の構成を保ってファイルをコピーします。

```text
project/
├── assets/
├── themes/
│   └── science-tokyo.css
├── .marprc.yml
└── slides.md
```

`.marprc.yml`は次の内容です。ロゴと背景画像を読み込むため、信頼できるMarkdownに対してのみ`allowLocalFiles`を有効にしてください。

```yaml
allowLocalFiles: true
html: true
themeSet: ./themes
options:
  looseYAML: false
  markdown:
    breaks: false
```

VS CodeのMarp拡張機能でプレビューする場合は、ワークスペースの`.vscode/settings.json`へ次を設定します。

```json
{
  "markdown.marp.themes": [
    "./themes/science-tokyo.css"
  ],
  "markdown.marp.enableHtml": true
}
```

[Marp Community Themesの導入説明](https://rnd195.github.io/marp-community-themes/installation.html)ではCSS単体の登録方法が紹介されていますが、このテーマでは`assets/`も一緒に配置してください。

## サンプルの書き出し

次のnpm scriptsは`sample.md`を`dist/`へ書き出します。

```sh
npm run build        # HTML
npm run build:pdf    # PDF
npm run build:pptx   # PowerPoint
npm run build:images # スライドごとのPNG
```

HTMLの背景画像は外部ファイルとして参照されます。`npm run build`は必要な画像を`dist/assets/`へコピーするため、配布するときは`dist/sample.html`と`dist/assets/`を一緒に置いてください。

自分で作成したMarkdownは、前節の`npx marp slides.md ...`のようにファイル名と出力先を指定してください。

## Markdownの設定

先頭のfront matterでテーマを指定します。

```yaml
---
marp: true
theme: science-tokyo
size: 16:9
paginate: true
---
```

`theme: science-tokyo`は、`.marprc.yml`の`themeSet`またはVS Codeの`markdown.marp.themes`によって登録されたテーマ名を指定しています。

## 用意しているレイアウト

- コンテンツA（横ロゴ＋右ライン）：指定なし、または`<!-- _class: content-a -->`
- コンテンツB（縦ロゴ＋右ライン）：`<!-- _class: content-b -->`
- コンテンツC（横ロゴ＋上ライン）：`<!-- _class: content-c -->`
- コンテンツD（縦ロゴ＋上ライン）：`<!-- _class: content-d -->`
- 表紙A：`<!-- _class: title-a -->`（従来の`title`もAとして使用可能）
- 表紙B：`<!-- _class: title-b -->`
- 表紙C：`<!-- _class: title-c -->`
- 表紙D：`<!-- _class: title-d -->`
- 中表紙A1：`<!-- _class: section-a1 -->`
- 中表紙A2：`<!-- _class: section-a2 -->`
- 中表紙B1：`<!-- _class: section-b1 -->`
- 中表紙B2：`<!-- _class: section-b2 -->`
- 中表紙C1：`<!-- _class: section-c1 -->`
- 中表紙C2：`<!-- _class: section-c2 -->`
- 中表紙D1：`<!-- _class: section-d1 -->`
- 中表紙D2：`<!-- _class: section-d2 -->`
- 目次（全パターン共通）：`<!-- _class: agenda -->`

表紙は、タイトル・氏名・役職／所属・イベント名／日付を独立した要素として記述します。サブタイトル要素は設けていません。

```html
# 発表タイトル

<p class="name">氏名</p>

<p class="affiliation">役職・所属</p>

<p class="event">イベント名・日付</p>
```

2カラムはHTMLを有効にしたうえで、次の構造を使います。

```html
<div class="two-columns">
  <div>左側の内容</div>
  <div>右側の内容</div>
</div>
```

小さな補足には`<p class="small muted">...</p>`を使えます。

表紙・中表紙・目次・通常コンテンツのいずれでも、`#`（h1）と`##`（h2）は同じタイトルスタイルになります。通常コンテンツの`###`（h3）は24pt・Boldのサブタイトル、本文は18pt・Mediumです。

表紙4パターン、中表紙8パターン、共通の目次、コンテンツ4パターンを`sample.md`へ集約しています。PNGへ書き出す場合は`npm run build:images`を実行してください。互換用の`section`、`section-a`〜`section-d`は、それぞれA1〜D1として使用できます。

元PowerPointのコンテンツページは8枚ありますが、構造は「横ロゴ／縦ロゴ」と「右ライン／上ライン」を組み合わせた4種類です。各種類に見出し用と本文用の作例が1枚ずつあるため8枚に見えますが、Marpでは見出しと本文を同じクラス内で扱います。

## デザイン上の前提

- フォントは、OS・言語による名称の違いを吸収するため、游ゴシックの複数のファミリー名を指定しています。本文は`"游ゴシック Medium"`・`"Yu Gothic Medium"`を優先したMedium、ページ番号はRegular、見出し類はBoldとして、それぞれ指定を分けています。游ゴシック以外の書体へはフォールバックしません。
- ブランドカラーは`#1c3077`、サブカラーは`#7f96c2`です。
- 拡張色は、比較や状態の区別など必要な場面に限定して使います。
- ロゴと背景画像は、同梱のPowerPointテンプレートから抽出した資産です。公開・配布時はScience Tokyoの最新デザインガイドラインも確認してください。

## 利用条件

ロゴやデザイン資産の利用については、Science Tokyo Design Systemの[利用規約](https://design-system.isct.ac.jp/ja/terms-of-use)と、このリポジトリの[LICENSE](./LICENSE)を確認してください。本リポジトリは、それらの利用許諾を追加で与えるものではありません。

カスタムテーマはMarp CLIの`themeSet`で登録しています。設定方法は[Marp CLI公式README](https://github.com/marp-team/marp-cli/blob/main/README.md#theme)に準拠しています。
