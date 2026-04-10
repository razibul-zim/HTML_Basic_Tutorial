# 📄 HTML Basics – Learning Files

This repository contains practice files for learning the basics of HTML. Each file covers one specific topic.

---

## 📁 Files Overview

---

### 1. `form.html` — HTML Forms

Forms are used to collect input from the user.

**What's inside:**

| Element | What it does |
|---|---|
| `<form>` | The main container for a form |
| `<input type="text">` | A field to type plain text |
| `<input type="email">` | A field to type an email address |
| `<input type="checkbox">` | A checkbox — user can select multiple options |
| `<input type="radio">` | A radio button — user can select only one option |
| `<input type="range">` | A slider to pick a value in a range |
| `<input type="reset">` | A button to clear the form |
| `<input type="submit">` | A button to submit the form |
| `<label>` | A text label for an input field |
| `placeholder` | Hint text shown inside an input field |

> 💡 **Key point:** The `for` attribute in `<label>` must match the `id` of the `<input>` to connect them.

---

### 2. `Grouping.html` — Grouping Elements

Used to wrap multiple HTML elements together into one block.

**What's inside:**

| Element | What it does |
|---|---|
| `<div>` | A block-level container to group elements |

> 💡 **Key point:** `<div>` has no visual style by default. You add styles using CSS. In this file, a `border` and `margin` are added with CSS to make it visible.

---

### 3. `img.html` — Image Tag

Used to display an image on a webpage.

**What's inside:**

| Attribute | What it does |
|---|---|
| `src` | The URL or file path of the image |
| `alt` | Text shown if the image fails to load (also important for accessibility) |
| `width` | Sets the width of the image in pixels |

> 💡 **Key point:** `<img>` is a self-closing tag — it has no closing tag. Always add `alt` text for every image.

---

### 4. `inline_vs_blockline.html` — Inline vs Block Elements

HTML elements are displayed in two main ways — **Inline** and **Block**.

**What's inside:**

| Type | Element | Behavior |
|---|---|---|
| Inline | `<a>` | Does not start on a new line. Only takes up as much space as its content |
| Block | `<h1>` | Always starts on a new line and takes up the full width |

> 💡 **Key point:**
> - **Block elements:** `<div>`, `<h1>`–`<h6>`, `<p>`, `<ul>`, `<table>`, etc.
> - **Inline elements:** `<a>`, `<span>`, `<img>`, `<strong>`, `<em>`, etc.

---

### 5. `link.html` — Hyperlinks

Used to navigate from one page to another (or to an external website).

**What's inside:**

| Attribute | What it does |
|---|---|
| `href` | The URL or destination of the link |
| `target="_blank"` | Opens the link in a new browser tab |

> 💡 **Key point:** Without `target="_blank"`, the link opens in the same tab. With it, a new tab opens.

---

### 6. `list.html` — Lists

HTML supports three types of lists.

**What's inside:**

| Element | Type | What it does |
|---|---|---|
| `<ol>` | Ordered List | A numbered list (1, 2, 3…) |
| `<ul>` | Unordered List | A bullet point list |
| `<dl>` | Description List | A list of terms with their descriptions |
| `<li>` | List Item | Each item inside `<ol>` or `<ul>` |
| `<dt>` | Description Term | The term/title inside a `<dl>` |
| `<dd>` | Description Detail | The description of the `<dt>` term |

---

### 7. `quotation_address_abbreviation.html` — Quotation, Address & Abbreviation

Special HTML tags for quotes, contact info, and short forms.

**What's inside:**

| Element | What it does |
|---|---|
| `<q>` | A short inline quote — browser adds quotation marks automatically |
| `<blockquote>` | A long quote — displayed as a separate indented block |
| `<address>` | Used for contact information or an address |
| `<abbr>` | An abbreviation — the full form is written in the `title` attribute |

> 💡 **Key point:** `<abbr title="As soon as possible">ASAP</abbr>` — hovering over the text shows the full form.

---

### 8. `Semantic.html` — Semantic Elements

Semantic HTML means using tags that describe the **meaning** of the content, not just its appearance.

**What's inside:**

| Element | What it does |
|---|---|
| `<article>` | A self-contained piece of content (e.g. a blog post or news article) |
| `<header>` | The top/header section of a page or content block |
| `<footer>` | The bottom section of a page (e.g. author info, copyright) |

> 💡 **Key point:** Semantic tags work like `<div>` but they give meaning to the content. This helps browsers, search engines, and screen readers understand the page better.

**Other common semantic tags:** `<nav>`, `<section>`, `<main>`, `<aside>`, `<figure>`, `<figcaption>`

---

