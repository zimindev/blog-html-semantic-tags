# Semantic HTML: section, article or div? 🏛️

![Semantic HTML: section, article or div?](cover.png)

> When to use article, section, aside, nav, header and footer, how screen readers use landmarks, and a simple choice rule.

📖 Read on the blog: [blog.zimin.dev/html-semantic-tags-section-article-div-difference](https://blog.zimin.dev/html-semantic-tags-section-article-div-difference/)

▶️ Live demo: [zimindev.github.io/blog-html-semantic-tags](https://zimindev.github.io/blog-html-semantic-tags/)

Hi, friends! You can build a whole site from `<div>` tags, and it will look the same. But for a search robot and a screen reader it will be a grey wall. Semantic tags explain what is what.

## Before and after

```html
<div class="header">...</div>
<div class="menu">...</div>
<div class="content">
  <div class="post">...</div>
</div>
<div class="footer">...</div>
```

```html
<header>header
  <nav aria-label="Main">nav</nav>
</header>

<main>main
  <article>article
    <section aria-label="First part">section</section>
    <section aria-label="Second part">section</section>
  </article>
  <aside>aside</aside>
</main>

<footer>footer</footer>
```

```css
header, nav, main, article, section, aside, footer {
  margin: 8px;
  padding: 12px 16px;
  border: 2px solid;
  border-radius: 12px;
}

header, footer { color: #79c0ff; }
nav            { color: #ffcf5c; }
main           { color: #7ee787; }
article        { color: #d2a8ff; }
section        { color: #ff9bce; }
aside          { color: #ffa657; }
```

## How to choose

- Would it make sense on its own, for example in an RSS feed or on another site? `<article>`: a post, a news item, a comment, a product card.
- Is it a part of something bigger with its own heading? `<section>`.
- Is it the main navigation? `<nav>`. Three links in the footer do not have to be a nav.
- Is it related but could be removed? `<aside>`.
- Is it needed only for styling? `<div>`, and that is fine!

## article inside section and vice versa

```html
<section>
  <h2>Latest articles</h2>
  <article><h3>About coffee</h3></article>
  <article><h3>About tea</h3></article>
</section>

<article>
  <h2>About coffee</h2>
  <section><h3>Beans</h3></section>
  <section><h3>Water</h3></section>
</article>
```

Both versions are correct. It all depends on the meaning.

## figure

```html
<figure>
  <img src="chart.webp" width="800" height="400" alt="Sales grew from 12 to 19 thousand">
  <figcaption>Picture 1. Sales in 2026</figcaption>
</figure>
```

The caption does not replace `alt`: the first explains the picture to everyone, and the second replaces it for those who do not see it.

## What it gives in practice

- A person with a screen reader jumps between the parts of a page with one key.
- Reader mode in the browser finds the article more accurately.
- Search engines understand the structure better. It is not a magic button for the top positions, but a good base.
- The code is easier to read: `</article>` tells more than the tenth `</div>`.

## Common mistakes

- `<section>` instead of every div.
- Several visible `<main>` tags on a page.
- Choosing a heading level by its size.
- `<nav role="navigation">`: the role is already there, the attribute is unnecessary.

A complete example is in [the article about a blog page](https://blog.zimin.dev/html-practice-semantic-blog-article-page/).

## Code examples

The demo is in `index.html` and `style.css`. All snippets from the article as separate files:

- [01-before-and-after.html](examples/01-before-and-after.html)
- [02-before-and-after.html](examples/02-before-and-after.html)
- [03-before-and-after.css](examples/03-before-and-after.css)
- [04-article-inside-section-and-vice-versa.html](examples/04-article-inside-section-and-vice-versa.html)
- [05-figure.html](examples/05-figure.html)

---

Author: [Sasha Zimin](https://zimin.dev) · Blog: [blog.zimin.dev](https://blog.zimin.dev)
