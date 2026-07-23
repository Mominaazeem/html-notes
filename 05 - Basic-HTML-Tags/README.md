# Basic HTML Tags

In this lesson, you will learn some of the most commonly used HTML tags that help you write, format, and organize content on a webpage.

This lesson covers:

- HTML Comments
- Text Formatting Tags
- Horizontal Rule (`<hr>`)
- Line Break (`<br>`)

---

# HTML Comments

## What are HTML Comments?

HTML comments are notes added to your code that are **not displayed** in the browser. They are only visible in the source code and help developers understand or organize their code.

---

## Syntax

```html
<!-- This is a comment -->
```

---

## Purpose

HTML comments are used to:

- Explain the code.
- Leave notes for yourself or other developers.
- Temporarily disable code without deleting it.

---

## When to Use Comments

Use comments when you want to:

- Explain what a section of code does.
- Mark different sections of your webpage.
- Hide code temporarily for testing.

---

## Example

```html
<!-- Main Heading -->
<h1>Welcome to My Website</h1>
```

---

## Best Practices

- ✅ Write clear and meaningful comments.
- ✅ Use comments to explain complex code.
- ❌ Don't overuse comments for obvious code.

---

# Text Formatting Tags

HTML provides several tags to format text.

| Tag | Purpose | When to Use |
|------|---------|-------------|
| `<b>` | Makes text bold | When you only want bold text without adding importance. |
| `<strong>` | Makes text bold and indicates importance | Use for important text. |
| `<i>` | Makes text italic | For alternate voice or style. |
| `<em>` | Makes text italic and adds emphasis | Use to stress a word or sentence. |
| `<mark>` | Highlights text | To highlight important information. |
| `<small>` | Displays smaller text | For notes, copyright text, or side information. |
| `<del>` | Shows deleted text | When content has been removed. |
| `<ins>` | Shows inserted text | When new content has been added. |
| `<sub>` | Displays subscript text | Chemical formulas like H₂O. |
| `<sup>` | Displays superscript text | Mathematical powers like x². |

---

## Example

```html
<b>Bold Text</b><br>

<strong>Important Text</strong><br>

<i>Italic Text</i><br>

<em>Emphasized Text</em><br>

<mark>Highlighted Text</mark><br>

<small>Small Text</small><br>

<del>Deleted Text</del><br>

<ins>Inserted Text</ins><br>

H<sub>2</sub>O<br>

x<sup>2</sup>
```

---

## Best Practices

- ✅ Use `<strong>` instead of `<b>` when the text is important.
- ✅ Use `<em>` instead of `<i>` when you want to emphasize text.
- ✅ Choose formatting tags based on their meaning, not just their appearance.

---

# Horizontal Rule (`<hr>`)

## What is `<hr>`?

The `<hr>` tag creates a horizontal line across the webpage.

---

## Purpose

It is used to separate different sections of content.

---

## When to Use

Use `<hr>` when:

- A new section begins.
- You want a visual separation between topics.
- You want to improve the readability of a webpage.

---

## Example

```html
<h1>HTML Tutorial</h1>

<p>This is the introduction.</p>

<hr>

<h2>Next Topic</h2>

<p>This is the next section.</p>
```

---

# Line Break (`<br>`)

## What is `<br>`?

The `<br>` tag inserts a single line break without starting a new paragraph.

Unlike the `<p>` tag, it only moves the following content to the next line.

---

## Purpose

It is used to display text on a new line.

---

## When to Use

Use `<br>` for:

- Poems
- Addresses
- Song lyrics
- Writing text where each line should appear separately

Avoid using `<br>` to create space between paragraphs. Use the `<p>` tag instead.

---

## Example

```html
My Name is Momina.<br>
I am learning HTML.<br>
Welcome to my GitHub.
```

---

# Difference Between `<p>` and `<br>`

| `<p>` | `<br>` |
|--------|---------|
| Creates a new paragraph. | Creates only a new line. |
| Adds space before and after the paragraph. | Does not add extra space. |
| Used for blocks of text. | Used for line breaks within text. |

---

# Practice

Open the `index.html` file in this folder to see practical examples of all the tags covered in this lesson.