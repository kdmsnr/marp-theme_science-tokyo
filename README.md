# 東京科学大学（Science Tokyo）のMarpテーマ

東京科学大学（Science Tokyo）のデザインシステムで公開されている[パワーポイントテンプレート](https://design-system.isct.ac.jp/ja/application/powerpoint-templates)を参照して作成した、非公式のMarp用テーマとスターターデッキです。公式テンプレートの濃紺・サブカラー、游ゴシック、斜めのグラフィック、ロゴ配置をMarp向けに整理しています。

公式テンプレートでは表紙と中表紙にA〜Dの4パターンがあり、異なるパターンを組み合わせないよう案内されています。本テーマでは取り違えを防ぐため、その選択をデッキ全体の`theme`として指定します。通常コンテンツのロゴとラインも選択したテーマに揃え、目次は公式テンプレートと同様に全テーマ共通です。

## 使い方

### 推奨：リポジトリ一式を使う

このテーマはCSSのほかにロゴと背景画像を使用するため、`themes/`と`assets/`をセットで使用します。最も簡単なのは、このリポジトリ一式を複製する方法です。

Node.js 20以降を用意し、依存パッケージをインストールします。

```sh
npm install
```

ブラウザでプレビューするには次を実行します。

```sh
npm run dev
```

`sample.md`はデザインAを使用し、用意しているすべてのスライド種別と主要なMarp記法を収録しています。新しい資料を作る場合は`sample.md`を複製し、不要なスライドを削除してください。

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
│   ├── science-tokyo-base.css
│   ├── science-tokyo-a.css
│   ├── science-tokyo-b.css
│   ├── science-tokyo-c.css
│   ├── science-tokyo-d.css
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

VS CodeのMarp拡張機能でプレビューする場合は、ワークスペースの`.vscode/settings.json`へ次を設定します。HTMLを有効にするため、信頼できるMarkdownだけを開いてください。

```json
{
  "markdown.marp.themes": [
    "./themes/science-tokyo-base.css",
    "./themes/science-tokyo-a.css",
    "./themes/science-tokyo-b.css",
    "./themes/science-tokyo-c.css",
    "./themes/science-tokyo-d.css",
    "./themes/science-tokyo.css"
  ],
  "markdown.marp.html": "all"
}
```

## デザインを選ぶ

先頭のfront matterで、デッキ全体に使用するデザインを指定します。

```yaml
---
marp: true
theme: science-tokyo-a
size: 16:9
paginate: true
---
```

選択できるテーマは次のとおりです。

- `science-tokyo-a`：デザインA（通常コンテンツは横ロゴ＋右ライン）
- `science-tokyo-b`：デザインB（通常コンテンツは縦ロゴ＋右ライン）
- `science-tokyo-c`：デザインC（通常コンテンツは横ロゴ＋上ライン）
- `science-tokyo-d`：デザインD（通常コンテンツは縦ロゴ＋上ライン）
- `science-tokyo`：`science-tokyo-a`のエイリアス（従来のテーマ名）

A〜Dを変更するときは`theme`だけを書き換えます。スライドごとに異なるデザインを指定することは想定していません。

`science-tokyo-base`は各テーマから読み込む内部テーマです。直接指定しないでください。また、`science-tokyo`の互換対象はテーマ名だけです。旧レイアウトclassを使用している資料は、たとえばデザインBなら`theme: science-tokyo-b`を選び、`title-b`を`title`、`content-b`を`content`、`section-b1`と`section-b2`を`section-1`と`section-2`へ変更してください。

## スライド種別を指定する

各スライドでは、A〜Dではなくスライドの役割を`_class`で指定します。

- 表紙：`<!-- _class: title -->`
- 目次：`<!-- _class: agenda -->`
- 中表紙1：`<!-- _class: section-1 -->`
- 中表紙2：`<!-- _class: section-2 -->`
- 通常コンテンツ：`<!-- _class: content -->`

通常コンテンツは`_class`を省略しても同じ表示になりますが、スライドの役割を明確にするため明示を推奨します。`_class`は指定した1枚だけに適用されます。

表紙は、タイトル・氏名・役職／所属・イベント名／日付を独立した要素として記述します。

```html
<!-- _class: title -->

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

## フォントサイズを調整する

既定値は大学配布PowerPointの設定に合わせ、通常タイトル36pt、見出し24pt、本文18ptです。表紙タイトルは40ptです。

会場や投影環境に合わせてサイズを変更する場合は、front matterの`style`で次の設定を上書きします。

| 設定 | 対象 | 既定値 |
|---|---|---:|
| `--st-base-font-size` | 本文・リスト・表・コード | 18pt |
| `--st-title-font-size` | 通常タイトル・中表紙・目次タイトル | 36pt |
| `--st-heading-font-size` | 見出し・目次項目 | 24pt |
| `--st-cover-title-font-size` | 表紙タイトル | 40pt |

本文系の基準を22ptへ変更する例です。

```yaml
style: |
  :root {
    --st-base-font-size: 22pt;
  }
```

`--st-base-font-size`を変更しても、タイトルや見出しのサイズは変わりません。複数のサイズを変更する場合は同じ`:root`へ設定を追加してください。サイズを大きくした場合は、書き出す前に各スライドから内容がはみ出していないことを確認してください。

## サンプルの書き出し

次のnpm scriptsは`sample.md`を`dist/`へ書き出します。

```sh
npm run build        # HTML
npm run build:pdf    # PDF
npm run build:pptx   # PowerPoint
npm run build:images # スライドごとのPNG
```

HTMLの背景画像は外部ファイルとして参照されます。`npm run build`は必要な画像を`dist/assets/`へコピーするため、配布するときは`dist/sample.html`と`dist/assets/`を一緒に置いてください。

## 利用条件

ロゴやデザイン資産の利用については、Science Tokyo Design Systemの[利用規約](https://design-system.isct.ac.jp/ja/terms-of-use)と、このリポジトリの[LICENSE](./LICENSE)を確認してください。本リポジトリは、それらの利用許諾を追加で与えるものではありません。

カスタムテーマはMarp CLIの`themeSet`で登録しています。設定方法は[Marp CLI公式README](https://github.com/marp-team/marp-cli/blob/main/README.md#theme)に準拠しています。
