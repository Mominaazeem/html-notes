# HTML Headings

## What are HTML Headings?

HTML headings are used to define the titles and subtitles of a webpage. They organize the content into different sections, making it easier for users to read and helping search engines understand the structure of the page.

HTML provides **six heading tags**, from `<h1>` to `<h6>`.

---

# HTML Heading Tags

| Tag | Purpose | When to Use |
|------|---------|-------------|
| `<h1>` | Main heading | Use for the main title of the webpage. Normally, there should be only one `<h1>` on a page. |
| `<h2>` | Main section heading | Use for the major sections of your webpage. |
| `<h3>` | Subsection heading | Use for topics inside an `<h2>` section. |
| `<h4>` | Smaller subsection | Use for dividing an `<h3>` section into smaller parts. |
| `<h5>` | Minor heading | Use when you need another level below `<h4>`. |
| `<h6>` | Smallest heading | Use for the least important heading or deeply nested content. |

---

# Example

```html
<h1>HTML Tutorial</h1>

<h2>Introduction</h2>

<h3>What is HTML?</h3>

<h3>History of HTML</h3>

<h2>HTML Basics</h2>

<h3>Headings</h3>

<h4>Importance of Headings</h4>

<h5>Best Practices</h5>

<h6>Additional Notes</h6>
```

---

# Output Structure

```
HTML Tutorial
│
├── Introduction
│   ├── What is HTML?
│   └── History of HTML
│
└── HTML Basics
    └── Headings
        └── Importance of Headings
            └── Best Practices
                └── Additional Notes
```

This is how headings create a hierarchy on a webpage.

---

# Best Practices

- ✅ Use only one `<h1>` for the main title of the webpage.
- ✅ Follow the correct order (`<h1>` → `<h2>` → `<h3>` → `<h4>` → `<h5>` → `<h6>`).
- ✅ Use headings to organize content, not to make text look bigger.
- ✅ Proper heading structure improves readability and SEO (Search Engine Optimization).

---

# Common Mistakes

❌ Using multiple `<h1>` tags without a valid reason.

❌ Skipping heading levels without proper structure.

```html
<!-- Incorrect -->
<h1>Main Title</h1>
<h4>Topic</h4>
```

✔ Correct

```html
<h1>Main Title</h1>
<h2>Topic</h2>
<h3>Subtopic</h3>
```

---

# Practice

Open the `index.html` file in this folder to see how all six heading tags are displayed in a browser.