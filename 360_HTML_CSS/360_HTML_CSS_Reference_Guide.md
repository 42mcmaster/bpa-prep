# 360 HTML and CSS Coding Reference Guide

This guide is for the BPA **360 HTML and CSS Coding** event (called 415 or 405 Fundamentals of Web Design in past years). Printed reference material is allowed during the regional event, so print this guide and bring it with you.

> **Note:** References are **not** allowed during the Certiport HTML and CSS certification exam that is part of the national event. Study this guide ahead of time for that exam.

---

## Table of Contents

1. [About This Event](#1-about-this-event)
2. [Using Notepad During the Event](#2-using-notepad-during-the-event)
3. [HTML5 Page Template](#3-html5-page-template)
4. [How HTML Works](#4-how-html-works)
5. [Head Section Tags](#5-head-section-tags)
6. [Page Structure Tags](#6-page-structure-tags)
7. [Text Tags](#7-text-tags)
8. [Links](#8-links)
9. [Images](#9-images)
10. [Lists](#10-lists)
11. [Tables](#11-tables)
12. [Forms](#12-forms)
13. [Audio and Video](#13-audio-and-video)
14. [Special Characters (HTML Entities)](#14-special-characters-html-entities)
15. [How CSS Works](#15-how-css-works)
16. [CSS Selectors](#16-css-selectors)
17. [Colors](#17-colors)
18. [Fonts and Text](#18-fonts-and-text)
19. [CSS Units](#19-css-units)
20. [The Box Model](#20-the-box-model)
21. [Display, Float, and Clear](#21-display-float-and-clear)
22. [Centering](#22-centering)
23. [Flexbox](#23-flexbox)
24. [Responsive Design](#24-responsive-design)
25. [Accessibility](#25-accessibility)
26. [Common BPA Patterns](#26-common-bpa-patterns)
27. [Complete Example Page](#27-complete-example-page)
28. [Web Concepts for the Multiple Choice](#28-web-concepts-for-the-multiple-choice)
29. [Common Mistakes](#29-common-mistakes)
30. [Final Checklist](#30-final-checklist)

---

## 1. About This Event

| | |
|---|---|
| **Format** | Multiple choice questions, then a hands-on build (application) |
| **Time** | 90 minutes total |
| **Editor** | Notepad only. Notepad++, VS Code, and Dreamweaver will get you disqualified. |
| **AI** | Not allowed |
| **What you may bring** | Printed reference material (like this guide), pencils, pens |
| **What you may not bring** | Old BPA tests or sample tests in any form |

**The build:** The test gives you a screen capture of a finished web page and a list of specifications (colors, fonts, sizes, text to type). You rebuild the page in Notepad using HTML5 and an external CSS file. Graders check your code line by line against a rubric, so **follow the specifications exactly**. Every color, font, and spelling counts.

**Skills listed for 2026–27:**

1. Build pages with semantic HTML5 and CSS3, including responsive text and layout, accessibility, and search engine friendliness.
2. Follow web accessibility guidelines (WCAG) and make pages work in all browsers.
3. Build accessible, responsive data tables, add optimized images, and write safe, easy-to-use links.

**Time plan:** about 20 minutes for the multiple choice, about 70 minutes for the build. Save and refresh the browser often while you build.

---

## 2. Using Notepad During the Event

Notepad has no color coding and no auto-complete, so small mistakes are easy to make and hard to see. These steps prevent most problems.

### Saving a file correctly

1. Click **File > Save As**.
2. Change **Save as type** from "Text Documents (\*.txt)" to **All Files (\*.\*)**.
3. Type the full file name, like `index.html` or `styles.css`.
4. Set **Encoding** to **UTF-8**.
5. Click **Save**.

If you skip step 2, Notepad saves the file as `index.html.txt`. It will open as plain text instead of a web page, and your CSS file will not load.

### Working routine

- Save the HTML and CSS files in the **same folder** as the images the test gives you.
- Open `index.html` in the browser by double-clicking it.
- After every change: **save in Notepad (Ctrl+S), then refresh the browser (F5)**.
- Keep two Notepad windows open: one for `index.html` and one for `styles.css`.
- Type the closing tag right after the opening tag, then fill in the middle. This keeps you from forgetting closing tags.
- Indent with 4 spaces or a tab so you can see which tags are inside which.

### If the CSS does nothing

1. Is the file really named `styles.css` (not `styles.css.txt`)?
2. Does the `href` in your `<link>` tag match the file name exactly?
3. Is the CSS file in the same folder as the HTML file?
4. Is every `{` matched with a `}`? One missing brace can break every rule after it.
5. Did you use `:` between property and value and `;` at the end of each line?

---

## 3. HTML5 Page Template

Memorize this. Almost every build starts with it.

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>12345 - HTML and CSS Coding</title>
    <link rel="stylesheet" href="styles.css">
</head>
<body>
    <div id="wrapper">
        <!-- All page content goes here -->
    </div>
</body>
</html>
```

| Line | What it does |
|---|---|
| `<!DOCTYPE html>` | Tells the browser this is an HTML5 page. Must be the very first line. |
| `<html lang="en">` | Starts the page and sets the language to English. Screen readers use `lang` to pick the right pronunciation. |
| `<head>` | Holds information *about* the page. Nothing in the head shows on the page itself. |
| `<meta charset="UTF-8">` | Sets the character set so symbols and letters display correctly. |
| `<meta name="viewport" ...>` | Makes phones show the page at their real width. Needed for responsive design. |
| `<title>` | Text in the browser tab. The test tells you the exact format (usually your contestant number plus the event name). |
| `<link rel="stylesheet" href="styles.css">` | Connects the external CSS file. |
| `<body>` | Holds everything visible on the page. **Do not put any attributes on the body tag.** |

---

## 4. How HTML Works

**HTML** stands for **HyperText Markup Language**. It describes the *structure and content* of a page: what is a heading, what is a paragraph, what is a list. CSS controls how it *looks*.

### Tags and elements

Most tags come in pairs: an opening tag and a closing tag with a forward slash.

```html
<p>This is a paragraph.</p>
```

The opening tag, the content, and the closing tag together are called an **element**.

### Void (empty) elements

Some elements have no content and no closing tag:

```html
<br>                                   <!-- line break -->
<hr>                                   <!-- horizontal rule (line) -->
<img src="logo.png" alt="Logo">        <!-- image -->
<meta charset="UTF-8">                 <!-- meta information -->
<link rel="stylesheet" href="styles.css">
<input type="text">
```

In HTML5 you do not need the slash at the end (`<br>` is fine). `<br />` also works.

### Attributes

Attributes add information to a tag. They go in the **opening** tag, written as `name="value"`.

```html
<a href="about.html" title="Learn about us">About</a>
<img src="logo.png" alt="Company logo" id="logo" class="center">
```

| Attribute | Used for |
|---|---|
| `id` | A unique name for one element. Use it only **once** per page. CSS selects it with `#`. |
| `class` | A group name that can be used on **many** elements. CSS selects it with `.`. An element can have more than one class: `class="note big"`. |
| `title` | Tooltip text shown when the mouse is over the element. |
| `style` | Inline CSS. **Not allowed in BPA builds.** |
| `lang` | Language of the content. |

### Nesting

Tags must close in the reverse order they opened, like boxes inside boxes.

```html
<p><strong>Correct</strong></p>
<p><strong>Wrong</p></strong>
```

### Comments

Comments are notes in the code. The browser does not display them. Some BPA tests require a specific comment, and the rubric gives points for it.

```html
<!-- This is an HTML comment -->
```

```css
/* This is a CSS comment */
```

---

## 5. Head Section Tags

```html
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <meta name="description" content="Bike rentals on the Medina River Trail">
    <title>12345 - HTML and CSS Coding</title>
    <link rel="stylesheet" href="styles.css">
    <!-- Home page for the business -->
</head>
```

- `<meta name="description">` is the short summary search engines show under the page title in search results. It helps **SEO** (search engine optimization).
- `<style>` tags (internal CSS) and `<script>` tags can also go in the head, but **BPA builds do not allow `<style>` tags**. Put all CSS in the external file.

---

## 6. Page Structure Tags

HTML5 added **semantic** tags. "Semantic" means the tag name describes what the content *is*. Screen readers and search engines use these tags to understand the page.

```html
<header>Logo, site name, and often the navigation</header>
<nav>Main navigation links</nav>
<main>The main content of the page (use only one)</main>
<section>A group of related content with its own heading</section>
<article>A complete piece that could stand alone, like a blog post</article>
<aside>Side content, like a sidebar or related links</aside>
<footer>Copyright, contact info, small links</footer>
```

`<div>` and `<span>` have **no meaning**. They are just containers for styling.

| Tag | Type | Use it for |
|---|---|---|
| `<div>` | Block | Grouping a section so you can style it, like a wrapper or container |
| `<span>` | Inline | Styling a few words inside a sentence, like making "(upon request)" green |

```html
<li>Child seat <span class="note">(upon request)</span></li>
```

---

## 7. Text Tags

### Headings

HTML has **6 heading levels**, `<h1>` (biggest, most important) through `<h6>` (smallest).

```html
<h1>Main Page Title</h1>
<h2>Section Heading</h2>
<h3>Sub-section Heading</h3>
```

- Use **one** `<h1>` per page.
- Do not skip levels (do not go from `<h1>` to `<h3>`). Screen reader users move through the page by heading level.
- Choose the heading level for its meaning, not its size. Change the size with CSS.

### Paragraphs, breaks, and lines

```html
<p>A paragraph. Browsers add space above and below it.</p>
Line one<br>Line two
<hr>
```

- `<br>` = line break (same paragraph, new line).
- `<hr>` = horizontal rule, a line across the page. Style it with CSS (see [Common BPA Patterns](#26-common-bpa-patterns)).

### Text formatting

```html
<strong>Important text (bold)</strong>
<b>Bold text with no extra importance</b>
<em>Emphasized text (italic)</em>
<i>Italic text with no extra emphasis</i>
<u>Underlined text</u>
<mark>Highlighted text</mark>
<small>Smaller text</small>
<del>Deleted (crossed out) text</del>
<ins>Inserted text</ins>
H<sub>2</sub>O        <!-- subscript -->
x<sup>2</sup>         <!-- superscript -->
```

`<strong>` and `<em>` are preferred because screen readers can announce the emphasis. If the test says "underline the heading using CSS," use `text-decoration: underline;` in the CSS, not `<u>`.

---

## 8. Links

The `<a>` (anchor) tag makes a link. `href` is where the link goes.

```html
<!-- Another page in the same folder (relative link) -->
<a href="menu.html">Menu</a>

<!-- A full web address (absolute link) -->
<a href="https://bpa.org">BPA Website</a>

<!-- Email link: opens the user's email program -->
<a href="mailto:info@example.com">Email us</a>

<!-- Phone link: dials on a phone -->
<a href="tel:+13305551234">Call us</a>

<!-- Download a file -->
<a href="menu.pdf" download>Download our menu (PDF)</a>
```

### Relative vs. absolute links

| Type | Example | Use for |
|---|---|---|
| Relative | `href="about.html"` or `href="pages/about.html"` | Pages in your own site |
| Absolute | `href="https://www.example.com/about.html"` | Pages on other sites |

### Jumping to a spot on the same page

1. Give the target an `id`.
2. Link to it with `#` and the id.

```html
<a href="#rules">Trail Rules</a>

<!-- later on the page -->
<h2 id="rules">TRAIL RULES</h2>
```

### Opening a link in a new tab (safely)

```html
<a href="https://example.com" target="_blank" rel="noopener noreferrer">Example (opens in new tab)</a>
```

`rel="noopener noreferrer"` stops the new page from controlling your page. This is the **secure** way to use `target="_blank"`.

### Navigation bar with pipes (from past BPA tests)

```html
<nav>
    <a href="index.html">Home</a> |
    <a href="menu.html">Menu</a> |
    <a href="order.html">Order</a>
</nav>
```

```css
nav {
    text-align: center;
}
```

For a navigation bar built with flexbox, see [Flexbox](#23-flexbox).

### Good link text

Link text should say where the link goes. "Email us to reserve a bike" is good. "Click here" is bad, because screen reader users often list all links on a page and "click here" tells them nothing.

---

## 9. Images

```html
<img src="logo.png" alt="Riverside Bike Rentals logo" id="logo">
```

| Attribute | Required? | What it does |
|---|---|---|
| `src` | Yes | The image file name or path |
| `alt` | Yes | Text that describes the image. Screen readers read it, it shows if the image fails to load, and search engines use it. Required for ADA and WCAG. |
| `width` / `height` | Optional | Size in pixels, written without "px": `width="210"` |
| `id` / `class` | Optional | So CSS can style or position the image |

**Size with CSS or HTML?** The test tells you which. If it says "set the width in CSS," do it in the style sheet:

```css
#logo {
    width: 500px;
}
```

Setting `width` and `height` in the HTML as well helps the page load without jumping around, which is part of "optimized images."

**Writing alt text:** Describe what matters about the image in a few words. Do not start with "image of." If the test gives you the alt text, type it exactly.

**Responsive images:** Add this so images never stick out of a narrow screen:

```css
img {
    max-width: 100%;
    height: auto;
}
```

---

## 10. Lists

### Unordered list (bullets)

```html
<ul>
    <li>Helmet and bike lock</li>
    <li>Printed trail map</li>
</ul>
```

### Ordered list (numbers)

```html
<ol>
    <li>Wear your helmet.</li>
    <li>Stay on marked trails.</li>
</ol>
```

### Description list (term and definition)

```html
<dl>
    <dt>HTML</dt>
    <dd>The language that gives a web page its structure.</dd>
</dl>
```

### Styling lists

```css
ul {
    list-style-type: square;     /* disc, circle, square, none */
}

ol {
    list-style-type: upper-roman; /* decimal, lower-alpha, upper-alpha, lower-roman, upper-roman */
    margin-left: 350px;           /* move the whole list to the right */
}

.services {                       /* a list given class="services" */
    color: #1B5E20;
}
```

`list-style-type: none;` removes the bullets. This is common for navigation menus built from a list.

---

## 11. Tables

**Tables are for data only, never for page layout.** Every BPA test says this. Using a table to position the page can cost you points or disqualify the build. Screen readers read layout tables cell by cell, which is confusing.

### An accessible data table

```html
<table>
    <caption>Rental Prices</caption>
    <thead>
        <tr>
            <th scope="col">Bike Type</th>
            <th scope="col">Per Hour</th>
            <th scope="col">Full Day</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <th scope="row">Comfort Bike</th>
            <td>$8</td>
            <td>$35</td>
        </tr>
        <tr>
            <th scope="row">Mountain Bike</th>
            <td>$12</td>
            <td>$50</td>
        </tr>
    </tbody>
</table>
```

| Tag | Meaning |
|---|---|
| `<table>` | The whole table |
| `<caption>` | The table's title. Must be the first thing inside `<table>`. Screen readers announce it. |
| `<thead>` | The header row(s) |
| `<tbody>` | The data rows |
| `<tfoot>` | Optional footer row, like totals |
| `<tr>` | Table row |
| `<th>` | Header cell (bold and centered by default) |
| `<td>` | Data cell |
| `scope="col"` | This header labels its column |
| `scope="row"` | This header labels its row |

### Merging cells

```html
<td colspan="2">Spans two columns</td>
<td rowspan="3">Spans three rows</td>
```

### Styling a table

```css
table {
    border-collapse: collapse;   /* single lines instead of double borders */
    width: 60%;
}

caption {
    font-weight: bold;
    padding: 5px;
}

th, td {
    border: 1px solid #263238;
    padding: 8px;                /* space inside each cell */
    text-align: center;
}

thead th {
    background-color: #1B5E20;
    color: #FFFFFF;
}

tbody tr:nth-child(even) {
    background-color: #F1F8E9;   /* striped rows */
}
```

### Responsive table

A wide table can be wrapped in a div that scrolls sideways on a small screen:

```html
<div class="table-wrap">
    <table> ... </table>
</div>
```

```css
.table-wrap {
    overflow-x: auto;
}
```

Or make the table full width inside a media query (see [Responsive Design](#24-responsive-design)).

---

## 12. Forms

Forms collect information from the user.

```html
<form action="submit.php" method="post">
    <label for="name">Name:</label>
    <input type="text" id="name" name="name" required>

    <label for="email">Email:</label>
    <input type="email" id="email" name="email" required>

    <label for="size">Bike size:</label>
    <select id="size" name="size">
        <option value="small">Small</option>
        <option value="medium">Medium</option>
        <option value="large">Large</option>
    </select>

    <fieldset>
        <legend>Rental length</legend>
        <input type="radio" id="hour" name="length" value="hour">
        <label for="hour">Per hour</label>
        <input type="radio" id="day" name="length" value="day">
        <label for="day">Full day</label>
    </fieldset>

    <input type="checkbox" id="helmet" name="helmet">
    <label for="helmet">I need a helmet</label>

    <label for="notes">Notes:</label>
    <textarea id="notes" name="notes" rows="4" cols="40"></textarea>

    <button type="submit">Reserve</button>
    <button type="reset">Clear</button>
</form>
```

| Part | What it does |
|---|---|
| `action` | Where the form data is sent |
| `method` | `post` sends data hidden; `get` puts it in the web address |
| `<label for="x">` | Names the input whose `id="x"`. **Every input needs a label** for accessibility. Clicking the label also selects the input. |
| `name` | The name the data is sent under |
| `required` | The browser will not submit the form until this is filled in |
| `<fieldset>` and `<legend>` | Groups related inputs with a title |
| Radio buttons with the same `name` | Only one can be picked |

**Input types:** `text`, `email`, `password`, `number`, `date`, `tel`, `url`, `checkbox`, `radio`, `file`, `submit`, `reset`.

---

## 13. Audio and Video

```html
<video width="320" height="240" controls>
    <source src="tour.mp4" type="video/mp4">
    Your browser does not support the video tag.
</video>

<audio controls>
    <source src="welcome.mp3" type="audio/mpeg">
    Your browser does not support the audio tag.
</audio>
```

- `controls` shows the play and pause buttons.
- The text inside shows only in browsers that cannot play the file. This is an example of **progressive enhancement**.
- Add `<track kind="captions" src="captions.vtt" srclang="en">` inside `<video>` for captions (accessibility).

---

## 14. Special Characters (HTML Entities)

Some characters must be typed as codes. The rubric may check for the code itself (for example `&copy;`).

| Code | Shows | Name |
|---|---|---|
| `&copy;` | © | Copyright |
| `&reg;` | ® | Registered trademark |
| `&trade;` | ™ | Trademark |
| `&amp;` | & | Ampersand |
| `&lt;` | < | Less than |
| `&gt;` | > | Greater than |
| `&quot;` | " | Quotation mark |
| `&nbsp;` | (space) | Non-breaking space |
| `&mdash;` | — | Em dash |
| `&ndash;` | – | En dash |

```html
<p>&copy; 2027 Riverside Bike Rentals. All rights reserved.</p>
```

---

## 15. How CSS Works

**CSS** stands for **Cascading Style Sheets**. It controls colors, fonts, spacing, and layout.

### A CSS rule

```css
selector {
    property: value;
    property: value;
}
```

```css
h1 {
    color: #1B5E20;
    font-size: 24pt;
}
```

- The **selector** picks which elements to style.
- Each line is a **declaration**: property, colon `:`, value, semicolon `;`.
- Curly braces `{ }` wrap all the declarations.

### Three ways to add CSS

| Way | How | Allowed in BPA build? |
|---|---|---|
| **External** | A separate `.css` file connected with `<link>` | **Yes — required** |
| Internal | A `<style>` tag in the head | No |
| Inline | A `style="..."` attribute on a tag | No |

### Which style wins (the "cascade")

When two rules set the same property on the same element:

1. **Inline styles** win over everything (highest priority).
2. Then **internal and external** styles. If they are equally specific, the one that comes **last** wins.
3. **Browser default** styles have the lowest priority.

**Specificity** decides between selectors: an **ID** selector (`#logo`) beats a **class** selector (`.center`), which beats an **element** selector (`img`).

`!important` forces a rule to win. Avoid it; it makes styles hard to fix.

### Benefits of external CSS

- One style sheet can format many pages.
- Change the look of a whole site by editing one file.
- HTML stays clean (content is kept separate from design).
- The browser saves (caches) the CSS file, so pages load faster.

---

## 16. CSS Selectors

```css
/* Element selector: every <p> */
p {
    line-height: 1.5;
}

/* Class selector: every element with class="note" */
.note {
    color: #009900;
}

/* ID selector: the one element with id="wrapper" */
#wrapper {
    width: 900px;
}

/* Group selector: several selectors share the same rules */
h1, h2, h3 {
    font-family: Verdana, Arial, sans-serif;
}

/* Descendant selector: <a> tags anywhere inside <nav> */
nav a {
    text-decoration: none;
}

/* Child selector: <p> tags directly inside a <div> */
div > p {
    margin-top: 0;
}

/* Element with a class: only <p> tags with class="slogan" */
p.slogan {
    font-style: italic;
}

/* Universal selector: every element */
* {
    box-sizing: border-box;
}
```

### Link states (pseudo-classes)

Write them in this order (remember "**L**o**V**e **HA**te"):

```css
a:link    { color: #0000EE; }   /* not visited yet */
a:visited { color: #551A8B; }   /* already visited */
a:hover   { color: #F57C00; }   /* mouse is over it */
a:active  { color: #FF0000; }   /* being clicked */
```

Other useful pseudo-classes:

```css
a:focus { outline: 2px solid #F57C00; }       /* selected with the Tab key */
li:first-child { font-weight: bold; }
tr:nth-child(even) { background-color: #EEE; }
```

---

## 17. Colors

Web pages use the **RGB** color system (red, green, blue light). **CMYK** is for printing, not the web.

### Ways to write a color

```css
color: red;                       /* color name */
color: #FF0000;                   /* hexadecimal, 6 digits */
color: #F00;                      /* hexadecimal, 3-digit shorthand */
color: rgb(255, 0, 0);            /* RGB, each value 0 to 255 */
color: rgba(255, 0, 0, 0.5);      /* RGB plus alpha (0 = see-through, 1 = solid) */
```

### Hexadecimal

Hexadecimal is **base 16**: digits 0–9 and letters A–F. A hex color is `#RRGGBB`, two digits each for red, green, and blue. `00` is none of that color and `FF` is the most.

| Color | Hex | RGB |
|---|---|---|
| Black | `#000000` or `#000` | `rgb(0, 0, 0)` |
| White | `#FFFFFF` or `#FFF` | `rgb(255, 255, 255)` |
| Red | `#FF0000` or `#F00` | `rgb(255, 0, 0)` |
| Green (bright) | `#00FF00` or `#0F0` | `rgb(0, 255, 0)` |
| Green (web) | `#009900` or `#090` | `rgb(0, 153, 0)` |
| Blue | `#0000FF` or `#00F` | `rgb(0, 0, 255)` |
| Navy | `#000080` | `rgb(0, 0, 128)` |
| Maroon | `#800000` | `rgb(128, 0, 0)` |
| Gray | `#808080` | `rgb(128, 128, 128)` |
| Dark gray | `#333333` or `#333` | `rgb(51, 51, 51)` |

The 3-digit shorthand works only when each pair repeats: `#FFCC00` → `#FC0`. `#1B5E20` has no shorthand.

### Where colors go

```css
body {
    color: #263238;              /* text color */
    background-color: #E8F5E9;   /* background color */
}

h2 {
    border-bottom: 2px solid #1B5E20;   /* border color */
}
```

**Type the color exactly as the test gives it.** If the test says `rgb(128, 0, 0)`, type the rgb version, not `#800000`.

### Background images

```css
body {
    background-image: url("background.jpg");
    background-repeat: no-repeat;    /* repeat, repeat-x, repeat-y, no-repeat */
    background-position: center;
    background-size: cover;          /* fill the whole area */
}
```

---

## 18. Fonts and Text

### Font family and font stacks

A **font stack** lists fonts in order. The browser uses the first one it has. Always end with a **generic family**.

```css
body {
    font-family: "Times New Roman", Times, serif;
}

p {
    font-family: Helvetica, Arial, sans-serif;
}
```

- Put **quotes** around font names that have spaces: `"Times New Roman"`, `"Courier New"`.
- Separate fonts with commas.
- Keep the order the test gives you.

**The 5 generic font families:**

| Generic family | Look | Examples |
|---|---|---|
| `serif` | Small "feet" on letters | Times New Roman, Georgia |
| `sans-serif` | No feet, clean | Arial, Helvetica, Verdana |
| `monospace` | Every letter the same width | Courier New, Consolas |
| `cursive` | Handwriting style | Comic Sans MS |
| `fantasy` | Decorative | Impact |

### Font properties

```css
p {
    font-size: 12pt;
    font-weight: bold;          /* normal, bold, or 100–900 (400 = normal, 700 = bold) */
    font-style: italic;         /* normal, italic, oblique */
}
```

### Text properties

```css
h1 {
    color: #1B5E20;
    text-align: center;              /* left, right, center, justify */
    text-decoration: underline;      /* none, underline, overline, line-through */
    text-transform: uppercase;       /* uppercase, lowercase, capitalize */
    letter-spacing: 2px;             /* space between letters */
    word-spacing: 5px;               /* space between words */
    line-height: 1.5;                /* space between lines (1.5 times the font size) */
    text-indent: 30px;               /* indents the first line */
}
```

- `text-decoration: none;` removes the underline from links.
- `text-align` centers the **text inside** an element. It does not center the element box itself (see [Centering](#22-centering)).

---

## 19. CSS Units

| Unit | Type | Meaning | Common use |
|---|---|---|---|
| `px` | Fixed | Pixels on the screen | Widths, borders, padding |
| `pt` | Fixed | Points (1pt = 1/72 inch) | Font sizes on BPA tests, print |
| `%` | Relative | Percent of the parent element | Widths that change with the screen |
| `em` | Relative | Times the **parent's** font size (`2em` = twice as big) | Scalable text and spacing |
| `rem` | Relative | Times the **root (html)** font size | Scalable text, easier to predict than em |
| `vw` / `vh` | Relative | 1% of the browser window's width / height | Full-screen sections |

- `em` is useful because it **scales** with the user's font size and device.
- **No space** between number and unit: `20px` is correct, `20 px` does not work.
- `0` needs no unit: `margin: 0;`.

---

## 20. The Box Model

Every element is a box with four layers, from inside to outside:

```text
+---------------------------------------+
|               MARGIN                  |  space outside the border
|   +-------------------------------+   |
|   |           BORDER              |   |  the line around the box
|   |   +-----------------------+   |   |
|   |   |       PADDING         |   |   |  space inside the border
|   |   |   +---------------+   |   |   |
|   |   |   |    CONTENT    |   |   |   |  text, images
|   |   |   +---------------+   |   |   |
|   |   +-----------------------+   |   |
|   +-------------------------------+   |
+---------------------------------------+
```

- **Padding** = space **inside** the border (between the content and the border). It shows the background color.
- **Margin** = space **outside** the border (between this box and other boxes). It is always see-through.

### Shorthand order: clockwise from the top

| You write | Means |
|---|---|
| `margin: 10px;` | All four sides 10px |
| `margin: 10px 20px;` | Top and bottom 10px, left and right 20px |
| `margin: 10px 20px 30px;` | Top 10px, left and right 20px, bottom 30px |
| `margin: 10px 20px 30px 40px;` | Top 10px, right 20px, bottom 30px, left 40px |

Remember **TRBL** ("trouble"): **T**op, **R**ight, **B**ottom, **L**eft. The same order works for `padding` and `border-width`.

```css
#container {
    margin: 20px 100px 20px 100px;   /* top right bottom left */
    padding: 25px;
}

/* the same margin written as separate lines */
#container {
    margin-top: 20px;
    margin-right: 100px;
    margin-bottom: 20px;
    margin-left: 100px;
}
```

**Example:** top border 10px, right 1px, bottom 5px, left 20px → `border-width: 10px 1px 5px 20px;`

### Borders

```css
div {
    border: 4px solid #1B5E20;        /* shorthand: width style color */
}

div {
    border-width: 4px;
    border-style: solid;              /* solid, dashed, dotted, double, groove, none */
    border-color: #1B5E20;
}

h2 {
    border-bottom: 2px solid #1B5E20; /* one side only */
}

.card {
    border-radius: 10px;              /* rounded corners */
}
```

A border will not show unless it has a **style**. `border: 1px #800000;` with no `solid` shows nothing.

### Width, height, and box-sizing

```css
#wrapper {
    width: 900px;
    max-width: 100%;      /* never wider than its parent */
    min-height: 400px;
}
```

By default, `width` is only the content. Padding and border are **added** on top: a 900px box with 20px padding and a 4px border takes up 948px. This rule makes the width include padding and border:

```css
* {
    box-sizing: border-box;
}
```

Only use it if the test allows it, since it changes how sizes add up.

---

## 21. Display, Float, and Clear

### Block vs. inline

| Block elements | Inline elements |
|---|---|
| Start on a new line | Stay in the line of text |
| Take the full width available | Take only as much width as they need |
| Width, height, and margin all work | Width and height do not work |
| `div`, `p`, `h1`–`h6`, `ul`, `ol`, `li`, `table`, `header`, `nav`, `main`, `section`, `footer`, `form` | `span`, `a`, `strong`, `em`, `img`*, `input`* |

\*Images and inputs sit in the line like inline elements but accept width and height.

```css
img { display: block; }        /* make it block (needed to center an image with auto margins) */
li  { display: inline; }       /* make list items sit side by side */
a   { display: inline-block; } /* stays in the line, but accepts width, height, padding */
.hidden { display: none; }     /* removes it from the page */
```

### Float

`float` moves an image to the left or right and lets text wrap around it.

```css
#cp1 {
    float: left;
    margin: 0 15px 10px 0;    /* space between the image and the text */
}

#cp2 {
    float: right;
    margin: 0 0 10px 15px;
}
```

### Clear

`clear` makes an element start **below** any floated element instead of wrapping beside it.

```css
h2 {
    clear: both;     /* left, right, or both */
}
```

Use `clear: both` when a heading or table is squeezed beside a floated image.

### Position (know it for the multiple choice)

```css
.box { position: static; }    /* default: normal flow */
.box { position: relative; top: 10px; }  /* moved from where it would be */
.box { position: absolute; top: 0; right: 0; }  /* placed inside the nearest positioned parent */
.box { position: fixed; bottom: 0; }     /* stays put when the page scrolls */
.box { position: sticky; top: 0; }       /* scrolls, then sticks at the top */
```

---

## 22. Centering

Different things are centered in different ways. This is one of the most-tested skills.

| To center... | Use |
|---|---|
| Text or inline items (links, words) inside a box | `text-align: center;` on the box |
| A block box that has a width (like a wrapper) | `margin: 0 auto;` |
| An image | `display: block;` plus `margin-left: auto; margin-right: auto;` |
| Items in a row (flexbox) | `display: flex; justify-content: center;` on the parent |

```css
/* center the whole page */
#wrapper {
    width: 900px;
    margin: 0 auto;
}

/* center a heading's text */
h1 {
    text-align: center;
}

/* center an image */
#logo {
    display: block;
    margin-left: auto;
    margin-right: auto;
}

/* center nav links */
nav {
    text-align: center;
}
```

**Why `margin: 0 auto` needs a width:** auto margins split the leftover space evenly on both sides. A block with no width already fills the whole line, so there is no leftover space to split.

---

## 23. Flexbox

Flexbox lines up items in a **row** or a **column**. It is the modern way to build navigation bars and side-by-side sections without floats.

**How it works:** Put `display: flex;` on the **parent** (the container). Its direct children become **flex items** and line up.

```html
<nav>
    <a href="index.html">Home</a>
    <a href="#prices">Prices</a>
    <a href="#rules">Trail Rules</a>
    <a href="contact.html">Contact</a>
</nav>
```

```css
nav {
    display: flex;
    justify-content: center;   /* center the links in the row */
    gap: 30px;                 /* 30px between each link */
    background-color: #1B5E20;
    padding: 10px;
}

nav a {
    color: #FFFFFF;
    text-decoration: none;
}
```

### Properties for the container (parent)

| Property | Values | What it does |
|---|---|---|
| `display` | `flex` | Turns on flexbox |
| `flex-direction` | `row` (default), `column`, `row-reverse`, `column-reverse` | Which way the items line up |
| `justify-content` | `flex-start`, `center`, `flex-end`, `space-between`, `space-around`, `space-evenly` | Spreads items along the **main** direction (left to right in a row) |
| `align-items` | `stretch` (default), `flex-start`, `center`, `flex-end` | Lines items up on the **cross** direction (top to bottom in a row) |
| `flex-wrap` | `nowrap` (default), `wrap` | Lets items move to a new line when they run out of room |
| `gap` | `20px` | Space between items |

**justify-content values (in a row):**

```text
flex-start:     [A][B][C]
center:                 [A][B][C]
flex-end:                         [A][B][C]
space-between:  [A]             [B]             [C]
space-around:     [A]         [B]         [C]
space-evenly:       [A]       [B]       [C]
```

### Properties for the items (children)

```css
.item {
    flex: 1;          /* items share the extra space equally */
}

.sidebar {
    flex: 0 0 250px;  /* do not grow, do not shrink, start at 250px */
}
```

### Two columns with flexbox

```html
<div class="row">
    <section class="col">Left column</section>
    <section class="col">Right column</section>
</div>
```

```css
.row {
    display: flex;
    gap: 20px;
}

.col {
    flex: 1;
}
```

### Grid (know the basics for the certification exam)

CSS Grid lays out rows **and** columns at the same time.

```css
.gallery {
    display: grid;
    grid-template-columns: 1fr 1fr 1fr;   /* three equal columns */
    gap: 10px;
}
```

`fr` means "fraction of the free space." Flexbox is for one direction (a row **or** a column). Grid is for two directions (rows **and** columns).

---

## 24. Responsive Design

A **responsive** page changes its layout to fit the screen: phone, tablet, or computer. It takes three things.

### 1. The viewport meta tag

```html
<meta name="viewport" content="width=device-width, initial-scale=1.0">
```

Without it, phones zoom out and show a tiny desktop page.

### 2. Flexible sizes

```css
img {
    max-width: 100%;   /* images shrink to fit */
    height: auto;      /* keep the shape */
}

#wrapper {
    width: 900px;
    max-width: 100%;   /* never wider than the screen */
}
```

Relative units (`%`, `em`, `rem`) also help the page fit any screen.

### 3. Media queries

A **media query** applies CSS only when a condition is true, such as "the screen is 600px wide or less."

```css
/* normal styles first */
nav {
    display: flex;
    justify-content: center;
}

/* these rules only apply on screens 600px wide or less */
@media (max-width: 600px) {
    #wrapper {
        width: auto;
        margin: 0;
    }

    nav {
        flex-direction: column;    /* stack the links */
        align-items: center;
    }

    #trailPic {
        float: none;
        display: block;
        margin: 0 auto;
    }

    table {
        width: 100%;
    }
}
```

- `max-width: 600px` = 600px **or smaller**.
- `min-width: 601px` = 601px **or larger**.
- Media queries go at the **bottom** of the style sheet so they override the normal rules.
- Watch the braces: the media query has its own `{ }` around all the rules inside it.

**Testing in the browser:** drag the browser window narrow and watch the layout change.

**Responsive typography:** use `em` or `rem` for font sizes, or make the text smaller inside a media query:

```css
@media (max-width: 600px) {
    h1 {
        font-size: 18pt;
    }
}
```

**Print styles:**

```css
@media print {
    nav { display: none; }   /* hide the menu when printing */
}
```

---

## 25. Accessibility

**Accessibility** means people with disabilities can use the page, including people who are blind (screen readers), have low vision, are color blind, or cannot use a mouse.

- **ADA** (Americans with Disabilities Act) is the U.S. law.
- **WCAG** (Web Content Accessibility Guidelines) are the rules web developers follow, published by the **W3C**.

### WCAG's four principles (POUR)

| Principle | Means | Examples |
|---|---|---|
| **P**erceivable | Users can see or hear the content | Alt text, captions, good contrast |
| **O**perable | Users can use it with a mouse or keyboard | Links work with the Tab key, no flashing content |
| **U**nderstandable | Content and controls are clear | Clear link text, labeled form fields, `lang` set |
| **R**obust | Works in browsers and screen readers | Valid HTML, semantic tags |

### Checklist for your build

- [ ] `<html lang="en">`
- [ ] Every `<img>` has `alt` text
- [ ] One `<h1>`, and headings do not skip levels
- [ ] Semantic tags: `header`, `nav`, `main`, `footer`
- [ ] Data tables have `<caption>`, `<th>`, and `scope`
- [ ] Every form input has a `<label>`
- [ ] Link text describes where the link goes (no "click here")
- [ ] Text has strong **contrast** with its background (dark on light or light on dark). WCAG asks for a contrast ratio of at least **4.5 to 1** for normal text.
- [ ] Color is not the only way information is shown (for example, a required field also says "required")

---

## 26. Common BPA Patterns

These show up on test after test.

### Wrapper or container

```html
<body>
    <div id="wrapper">
        <!-- all content -->
    </div>
</body>
```

```css
body {
    background-color: #FFC0CB;
    margin: 0 auto;
    width: 1000px;
}

#wrapper {
    width: 1000px;
    padding: 5px;
    background-color: #FFFFFF;
}
```

The test tells you whether to call it `wrapper` or `container`, and what width, margin, padding, and border to use.

### Styled horizontal rule

```css
/* a thick colored bar */
hr {
    height: 12px;
    background-color: #FF69B4;
    border: none;
}

/* a thin colored line */
hr {
    border: 1px solid #800000;
}
```

### Image alignment with IDs or classes

```css
#cp1 {
    float: left;
    width: 210px;
    height: 210px;
    margin: 0 0 0 15px;
}

#cp2 {
    float: right;
    width: 210px;
    height: 210px;
    margin: 0 0 0 15px;
}

.alignLeft {
    float: left;
    padding: 15px;
}

.alignRight {
    float: right;
    padding: 15px;
}
```

### Colored words inside a sentence

```html
<li>Setup and display service included <span class="green">(upon request)</span></li>
```

```css
.green {
    color: #090;
}
```

### A class for a whole paragraph or list

```html
<p class="tagline">Discover your Passion. Change the World</p>
<ul class="subjects"> ... </ul>
```

```css
.tagline {
    color: red;
    font-size: 14pt;
    text-align: center;
}
```

### Copyright footer

```html
<footer>
    <p>&copy; 2027 Company Name. All rights reserved.</p>
</footer>
```

---

## 27. Complete Example Page

This page uses most of the skills above: the wrapper, a flexbox nav, a floated image, a data table, lists, and a media query.

**index.html**

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>12345 - HTML and CSS Coding</title>
    <link rel="stylesheet" href="styles.css">
    <!-- Home page for Lakeside Cafe -->
</head>
<body>
    <div id="wrapper">

        <header>
            <h1>Lakeside Cafe</h1>
            <p class="slogan">Fresh Food by the Water</p>
            <nav>
                <a href="index.html">Home</a>
                <a href="#menu">Menu</a>
                <a href="#hours">Hours</a>
            </nav>
        </header>

        <hr>

        <main>
            <h2>ABOUT US</h2>
            <img src="cafe.jpg" alt="Outdoor tables next to the lake" id="cafePic">
            <p>Lakeside Cafe serves breakfast and lunch every day of the week.</p>

            <h2 id="menu">MENU</h2>
            <table>
                <caption>Lunch Prices</caption>
                <thead>
                    <tr>
                        <th scope="col">Item</th>
                        <th scope="col">Price</th>
                    </tr>
                </thead>
                <tbody>
                    <tr>
                        <th scope="row">Turkey Club</th>
                        <td>$9</td>
                    </tr>
                    <tr>
                        <th scope="row">Garden Salad</th>
                        <td>$7</td>
                    </tr>
                </tbody>
            </table>

            <h2 id="hours">HOURS</h2>
            <ul>
                <li>Monday to Friday: 7 a.m. to 3 p.m.</li>
                <li>Saturday and Sunday: 8 a.m. to 2 p.m. <span class="note">(patio open)</span></li>
            </ul>

            <p><a href="mailto:hello@lakesidecafe.com">Email us about catering</a></p>
        </main>

        <hr>

        <footer>
            <p>&copy; 2027 Lakeside Cafe. All rights reserved.</p>
        </footer>

    </div>
</body>
</html>
```

**styles.css**

```css
/* Styles for Lakeside Cafe */

/* ===== Page ===== */
body {
    background-color: #E3F2FD;
    color: #333333;
    font-family: "Times New Roman", Times, serif;
    font-size: 12pt;
    margin: 0;
}

#wrapper {
    width: 900px;
    margin: 20px auto;
    padding: 20px;
    background-color: #FFFFFF;
}

/* ===== Header ===== */
h1 {
    font-family: Verdana, Arial, sans-serif;
    color: #0D47A1;
    text-align: center;
}

.slogan {
    text-align: center;
    font-style: italic;
}

nav {
    display: flex;
    justify-content: center;
    gap: 25px;
}

nav a {
    color: #0D47A1;
    font-weight: bold;
}

nav a:hover {
    color: #E65100;
}

hr {
    height: 4px;
    background-color: #0D47A1;
    border: none;
}

/* ===== Main ===== */
h2 {
    color: #0D47A1;
    clear: both;
}

#cafePic {
    float: right;
    width: 250px;
    margin: 0 0 10px 15px;
}

table {
    border-collapse: collapse;
}

th, td {
    border: 1px solid #333333;
    padding: 8px;
}

.note {
    color: #009900;
}

/* ===== Footer ===== */
footer {
    text-align: center;
    font-size: 10pt;
}

/* ===== Small screens ===== */
@media (max-width: 600px) {
    #wrapper {
        width: auto;
        margin: 0;
    }

    nav {
        flex-direction: column;
        align-items: center;
    }

    #cafePic {
        float: none;
        display: block;
        margin: 0 auto;
    }
}
```

---

## 28. Web Concepts for the Multiple Choice

### History and standards

| Fact | Answer |
|---|---|
| Who created HTML | **Tim Berners-Lee**, around **1990** |
| Group that sets web standards (HTML, CSS, WCAG) | **W3C** — World Wide Web Consortium |
| Current HTML version | **HTML5** |
| Current CSS version | **CSS3** (CSS is now updated in separate modules) |
| HTML file extensions | `.html` or `.htm` |
| CSS file extension | `.css` |
| What HTML does | Structure and content |
| What CSS does | Style and layout |
| What JavaScript does | Behavior and interaction |

**Valid HTML:** follows the W3C rules: correct DOCTYPE, closed tags, proper nesting, quoted attributes, unique IDs. The W3C Markup Validation Service (validator.w3.org) checks pages.

### Protocols and URLs

| Protocol | Full name | Use |
|---|---|---|
| **HTTP** | HyperText Transfer Protocol | Sends web pages from server to browser |
| **HTTPS** | HTTP Secure | Encrypted HTTP. Use for logins, payments, private data. Look for `https://` and the lock icon. |
| **FTP** | File Transfer Protocol | Uploads files to a web server |
| **TCP/IP** | Transmission Control Protocol / Internet Protocol | The basic rules the internet uses to send data |

**Parts of a URL:**

```text
https://www.example.com/products/bikes.html?color=red#prices
  |         |               |                  |         |
protocol  domain          path              query   fragment (spot on the page)
```

- A space in a URL is written as `%20`.
- `?` starts a query, `&` separates query values, `#` starts a fragment.
- Avoid spaces and special characters in file names. Use lowercase and hyphens: `trail-map.html`.

### Image formats

| Format | Best for | Transparency | Notes |
|---|---|---|---|
| **JPG / JPEG** | Photographs | No | Smaller files, loses some quality (lossy) |
| **PNG** | Logos, graphics, screenshots | **Yes, including partly see-through (alpha channel)** | No quality loss (lossless) |
| **GIF** | Simple animations | On/off only | Only 256 colors |
| **SVG** | Logos and icons | Yes | Vector: sharp at any size; it is really code |
| **WebP** | Modern websites | Yes | Smaller than JPG and PNG |

**Not for web pages:** PSD (Photoshop), AI (Illustrator), EPS and TIFF (print), PDF (document).

**Optimized images:** use the right format, make the file no bigger than it will be displayed, and compress it. Smaller files load faster, which helps users and search ranking.

### Website structures

| Structure | Best for | Picture |
|---|---|---|
| **Linear** | Step-by-step guides, tutorials, checkout | Page 1 → Page 2 → Page 3 |
| **Hierarchical** | Most websites, topics with sub-topics | Home at the top, branches below |
| **Web (network)** | Many pages that all link to each other | Every page links to many others |
| **Hub (star)** | A home page with separate sections that return to it | Home in the middle |

### Other terms

| Term | Meaning |
|---|---|
| **SEO** | Search Engine Optimization. Helping search engines find and rank a page: good titles, headings, meta description, alt text, fast loading. |
| **Cross-browser compatibility** | The page works the same in Chrome, Edge, Firefox, and Safari. Test in more than one browser. |
| **Progressive enhancement** | Build a basic version that works everywhere, then add extra features for newer browsers. |
| **Graceful degradation** | Build the full version, then make sure it still works (with less) in older browsers. |
| **Responsive design** | Layout adjusts to the screen size. |
| **Mobile-first** | Write styles for phones first, then use `min-width` media queries for bigger screens. |
| **Semantic HTML** | Tags that describe their content (`nav`, `main`, `footer`). |
| **WYSIWYG** | "What You See Is What You Get." Editors like Dreamweaver. **Not allowed** at this event. |
| **Web server** | The computer that stores and sends web pages. |
| **Domain name** | The name of a website, like `bpa.org`. |
| **Hosting** | Paying for space on a web server. |

---

## 29. Common Mistakes

| Mistake | Fix |
|---|---|
| File saved as `index.html.txt` | Save As > **All Files** > type `index.html` |
| CSS not working | Check the `<link>` file name, the folder, and every `{ }` pair |
| Used a `style` attribute or `<style>` tag | Move all CSS to the external file |
| Attributes on `<body>` | Remove them. Style the body in CSS. |
| Used a table to lay out the page | Use a wrapper, floats, or flexbox instead |
| Missing `alt` text | Add `alt` to every image |
| `color = #000;` or `color #000;` | CSS uses a colon: `color: #000;` |
| Forgot the semicolon | End every declaration with `;` |
| `20 px` | No space: `20px` |
| `#FFF000` typed when the test said `#FFF` | Type the color exactly as given |
| Font names with spaces not in quotes | `"Times New Roman"` |
| Border does not show | Add a style: `border: 1px solid #000;` |
| `margin: 0 auto;` does not center | The element needs a width (and images need `display: block;`) |
| Heading or table squeezed next to a floated image | Add `clear: both;` |
| Misspelled text | Proofread. Rubrics take points off for each typing mistake. |
| Forgot `#` in an id selector or `.` in a class selector | `#wrapper`, `.note` |
| Id used twice | Each id only once per page. Use a class for repeats. |
| Media query rules ignored | Put the media query at the bottom of the CSS and check its braces |

---

## 30. Final Checklist

Go through this list in the last 5 minutes.

**HTML**

- [ ] `<!DOCTYPE html>` on line 1
- [ ] `<html lang="en">`
- [ ] `<meta charset="UTF-8">` and the viewport meta tag
- [ ] `<title>` in the exact format the test gives
- [ ] `<link rel="stylesheet" href="styles.css">`
- [ ] Any required HTML comment
- [ ] `<body>` has no attributes
- [ ] Wrapper div holds everything
- [ ] All images have `src` and `alt`, and the right IDs or classes
- [ ] All text typed and spelled exactly as given
- [ ] Every tag that opens also closes, in the right order
- [ ] No tables used for layout

**CSS**

- [ ] All styles in the external CSS file
- [ ] Any required CSS comment at the top
- [ ] Every color, font, size, margin, and padding matches the test
- [ ] Every rule has `{ }`, `:` after each property, `;` after each value

**Final look**

- [ ] Save both files and refresh the browser
- [ ] Compare the page to the screen capture, top to bottom
- [ ] Make the window narrow to check any media query
- [ ] Print or upload the HTML, the CSS, and a screen capture as the test directs
- [ ] Your contestant ID (not your name) is on everything
