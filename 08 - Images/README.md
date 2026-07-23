# HTML Images

## What are HTML Images?

HTML images are used to display pictures, logos, icons, illustrations, and other visual content on a webpage.

Images make webpages more attractive, informative, and engaging.

HTML uses the `<img>` tag to display images.

---

# Syntax

```html
<img src="image.jpg" alt="Description of the image">
```

---

# Purpose

The `<img>` tag is used to:

- Display images on a webpage.
- Improve the visual appearance of a website.
- Explain or support content using pictures.
- Display logos, banners, and icons.

---

# When to Use Images

Use images when you want to:

- Show products.
- Display a company logo.
- Add illustrations.
- Make your webpage more attractive.
- Explain information visually.

---

# Attributes of the `<img>` Tag

## 1. `src` Attribute

The `src` (source) attribute specifies the location (path) of the image.

### Example

```html
<img src="Images/nature.jpg" alt="Nature Image">
```

---

## 2. `alt` Attribute

The `alt` (alternative text) attribute provides a description of the image.

If the image cannot be loaded, the text inside the `alt` attribute is displayed.

It also helps screen readers describe images to visually impaired users.

### Example

```html
<img src="Images/flower.jpg" alt="Beautiful Red Flower">
```

---

## 3. `width` Attribute

The `width` attribute specifies the width of the image.

### Example

```html
<img src="Images/logo.png" alt="Logo" width="200">
```

---

## 4. `height` Attribute

The `height` attribute specifies the height of the image.

### Example

```html
<img src="Images/logo.png" alt="Logo" height="200">
```

---

# Local Image

A local image is stored inside your project folder.

### Example

```html
<img src="Images/nature.jpg" alt="Nature">
```

---

# Online Image

An online image is loaded from another website using its URL.

### Example

```html
<img src="https://example.com/image.jpg" alt="Online Image">
```

---

# Common Image Formats

| Format | Description | Best Use |
|---------|-------------|----------|
| JPG / JPEG | Small file size with good quality | Photographs |
| PNG | Supports transparent backgrounds | Logos and icons |
| GIF | Supports animation | Simple animations |
| SVG | Vector image that stays sharp at any size | Icons and illustrations |
| WebP | Modern format with high quality and small file size | Websites and web applications |

---

# Best Practices

- ✅ Always use the `alt` attribute.
- ✅ Store project images inside an `Images` folder.
- ✅ Use meaningful file names.
- ✅ Optimize images to reduce file size.
- ✅ Use the correct image format for your needs.

---

# Common Mistakes

### ❌ Incorrect

```html
<img src="logo.png">
```

### ✅ Correct

```html
<img src="Images/logo.png" alt="Company Logo">
```

---

# Practice

Open the `index.html` file in this folder to see practical examples of local images, online images, and image attributes.