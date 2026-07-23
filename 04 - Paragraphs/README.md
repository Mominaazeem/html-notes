# HTML Paragraphs

## What is a Paragraph?

A paragraph in HTML is used to display a block of text. It is created using the `<p>` tag.

When a browser sees a `<p>` tag, it automatically starts the text on a new line and adds some space before and after the paragraph.

---

# Syntax

```html
<p>Your text goes here.</p>
```

---

# Purpose of the `<p>` Tag

The `<p>` tag is used to:

- Display paragraphs of text.
- Separate different ideas or pieces of information.
- Make webpages easier to read.
- Improve the structure and readability of content.

---

# When to Use the `<p>` Tag

Use the `<p>` tag whenever you want to write:

- A paragraph in an article or blog.
- A description of a product.
- Information about a topic.
- Any normal block of text.

---

# Example

```html
<p>HTML stands for HyperText Markup Language.</p>

<p>It is used to create the structure of webpages.</p>

<p>Learning HTML is the first step toward becoming a web developer.</p>
```

---

# Output

HTML stands for HyperText Markup Language.

It is used to create the structure of webpages.

Learning HTML is the first step toward becoming a web developer.

*(Each paragraph appears on a new line with space between them.)*

---

# Best Practices

- ✅ Use one `<p>` tag for each paragraph.
- ✅ Keep each paragraph focused on one idea.
- ✅ Use paragraphs to make content easier to read.
- ✅ Close every `<p>` tag properly.

---

# Common Mistakes

### ❌ Forgetting the closing tag

```html
<p>This is a paragraph.
```

### ✔ Correct

```html
<p>This is a paragraph.</p>
```

---

### ❌ Using multiple line breaks instead of paragraphs

```html
This is text.

This is another text.
```

### ✔ Correct

```html
<p>This is text.</p>

<p>This is another text.</p>
```

---

# Note

Extra spaces and line breaks that you write inside a paragraph are ignored by the browser.

Example:

```html
<p>
This      is

an HTML

paragraph.
</p>
```

Output:

```
This is an HTML paragraph.
```

---

# Practice

Open the `index.html` file in this folder and see how different paragraphs are displayed in the browser.