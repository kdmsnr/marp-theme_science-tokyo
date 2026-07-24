---
marp: true
theme: science-tokyo
size: 16:9
paginate: true
title: "Science Tokyo Marp theme sample"
description: "All layouts included in the Science Tokyo Marp theme"
---

<!-- _class: title-a -->
<!-- _paginate: false -->
<!-- _footer: "" -->

# Science Tokyo<br>Marp Theme A

<p class="name">山田 花子</p>

<p class="affiliation">教授・○○学院 ○○系</p>

<p class="event">Science Tokyo Seminar · 2026.07.22</p>

---

<!-- _class: title-b -->
<!-- _paginate: false -->
<!-- _footer: "" -->

## Science Tokyo<br>Marp Theme B

<p class="name">山田 花子</p>

<p class="affiliation">教授・○○学院 ○○系</p>

<p class="event">Science Tokyo Seminar · 2026.07.22</p>

---

<!-- _class: title-c -->
<!-- _paginate: false -->
<!-- _footer: "" -->

# Science Tokyo<br>Marp Theme C

<p class="name">山田 花子</p>

<p class="affiliation">教授・○○学院 ○○系</p>

<p class="event">Science Tokyo Seminar<br>2026.07.22</p>

---

<!-- _class: title-d -->
<!-- _paginate: false -->
<!-- _footer: "" -->

# Science Tokyo<br>Marp Theme D

<p class="name">山田 花子</p>

<p class="affiliation">教授・○○学院 ○○系</p>

<p class="event">Science Tokyo Seminar · 2026.07.22</p>

---

<!-- _class: agenda -->

## 目次

1. 表紙（A〜D）
2. 中表紙（A1〜D2）
3. コンテンツ（A〜D）

---

<!-- _class: section-a1 -->

# 中表紙 A1

---

<!-- _class: section-a2 -->

## 中表紙 A2

---

<!-- _class: section-b1 -->

# 中表紙 B1

---

<!-- _class: section-b2 -->

# 中表紙 B2

---

<!-- _class: section-c1 -->

# 中表紙 C1

---

<!-- _class: section-c2 -->

# 中表紙 C2

---

<!-- _class: section-d1 -->

# 中表紙 D1

---

<!-- _class: section-d2 -->

# 中表紙 D2

---

<!-- _class: content-a -->

## コンテンツ A：基本のMarkdown

### 見出しと本文

本文では **太字**、*斜体*、`インラインコード`、[リンク](https://marp.app/) が使えます。

- 箇条書き
  - 入れ子の項目
- 項目を追加

1. 番号付きリスト
2. 順序を示す

---

<!-- _class: content-b -->

# コンテンツ B：引用と2カラム

<div class="two-columns">
  <div>
    <h3>引用</h3>
    <blockquote>重要なメッセージは引用として強調できます。</blockquote>
  </div>
  <div>
    <h3>HTML補助</h3>
    <p>2カラムは<code>two-columns</code>を使います。</p>
    <p>左右に内容を配置できます。</p>
  </div>
</div>

---

<!-- _class: content-c -->

# コンテンツ C：表とコード

| 記法       | Markdown           | 用途             |
|------------|--------------------|------------------|
| 太字       | `**重要**`         | キーワードの強調 |
| コード     | `` `const x = 1` `` | 識別子や短い式   |
| リンク     | `[Marp](https://marp.app/)` | 参照先の提示 |

```js
const message = "Hello, Marp";
console.log(message);
```

---

<!-- _class: content-d -->

# コンテンツ D：Marpディレクティブ

```markdown
---
marp: true
theme: science-tokyo
paginate: true
---

<!-- _class: content-d -->
<!-- _paginate: false -->
```

画像は幅と配置を指定できます。

- 中央：`![center w:240](./assets/science-tokyo-logo.png)`
- 右寄せ：`![right w:240](./assets/science-tokyo-logo.png)`
