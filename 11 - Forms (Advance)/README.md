# HTML Forms (Advanced)

## Introduction

In the previous lesson, you learned how to create basic HTML forms using different form elements.

In this lesson, you will learn about form attributes that make forms more useful, user-friendly, and secure.

---

# Form Attributes

Form attributes provide additional information about a form or form element. They control how a form behaves and how user input is handled.

---

# 1. action Attribute

## Purpose

The `action` attribute specifies where the form data should be sent after the user submits the form.

## When to Use

Use the `action` attribute whenever you want the submitted data to be processed by another page or a server.

## Example

```html
<form action="submit.php">
```

---

# 2. method Attribute

## Purpose

The `method` attribute specifies how the form data is sent.

There are two common methods:

- GET
- POST

## GET Method

- Sends data through the URL.
- Suitable for searching or requesting data.
- Not recommended for sensitive information.

Example

```html
<form method="GET">
```

---

## POST Method

- Sends data inside the request body.
- More secure than GET.
- Commonly used for login and registration forms.

Example

```html
<form method="POST">
```

---

# Difference Between GET and POST

| GET | POST |
|------|------|
| Data appears in the URL. | Data does not appear in the URL. |
| Less secure. | More secure. |
| Used for searching. | Used for submitting sensitive data. |

---

# Input Attributes

## 1. id

### Purpose

The `id` attribute gives an element a unique identifier.

It is commonly used with the `<label>` tag.

Example

```html
<input type="text" id="username">
```

---

## 2. name

### Purpose

The `name` attribute gives an input field a name that is sent with the form data.

Example

```html
<input type="text" name="username">
```

---

## 3. placeholder

### Purpose

Displays a short hint inside an input field.

Example

```html
<input
type="text"
placeholder="Enter your full name">
```

---

## 4. value

### Purpose

Sets the default value of an input field.

Example

```html
<input
type="text"
value="Momina">
```

---

## 5. required

### Purpose

Makes an input field mandatory.

The form cannot be submitted until the field is completed.

Example

```html
<input
type="email"
required>
```

---

## 6. readonly

### Purpose

Allows users to see the value but prevents them from changing it.

Example

```html
<input
type="text"
value="Pakistan"
readonly>
```

---

## 7. disabled

### Purpose

Disables an input field.

Users cannot interact with it.

Example

```html
<input
type="text"
disabled>
```

---

## 8. maxlength

### Purpose

Sets the maximum number of characters allowed.

Example

```html
<input
type="text"
maxlength="20">
```

---

## 9. minlength

### Purpose

Sets the minimum number of characters required.

Example

```html
<input
type="password"
minlength="8">
```

---

## 10. checked

### Purpose

Pre-selects a radio button or checkbox.

Example

```html
<input
type="radio"
checked>
```

---

## 11. selected

### Purpose

Pre-selects an option inside a drop-down list.

Example

```html
<select>

<option>Pakistan</option>

<option selected>
Canada
</option>

</select>
```

---

# Best Practices

- ✅ Always use meaningful `name` values.
- ✅ Use `required` for important fields.
- ✅ Use `placeholder` to guide users.
- ✅ Prefer the POST method when submitting sensitive information.
- ✅ Use `maxlength` to limit unnecessary input.
- ✅ Connect every `<label>` with an `id`.

---

# Common Mistakes

### ❌ Missing name attribute

```html
<input type="text">
```

### ✅ Correct

```html
<input
type="text"
name="username">
```

---

### ❌ Forgetting the required attribute

```html
<input type="email">
```

### ✅ Correct

```html
<input
type="email"
required>
```

---

# Practice

Open the `index.html` file in this folder to see a complete advanced HTML form that demonstrates all the attributes covered in this lesson.