### 9. `table.html` — Tables

Used to display data in rows and columns.

**What's inside:**

| Element | What it does |
|---|---|
| `<table>` | The main container for a table |
| `<thead>` | The header section of the table |
| `<tbody>` | The main data section of the table |
| `<tr>` | Table Row — one horizontal row |
| `<th>` | Table Header cell — bold and centered by default |
| `<td>` | Table Data cell — a regular cell |
| `rowspan` | Makes a cell stretch across multiple rows |
| `colspan` | Makes a cell stretch across multiple columns |
| `border-collapse: collapse` | Merges the cell borders into a single clean border |

---

## 🧩 Input Type Files

These files each show one specific `<input>` type in HTML. All input types are used inside a `<form>` tag.

---

### 10. `Input_type_text.html` — Text Input

The most basic input field for typing any plain text.

**What's inside:**

| Attribute | What it does |
|---|---|
| `type="text"` | Creates a single-line text input field |
| `id` | Unique identifier to connect with a `<label>` |
| `name` | The key name used when the form is submitted |

> 💡 **Key point:** Used for names, usernames, or any short free-text input.

---

### 11. `Input_type_password.html` — Password Input

A text field that hides what the user types (shows dots or stars).

**What's inside:**

| Attribute | What it does |
|---|---|
| `type="password"` | Hides the typed characters for privacy |

> 💡 **Key point:** The characters are hidden on screen but are still sent as plain text unless the form uses HTTPS.

---

### 12. `Input_type_Email.html` — Email Input

A text field made specifically for email addresses.

**What's inside:**

| Attribute | What it does |
|---|---|
| `type="email"` | Validates that the input looks like an email (contains `@`) |
| `name` | The key name used when the form is submitted |

> 💡 **Key point:** The browser automatically checks if the value is a valid email format before submitting.

---

### 13. `Input_type_number.html` — Number Input

A field that only accepts numbers, with up/down arrows to increase or decrease the value.

**What's inside:**

| Attribute | What it does |
|---|---|
| `type="number"` | Only allows numeric input |
| `min` | Sets the minimum allowed value |
| `max` | Sets the maximum allowed value |

> 💡 **Key point:** In this file, the user can only enter a number between 1 and 5.

---

### 14. `Input_type_range.html` — Range Slider

A sliding bar that lets the user pick a value between a min and max.

**What's inside:**

| Attribute | What it does |
|---|---|
| `type="range"` | Shows a draggable slider |
| `min` | The lowest value of the slider |
| `max` | The highest value of the slider |

> 💡 **Key point:** Good for things like volume control or brightness. The exact number is not shown by default — you need JavaScript to display it.

---

### 15. `Input_type_checkbox.html` — Checkbox

Small boxes the user can check or uncheck. Multiple options can be selected at the same time.

**What's inside:**

| Attribute | What it does |
|---|---|
| `type="checkbox"` | Creates a checkable box |
| `name` | Groups checkboxes together (same name = same group) |
| `value` | The data sent when this checkbox is checked |

> 💡 **Key point:** Unlike radio buttons, checkboxes allow the user to select **more than one** option.

---

### 16. `Input_type_radio.html` — Radio Button

Small circular buttons where the user can pick **only one** option from a group.

**What's inside:**

| Attribute | What it does |
|---|---|
| `type="radio"` | Creates a radio button |
| `name` | All radio buttons with the same `name` belong to the same group |
| `value` | The data sent when this option is selected |

> 💡 **Key point:** All radio buttons in a group must share the same `name` attribute — this is what makes only one selectable at a time.

---

### 17. `Input_type_color.html` — Color Picker

Opens a color picker so the user can choose any color visually.

**What's inside:**

| Attribute | What it does |
|---|---|
| `type="color"` | Shows a color picker box |
| `value` | Sets the default starting color (must be a hex code like `#50A19A`) |

> 💡 **Key point:** The selected color is returned as a hex code (e.g. `#ff0000` for red).

---

### 18. `Input_type_Date.html` — Date Picker

Lets the user pick a date from a calendar popup.

**What's inside:**

| Attribute | What it does |
|---|---|
| `type="date"` | Shows a date picker |
| `min` | The earliest date the user can pick |

> 💡 **Key point:** In this file, `min="2000-01-01"` means the user cannot select any date before January 1, 2000.

---

### 19. `Input_type_month.html` — Month Picker

Lets the user pick a specific year and month (no exact day).

**What's inside:**

| Attribute | What it does |
|---|---|
| `type="month"` | Shows a month and year picker |
| `min` | The earliest month the user can pick (format: `YYYY-MM`) |

> 💡 **Key point:** Useful when you only need the month and year, like for a credit card expiry date.

