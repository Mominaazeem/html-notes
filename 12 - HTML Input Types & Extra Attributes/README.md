# HTML Input Types & Extra Attributes

## Introduction

HTML provides many additional input types and attributes that make forms more interactive, user-friendly, and easier to validate.

These features improve the user experience by allowing users to enter data in the correct format.

---

# Additional Input Types

## 1. Color Input

### Purpose

Allows users to choose a color.

### Example

```html
<input type="color">
```

---

## 2. Range Input

### Purpose

Creates a slider for selecting a value within a specific range.

### Example

```html
<input type="range">
```

---

## 3. Search Input

### Purpose

Creates a search field.

### Example

```html
<input type="search">
```

---

## 4. URL Input

### Purpose

Allows users to enter a website address.

### Example

```html
<input type="url">
```

---

## 5. Time Input

### Purpose

Allows users to select a time.

### Example

```html
<input type="time">
```

---

## 6. Month Input

### Purpose

Allows users to select a month and year.

### Example

```html
<input type="month">
```

---

## 7. Week Input

### Purpose

Allows users to select a specific week of a year.

### Example

```html
<input type="week">
```

---

## 8. Date and Time Input

### Purpose

Allows users to select both a date and a time.

### Example

```html
<input type="datetime-local">
```

---

## 9. Hidden Input

### Purpose

Stores information that is not visible to users.

### Example

```html
<input type="hidden" value="12345">
```

---

## 10. Image Input

### Purpose

Uses an image as a submit button.

### Example

```html
<input type="image" src="Images/button.png" alt="Submit">
```

---

# Useful Input Attributes

## 1. autocomplete

### Purpose

Allows the browser to automatically fill previously entered information.

### Example

```html
<input type="text" autocomplete="on">
```

---

## 2. autofocus

### Purpose

Automatically places the cursor inside an input field when the page loads.

### Example

```html
<input type="text" autofocus>
```

---

## 3. multiple

### Purpose

Allows users to select multiple files or enter multiple email addresses (depending on the input type).

### Example

```html
<input type="file" multiple>
```

---

## 4. accept

### Purpose

Limits the types of files that can be uploaded.

### Example

```html
<input type="file" accept=".pdf,.jpg,.png">
```

---

## 5. pattern

### Purpose

Specifies a pattern that the entered data must follow.

### Example

```html
<input type="text" pattern="[A-Za-z]{3,}">
```

---

## 6. min

### Purpose

Sets the minimum allowed value.

### Example

```html
<input type="number" min="1">
```

---

## 7. max

### Purpose

Sets the maximum allowed value.

### Example

```html
<input type="number" max="100">
```

---

## 8. step

### Purpose

Specifies the allowed interval between values.

### Example

```html
<input type="number" step="5">
```

---

# Best Practices

- ✅ Choose the correct input type for the data.
- ✅ Use `autocomplete` to improve user experience.
- ✅ Use `accept` to limit uploaded file types.
- ✅ Use `min`, `max`, and `step` where appropriate.
- ✅ Use `pattern` to validate user input.

---

# Common Mistakes

### ❌ Incorrect

```html
<input type="number">
```

(No limits are applied.)

### ✅ Correct

```html
<input type="number" min="1" max="100">
```

---

### ❌ Incorrect

```html
<input type="file">
```

(All file types can be selected.)

### ✅ Correct

```html
<input type="file" accept=".pdf,.jpg,.png">
```

---

# Practice

Open the `index.html` file in this folder to explore different HTML input types and attributes with practical examples.