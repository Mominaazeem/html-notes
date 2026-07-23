# HTML Lists

## What are HTML Lists?

HTML lists are used to display a group of related items in an organized way. They make information easier to read and understand.

HTML provides **three types of lists**:

- Unordered List (`<ul>`)
- Ordered List (`<ol>`)
- Description List (`<dl>`)

---

# 1. Unordered List (`<ul>`)

## What is an Unordered List?

An unordered list displays items using **bullet points**.

## Purpose

It is used when the order of the items is **not important**.

## When to Use

Use an unordered list for:

- Shopping lists
- Hobbies
- Skills
- Features
- Menu items

## Syntax

```html
<ul>
    <li>Apple</li>
    <li>Banana</li>
    <li>Mango</li>
</ul>
```

## Output

- Apple
- Banana
- Mango

---

# 2. Ordered List (`<ol>`)

## What is an Ordered List?

An ordered list displays items in a specific order using numbers or letters.

## Purpose

It is used when the order of the items **is important**.

## When to Use

Use an ordered list for:

- Step-by-step instructions
- Recipes
- Rankings
- Procedures

## Syntax

```html
<ol>
    <li>Turn on your computer.</li>
    <li>Open Visual Studio Code.</li>
    <li>Create an HTML file.</li>
</ol>
```

## Output

1. Turn on your computer.
2. Open Visual Studio Code.
3. Create an HTML file.

---

# 3. Description List (`<dl>`)

## What is a Description List?

A description list is used to display a **term** along with its **description**.

It uses three tags:

- `<dl>` → Description List
- `<dt>` → Description Term
- `<dd>` → Description Details

## Purpose

It is used to define or explain terms.

## When to Use

Use a description list for:

- Glossaries
- Dictionaries
- Definitions
- FAQs

## Syntax

```html
<dl>
    <dt>HTML</dt>
    <dd>HyperText Markup Language</dd>

    <dt>CSS</dt>
    <dd>Cascading Style Sheets</dd>
</dl>
```

## Output

**HTML**

HyperText Markup Language

**CSS**

Cascading Style Sheets

---

# Difference Between HTML Lists

| List Type | Tag | Purpose |
|-----------|-----|---------|
| Unordered List | `<ul>` | Displays items with bullet points. |
| Ordered List | `<ol>` | Displays items in a specific order using numbers or letters. |
| Description List | `<dl>` | Displays terms along with their descriptions. |

---

# Best Practices

- ✅ Use `<ul>` when the order of items does not matter.
- ✅ Use `<ol>` when the order of items is important.
- ✅ Use `<dl>` to define terms and their descriptions.
- ✅ Place every list item inside an `<li>` tag when using `<ul>` or `<ol>`.
- ✅ Keep list items short and related to the same topic.

---

# Common Mistake

### ❌ Incorrect

```html
<ul>
    Apple
    Banana
</ul>
```

### ✅ Correct

```html
<ul>
    <li>Apple</li>
    <li>Banana</li>
</ul>
```

---

# Practice

Open the `index.html` file in this folder to see practical examples of all three types of HTML lists.