---

### 20. `Inpur_date_time.html` — Date & Time Picker

Lets the user pick both a date and a time together.

**What's inside:**

| Attribute | What it does |
|---|---|
| `type="datetime-local"` | Shows a combined date and time picker |

> 💡 **Key point:** "local" means it uses the user's local timezone. The value format is `YYYY-MM-DDTHH:MM`.

---

### 21. `Input_type_file.html` — File Upload

Lets the user pick and upload a file from their device.

**What's inside:**

| Attribute | What it does |
|---|---|
| `type="file"` | Opens a file browser dialog |
| `name` | The key name used when the form is submitted |

> 💡 **Key point:** To allow only specific file types, add `accept=".pdf,.jpg"`. To allow multiple files, add the `multiple` attribute.

---

### 22. `Input_type_tel.html` — Telephone Number Input

A field for entering a phone number.

**What's inside:**

| Attribute | What it does |
|---|---|
| `type="tel"` | A field for phone numbers |
| `placeholder` | Shows a hint like `+880` inside the field |
| `pattern` | A regex rule the number must match before submitting |
| `required` | The form cannot be submitted if this field is empty |

> 💡 **Key point:** `type="tel"` does not validate the format automatically — you must use the `pattern` attribute for that. The pattern here matches Bangladeshi mobile numbers.

---

### 23. `Input_type_search.html` — Search Field

A text field designed for search input.

**What's inside:**

| Attribute | What it does |
|---|---|
| `type="search"` | A search input field — some browsers add a clear (✕) button automatically |

> 💡 **Key point:** Functionally similar to `type="text"`, but tells the browser and assistive tools that this is a search field.

---

### 24. `Input_type_reset.html` — Reset Button

A button that clears all the fields in a form back to their default values.

**What's inside:**

| Attribute | What it does |
|---|---|
| `type="reset"` | Resets all form fields to their original/default values |
| `value` | The text shown on the button |

> 💡 **Key point:** Reset brings fields back to the value set in the HTML (e.g. `value="John"`), not just empty.

---

## 🔧 Input Attributes Files

These files show important **attributes** that can be added to input fields to control their behavior.

---

### 25. `value.html` — Value Attribute

Sets a default value inside an input field when the page loads.

**What's inside:**

| Attribute | What it does |
|---|---|
| `value="John"` | Pre-fills the input field with the text "John" |

> 💡 **Key point:** The user can still change the value. It is just a starting/default value shown in the field.

---

### 26. `size.html` — Size Attribute

Controls the visible width of an input field (how many characters fit visually).

**What's inside:**

| Attribute | What it does |
|---|---|
| `size="50"` | Makes the input field wide enough to show 50 characters at once |

> 💡 **Key point:** `size` only changes how wide the field **looks** — it does not limit how many characters the user can type. Use `maxlength` to limit input length.

---

### 27. `maxlength.html` — Maxlength Attribute

Limits the number of characters a user can type into an input field.

**What's inside:**

| Attribute | What it does |
|---|---|
| `maxlength="4"` | The user cannot type more than 4 characters |
| `size="4"` | Makes the field visually 4 characters wide |

> 💡 **Key point:** Great for fields like PIN codes, OTPs, or short codes where you need a strict character limit.

---

### 28. `readonly.html` — Readonly Attribute

Makes an input field visible and selectable but the user **cannot edit** it.

**What's inside:**

| Attribute | What it does |
|---|---|
| `readonly` | The field is shown but cannot be changed by the user |

> 💡 **Key point:** Unlike `disabled`, a `readonly` field **is still submitted** with the form. It is useful for showing data that should not be changed, like an auto-filled username.

---

### 29. `disable.html` — Disabled Attribute

Completely disables an input field — it is grayed out and cannot be clicked or edited.

**What's inside:**

| Attribute | What it does |
|---|---|
| `disabled` | Grays out the field and blocks all interaction |

> 💡 **Key point:** A `disabled` field is **NOT submitted** with the form. This is the main difference from `readonly`.

| | `readonly` | `disabled` |
|---|---|---|
| User can see it | ✅ | ✅ |
| User can edit it | ❌ | ❌ |
| Submitted with form | ✅ | ❌ |

---

### 30. `multiple.html` — Multiple Attribute

Allows the user to select or upload **more than one** file at a time.

**What's inside:**

| Attribute | What it does |
|---|---|
| `multiple` | Lets the user pick multiple files in one go |

> 💡 **Key point:** Hold `Ctrl` (or `Cmd` on Mac) while clicking to select multiple files. The `multiple` attribute also works with `type="email"` to allow multiple email addresses separated by commas.

