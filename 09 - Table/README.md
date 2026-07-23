# HTML Tables

## What are HTML Tables?

HTML tables are used to organize and display data in rows and columns.

They are useful for presenting structured information such as timetables, marksheets, price lists, schedules, and reports.

HTML tables are created using the `<table>` tag.

---

# Basic Structure of a Table

```html
<table>
    <tr>
        <th>Header 1</th>
        <th>Header 2</th>
    </tr>

    <tr>
        <td>Data 1</td>
        <td>Data 2</td>
    </tr>
</table>
```

---

# HTML Table Tags

## 1. `<table>`

### Purpose

The `<table>` tag is used to create a table.

### When to Use

Use it whenever you want to display data in rows and columns.

---

## 2. `<tr>` (Table Row)

### Purpose

The `<tr>` tag creates a new row inside a table.

### When to Use

Use one `<tr>` tag for each row.

---

## 3. `<th>` (Table Header)

### Purpose

The `<th>` tag creates a header cell.

By default, the text is **bold** and **center-aligned**.

### When to Use

Use `<th>` for column or row headings.

---

## 4. `<td>` (Table Data)

### Purpose

The `<td>` tag creates a normal data cell.

### When to Use

Use it to display actual data inside the table.

---

## 5. `<caption>`

### Purpose

The `<caption>` tag adds a title to the table.

### When to Use

Use it whenever your table needs a heading.

---

## 6. `<thead>`

### Purpose

The `<thead>` tag groups the header section of a table.

### When to Use

Use it to organize table headers.

---

## 7. `<tbody>`

### Purpose

The `<tbody>` tag groups the main content of a table.

### When to Use

Use it to organize the table body.

---

## 8. `<tfoot>`

### Purpose

The `<tfoot>` tag groups the footer section of a table.

### When to Use

Use it for totals, summaries, or footer information.

---

# Colspan

## What is `colspan`?

The `colspan` attribute allows a cell to span across multiple columns.

### Example

```html
<td colspan="2">Student Information</td>
```

---

# Rowspan

## What is `rowspan`?

The `rowspan` attribute allows a cell to span across multiple rows.

### Example

```html
<td rowspan="2">Monday</td>
```

---

# Example

```html
<table border="1">

    <caption>Student Marks</caption>

    <tr>
        <th>Name</th>
        <th>Subject</th>
        <th>Marks</th>
    </tr>

    <tr>
        <td>Ali</td>
        <td>HTML</td>
        <td>95</td>
    </tr>

</table>
```

---

# Difference Between `<th>` and `<td>`

| `<th>` | `<td>` |
|---------|---------|
| Table Header | Table Data |
| Bold by default | Normal text |
| Used for headings | Used for actual data |

---

# Best Practices

- ✅ Always use `<th>` for headings.
- ✅ Add a `<caption>` when appropriate.
- ✅ Use `<thead>`, `<tbody>`, and `<tfoot>` for better organization.
- ✅ Keep your table neat and easy to read.
- ✅ Use `colspan` and `rowspan` only when needed.

---

# Common Mistakes

### ❌ Incorrect

```html
<table>

<td>Ali</td>

</table>
```

A `<td>` must always be inside a `<tr>`.

### ✅ Correct

```html
<table>

<tr>
    <td>Ali</td>
</tr>

</table>
```

---

# Practice

Open the `index.html` file in this folder to see different examples of HTML tables, including basic tables, captions, `thead`, `tbody`, `tfoot`, `colspan`, and `rowspan`.