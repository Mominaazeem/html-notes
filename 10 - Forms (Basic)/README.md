# HTML Forms (Basics)

## What are HTML Forms?

HTML forms are used to collect information from users. They allow users to enter data such as their name, email, password, phone number, and more.

Forms are commonly used on websites for:

- User Registration
- Login
- Contact Forms
- Feedback
- Surveys

HTML forms are created using the `<form>` tag.

---

# Basic Syntax

```html
<form>

</form>
```

---

# Purpose

HTML forms are used to:

- Collect user information.
- Allow users to interact with a website.
- Create registration and login pages.
- Receive feedback from users.

---

# When to Use HTML Forms

Use HTML forms whenever you need users to enter information.

Examples include:

- Registration Forms
- Login Forms
- Contact Forms
- Search Forms
- Feedback Forms

---

# HTML Form Elements

## 1. `<form>`

### Purpose

The `<form>` tag is used to create a form. All form elements must be placed inside it.

### Example

```html
<form>

</form>
```

---

## 2. `<label>`

### Purpose

The `<label>` tag provides a label for an input field. It tells users what information they need to enter.

### Example

```html
<label for="name">Full Name:</label>
```

---

## 3. `<input>`

### Purpose

The `<input>` tag is used to create different types of input fields where users can enter information.

---

# Common Input Types

## Text Input

Used to enter short text such as a person's name.

```html
<input type="text">
```

---

## Email Input

Used to enter an email address.

```html
<input type="email">
```

---

## Password Input

Used to enter passwords. The entered characters are hidden.

```html
<input type="password">
```

---

## Number Input

Used to enter numbers only.

```html
<input type="number">
```

---

## Telephone Input

Used to enter a phone number.

```html
<input type="tel">
```

---

## Date Input

Used to select a date.

```html
<input type="date">
```

---

## Radio Button

Allows the user to select **only one** option from a group.

```html
<input type="radio">
```

---

## Checkbox

Allows the user to select **one or more** options.

```html
<input type="checkbox">
```

---

## File Upload

Allows users to upload a file from their device.

```html
<input type="file">
```

---

## Submit Button

Used to submit the form.

```html
<input type="submit">
```

---

## Reset Button

Used to clear all the information entered in the form.

```html
<input type="reset">
```

---

## 4. `<textarea>`

### Purpose

The `<textarea>` tag allows users to enter multiple lines of text.

### When to Use

Use it for comments, messages, or addresses.

### Example

```html
<textarea rows="4" cols="30"></textarea>
```

---

## 5. `<select>`

### Purpose

The `<select>` tag creates a drop-down list.

### When to Use

Use it when users need to choose one option from multiple choices.

### Example

```html
<select>
    <option>Pakistan</option>
    <option>India</option>
    <option>Canada</option>
</select>
```

---

## 6. `<option>`

### Purpose

The `<option>` tag defines an item inside a drop-down list.

### Example

```html
<option>Pakistan</option>
```

---

## 7. `<button>`

### Purpose

The `<button>` tag creates a clickable button.

### Example

```html
<button>Click Me</button>
```

---

# Best Practices

- ✅ Use a `<label>` for every input field.
- ✅ Choose the correct input type.
- ✅ Keep your form simple and easy to understand.
- ✅ Group related fields together.
- ✅ Test your form before using it.

---

# Common Mistakes

### ❌ Incorrect

```html
<input>
```

### ✅ Correct

```html
<input type="text">
```

---

### ❌ Incorrect

```html
Name:
<input type="text">
```

### ✅ Correct

```html
<label for="name">Name:</label>
<input type="text" id="name">
```

---

# Practice

Open the `index.html` file in this folder to see a basic contact form and a student registration form using the form elements covered in this lesson.ssss