---

## 🗂️ Advanced Form Elements

These files show more powerful form-related HTML elements.

---

### 31. `dataset.html` — Datalist Element

Shows a dropdown list of suggestions while the user types, but still allows free text input.

**What's inside:**

| Element / Attribute | What it does |
|---|---|
| `<datalist>` | Holds a list of suggested options |
| `<option>` | Each suggestion in the list |
| `list` | Links the `<input>` to a `<datalist>` using the datalist's `id` |

> 💡 **Key point:** The `list` attribute on `<input>` must match the `id` of `<datalist>`. Unlike `<select>`, the user can still type anything — the datalist only gives suggestions.

---

### 32. `fieldset.html` — Fieldset & Legend

Groups related form fields together inside a visible box with a title.

**What's inside:**

| Element | What it does |
|---|---|
| `<fieldset>` | Draws a box around a group of form fields |
| `<legend>` | The title/label shown at the top of the fieldset box |

> 💡 **Key point:** `<fieldset>` is great for long forms where you want to visually separate sections, like "Personal Info", "Address", "Payment" etc.

---

### 33. `Select.html` — Select Dropdown

A dropdown menu that lets the user pick one (or more) options from a list.

**What's inside:**

| Element / Attribute | What it does |
|---|---|
| `<select>` | Creates the dropdown menu |
| `<option>` | Each item in the dropdown |
| `selected` | Pre-selects a specific option when the page loads |
| `size="3"` | Shows 3 options visible at once (turns it into a list box) |
| `multiple` | Allows selecting more than one option (hold Ctrl to multi-select) |

> 💡 **Key point:** By default, the first `<option>` is selected. Use the `selected` attribute on any option to change the default selection.

---

### 34. `text_area.html` — Textarea

A large multi-line text box where users can type longer text, like messages or comments.

**What's inside:**

| Element / Attribute | What it does |
|---|---|
| `<textarea>` | Creates a multi-line text input box |
| `rows="4"` | Sets the visible height (number of lines shown) |
| `cols="50"` | Sets the visible width (number of characters per line) |

> 💡 **Key point:** Unlike `<input type="text">` which is single-line, `<textarea>` allows multiple lines. Any text placed between `<textarea>` and `</textarea>` appears as the default content.

---

### 35. `output.html` — Output Element

Displays the result of a calculation or user action directly on the page.

**What's inside:**

| Element / Attribute | What it does |
|---|---|
| `<output>` | Displays a calculated or dynamic result |
| `name` | The name of the output field |
| `for` | Links the output to the input fields that produce the result (space-separated ids) |

> 💡 **Key point:** `<output>` is just a display element — it does not calculate on its own. You need JavaScript to update its value based on input changes.

---

## 🧠 Quick Reference

```
form.html                           → input, form controls
Grouping.html                       → div, layout grouping
img.html                            → img tag, src, alt
inline_vs_blockline.html            → inline vs block display
link.html                           → anchor tag, href, target
list.html                           → ol, ul, dl
quotation_address_abbreviation.html → q, blockquote, address, abbr
Semantic.html                       → article, header, footer
table.html                          → table, tr, td, th, rowspan, colspan

Input_type_text.html                → type="text"
Input_type_password.html            → type="password"
Input_type_Email.html               → type="email"
Input_type_number.html              → type="number", min, max
Input_type_range.html               → type="range", min, max
Input_type_checkbox.html            → type="checkbox", name, value
Input_type_radio.html               → type="radio", name, value
Input_type_color.html               → type="color", value
Input_type_Date.html                → type="date", min
Input_type_month.html               → type="month", min
Inpur_date_time.html                → type="datetime-local"
Input_type_file.html                → type="file", accept, multiple
Input_type_tel.html                 → type="tel", pattern, required
Input_type_search.html              → type="search"
Input_type_reset.html               → type="reset"

value.html                          → value attribute (default value)
size.html                           → size attribute (field width)
maxlength.html                      → maxlength attribute (character limit)
readonly.html                       → readonly (visible, not editable, submitted)
disable.html                        → disabled (grayed out, not submitted)
multiple.html                       → multiple (select/upload more than one)

dataset.html                        → datalist, option, list attribute
fieldset.html                       → fieldset, legend
Select.html                         → select, option, selected, size, multiple
text_area.html                      → textarea, rows, cols
output.html                         → output, for attribute
```

---

## 🛠️ How to Run

Open any `.html` file in a browser:
1. Just **double-click** the file, or
2. Use the **Live Server** extension in VS Code for live preview

---

> 📌 These files are made for HTML beginners. Each file focuses on one topic and is a great starting point for practice.
