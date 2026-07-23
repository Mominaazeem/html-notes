# HTML Links

## What are HTML Links?

HTML links are used to connect one webpage to another, another file, an email address, a phone number, or any other resource.

Links are created using the **anchor (`<a>`) tag**.

---

# Syntax

```html
<a href="URL">Link Text</a>
```

- `<a>` → Anchor tag used to create a link.
- `href` → Specifies the destination of the link.
- `Link Text` → The clickable text displayed on the webpage.

---

# Purpose

HTML links are used to:

- Connect webpages.
- Navigate between different pages of a website.
- Open external websites.
- Send emails.
- Make phone calls (on supported devices).
- Download files.

---

# When to Use HTML Links

Use links when you want users to:

- Visit another webpage.
- Open another HTML file.
- Visit an external website.
- Contact you through email.
- Call a phone number.
- Download a file.

---

# Types of HTML Links

## 1. External Link

An external link opens another website.

### Example

```html
<a href="https://www.google.com">Visit Google</a>
```

---

## 2. Internal Link

An internal link connects one page of your website to another.

### Example

```html
<a href="about.html">About Us</a>
```

---

## 3. Open Link in a New Tab

Use the `target="_blank"` attribute to open a link in a new browser tab.

### Example

```html
<a href="https://www.github.com" target="_blank">
    Visit GitHub
</a>
```

---

## 4. Email Link

Use `mailto:` to open the user's default email application.

### Example

```html
<a href="mailto:example@email.com">
    Send Email
</a>
```

---

## 5. Phone Link

Use `tel:` to call a phone number on supported devices.

### Example

```html
<a href="tel:+1234567890">
    Call Us
</a>
```

---

## 6. Image as a Link

You can also make an image clickable by placing it inside an anchor tag.

### Example

```html
<a href="https://www.google.com">
    <img src="logo.png" alt="Google Logo">
</a>
```

---

# Absolute URL vs Relative URL

## Absolute URL

An absolute URL contains the complete web address.

### Example

```html
<a href="https://www.wikipedia.org">
    Wikipedia
</a>
```

---

## Relative URL

A relative URL links to files within the same project.

### Example

```html
<a href="contact.html">
    Contact
</a>
```

---

# Best Practices

- ✅ Always provide meaningful link text.
- ✅ Use `target="_blank"` only when opening external websites.
- ✅ Add `https://` when linking to external websites.
- ✅ Check that every link works correctly.
- ✅ Use relative links for pages within the same project.

---

# Common Mistakes

### ❌ Incorrect

```html
<a>Google</a>
```

The `href` attribute is missing.

### ✅ Correct

```html
<a href="https://www.google.com">
    Google
</a>
```

---

# Practice

Open the `index.html` file in this folder to see practical examples of all types of HTML links.