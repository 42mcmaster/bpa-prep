# 360 HTML and CSS Coding: Practice Test 01

## Riverside Bike Rentals

This practice test is set up like the real BPA 360 HTML and CSS Coding event. The real event has two parts:

| Part | What you do | Points |
|---|---|---|
| Part 1: Multiple Choice | 25 questions, 10 points each | 250 |
| Part 2: Application | Build a web page in Notepad that matches a screen capture | 350 |
| **Total** | | **600** |

**Time limit:** 90 minutes for both parts together. Try to finish the multiple choice in about 20 minutes so you have about 70 minutes for the build.

**What you may use:** Notepad, a web browser, and your printed reference guide. No VS Code, no Notepad++, no AI, no internet searching.

---

## Table of Contents

- [Before You Start](#before-you-start)
- [Part 1: Multiple Choice](#part-1-multiple-choice)
- [Part 2: Application](#part-2-application)
  - [Overall Specifications](#1-overall-specifications)
  - [Head Section](#2-head-section)
  - [Style Specifications](#3-style-specifications)
  - [Page Content](#4-page-content)
  - [Screen Capture](#screen-capture)
- [Application Rubric](#application-rubric)
- [How to Turn It In](#how-to-turn-it-in)

---

## Before You Start

1. Make a folder on your desktop named `practice01`.
2. Copy `logo.png` and `trail.png` from this folder into your `practice01` folder.
3. Open **Notepad** (not Notepad++).
4. Set a timer for 90 minutes.

**Saving in Notepad:** In the Save As window, change **Save as type** to **All Files (\*.\*)** and set **Encoding** to **UTF-8**. If you skip this, your file will be saved as `index.html.txt` and it will not open as a web page.

---

## Part 1: Multiple Choice

Write your answers on a sheet of paper (1 through 25). Your teacher has the answer key.

**1.** Which line must be the very first line of an HTML5 document?

- A. `<html>`
- B. `<!DOCTYPE html>`
- C. `<head>`
- D. `<meta charset="UTF-8">`

**2.** Where should the `<link>` tag for an external style sheet go?

- A. At the end of the `<body>`
- B. Inside a `<div>`
- C. Right after `</html>`
- D. Inside the `<head>`

**3.** Which CSS rule turns on flexbox for a nav bar?

- A. `nav { flex: on; }`
- B. `nav { display: flexbox; }`
- C. `nav { display: flex; }`
- D. `nav { layout: flex; }`

**4.** In a flex container, which property spreads items out along the main direction (left to right by default)?

- A. `justify-content`
- B. `align-text`
- C. `text-align`
- D. `float`

**5.** Which property adds space **between** flex items without adding margins to each item?

- A. `spacing`
- B. `padding`
- C. `border-spacing`
- D. `gap`

**6.** What does this rule do?

```css
@media (max-width: 600px) {
    nav { flex-direction: column; }
}
```

- A. Hides the nav on screens wider than 600 pixels
- B. Stacks the nav links on top of each other when the screen is 600 pixels wide or less
- C. Makes the nav 600 pixels wide
- D. Prints the nav in one column

**7.** Which tag tells a phone to display the page at the device's real width instead of zooming out?

- A. `<meta name="viewport" content="width=device-width, initial-scale=1.0">`
- B. `<meta charset="UTF-8">`
- C. `<link rel="mobile">`
- D. `<meta name="phone" content="yes">`

**8.** Which element gives a data table a title that screen readers will read?

- A. `<title>`
- B. `<th>`
- C. `<caption>`
- D. `<thead>`

**9.** What does `scope="col"` on a `<th>` tell a screen reader?

- A. The header labels every cell in its column
- B. The cell is hidden
- C. The column is sorted
- D. The cell spans two columns

**10.** Which CSS rule makes table cell borders share one line instead of showing double lines?

- A. `border-collapse: collapse;`
- B. `border-style: single;`
- C. `border: none;`
- D. `table-layout: fixed;`

**11.** Why should tables **not** be used to lay out a whole page?

- A. Tables are only for data, and screen readers read layout tables in a confusing order
- B. Browsers cannot display tables
- C. Tables cannot hold images
- D. Tables are not part of HTML5

**12.** Which attribute is required on an image so that people using screen readers know what it shows?

- A. `src`
- B. `title`
- C. `alt`
- D. `id`

**13.** Which link jumps to `<h2 id="rules">` on the same page?

- A. `<a href="rules">`
- B. `<a href=".rules">`
- C. `<a href="#rules">`
- D. `<a href="rules.html">`

**14.** Which link opens the user's email program with a new message?

- A. `<a href="email:rent@riversidebikes.com">`
- B. `<a href="mailto:rent@riversidebikes.com">`
- C. `<a mail="rent@riversidebikes.com">`
- D. `<a href="send:rent@riversidebikes.com">`

**15.** Which CSS rule changes a nav link's color only while the mouse is over it?

- A. `nav a:visited`
- B. `nav a:active`
- C. `nav a:hover`
- D. `nav a:link`

**16.** `margin: 10px 20px 30px 40px;` sets the margins in which order?

- A. Top, right, bottom, left
- B. Left, right, top, bottom
- C. Top, bottom, left, right
- D. Right, left, top, bottom

**17.** Which rule centers a block element that has a set width?

- A. `text-align: center;`
- B. `align: middle;`
- C. `float: center;`
- D. `margin: 0 auto;`

**18.** Which is the space **inside** an element's border?

- A. Margin
- B. Padding
- C. Outline
- D. Gap

**19.** Which has the highest priority when two styles conflict?

- A. External style sheet
- B. Internal `<style>` tag
- C. Browser default
- D. Inline `style` attribute

**20.** Which HTML5 element is meant to hold the main navigation links?

- A. `<navigation>`
- B. `<links>`
- C. `<menu>`
- D. `<nav>`

**21.** What does `&copy;` display on a web page?

- A. ©
- B. ®
- C. ™
- D. &

**22.** Hexadecimal color codes like `#1B5E20` use which number system?

- A. Base 2
- B. Base 8
- C. Base 10
- D. Base 16

**23.** Which image format supports see-through (transparent) areas and is a good choice for logos?

- A. JPG
- B. PNG
- C. PSD
- D. TIFF

**24.** WCAG guidelines say text must have enough **contrast** with its background. Which pair is hardest to read?

- A. Black text on white
- B. Dark green text on white
- C. Light yellow text on white
- D. White text on dark green

**25.** Building a page that works in every browser first, and then adding extra features for newer browsers, is called:

- A. Graceful failure
- B. Cross-linking
- C. Responsive debugging
- D. Progressive enhancement

---

## Part 2: Application

During this part you may only use **Notepad**. Using any other editor will disqualify you at the real event.

Your task is to rebuild the web page shown in the [screen capture](#screen-capture) using HTML5 and CSS and the specifications below. Name your files `index.html` and `styles.css`.

### 1. Overall Specifications

1. The document must be valid HTML5.
2. All styling must be in the external style sheet `styles.css`. No inline `style` attributes and no `<style>` tags.
3. Do not use tables for layout. A table is allowed **only** for the price data in step 4.
4. Indent your code so it is easy to read, and add CSS comments to label each section of your style sheet.

### 2. Head Section

1. Set the language of the page to English.
2. Add a meta tag for the UTF-8 character set.
3. Add the viewport meta tag: `width=device-width, initial-scale=1.0`
4. Title: **Your Contestant Number - HTML and CSS Coding** (use `12345` for practice)
5. Link to the external style sheet `styles.css`.
6. Before the closing `</head>` tag, add this HTML comment: **Home page for Riverside Bike Rentals**

### 3. Style Specifications

At the top of `styles.css`, add the comment: **Styles for Riverside Bike Rentals**

**Body**

- Background color: `#E8F5E9`
- Text color: `#263238`
- Font: Georgia, with a fallback of "Times New Roman", then serif
- Font size: 12pt
- Margin: 0

**Wrapper** (ID `wrapper`)

- Width: 900px
- Margin: 20px on the top and bottom, centered left and right
- Padding: 20px
- Background color: `#FFFFFF`
- Border: 4px solid `#1B5E20`

**Logo** (ID `logo`)

- Width: 400px, with a max-width of 100%
- Display as a block and center it with auto left and right margins

**Heading 1**

- Font: Verdana, with a fallback of Arial, then sans-serif
- Font size: 24pt
- Color: `#1B5E20`
- Centered
- Margin: 5px top and bottom, 0 left and right

**Slogan** (class `slogan`)

- Color: `#F57C00`
- Italic
- Centered

**Navigation bar** (use the `nav` element)

- Use flexbox to place the links in a row
- Center the links in the row
- Gap between links: 30px
- Background color: `#1B5E20`
- Padding: 10px

**Navigation links**

- Color: `#FFFFFF`, no underline
- Font: Verdana, with a fallback of Arial, then sans-serif
- Bold
- When the mouse is over a link: color `#F57C00` and underlined

**Horizontal rules**

- Height: 6px
- Background color: `#F57C00`
- No border

**Heading 2**

- Font: Verdana, with a fallback of Arial, then sans-serif
- Font size: 16pt
- Color: `#1B5E20`
- Bottom border: 2px solid `#1B5E20`

**Trail picture** (ID `trailPic`)

- Float to the right
- Width: 250px
- Margin: 0 top, 0 right, 10px bottom, 15px left

**Prices heading** (ID `prices`)

- Clear both floats, so the heading starts below the trail picture

**Price table**

- Borders collapse into single lines
- Width: 60%
- Caption: bold, 5px padding
- All header and data cells: 1px solid `#263238` border, 8px padding, centered text
- Column header cells (the ones in `<thead>`): background `#1B5E20`, text `#FFFFFF`

**"(upon request)" text** (class `note`)

- Color: `#009900`

**Numbered list**

- Left margin: 40px

**Email paragraph** (class `contact`)

- Bold

**Footer**

- Centered
- Font size: 10pt

**Small screens:** add a media query for screens **600px wide or less** that does all of the following:

- Wrapper: width `auto`, margin 0
- Navigation bar: stack the links in a column, centered
- Trail picture: no float, display as a block, centered with `margin: 0 auto`
- Price table: width 100%

### 4. Page Content

Put **everything** inside the wrapper `div`. Type all text exactly as shown. Spelling counts.

1. **Header** (use the `header` element)
   1. The logo image `logo.png` with the ID `logo` and the alt text **Riverside Bike Rentals logo**
   2. Heading 1: **Riverside Bike Rentals**
   3. A paragraph with the class `slogan`: **Ride the Trail. Rent the Best.**
   4. A navigation bar with four links:

      | Link text | Goes to |
      |---|---|
      | Home | `index.html` |
      | Prices | the Prices heading on this page (`#prices`) |
      | Trail Rules | the Trail Rules heading on this page (`#rules`) |
      | Contact | `contact.html` |

2. A horizontal rule after the header.
3. **Main content** (use the `main` element)
   1. Heading 2: **ABOUT US**
   2. The image `trail.png` with the ID `trailPic` and the alt text **Bike parked on a dirt trail**
   3. Paragraph:
      > Riverside Bike Rentals has served riders along the Medina River Trail since 2012. We rent comfort bikes, mountain bikes, and electric bikes by the hour or by the day. Every bike is checked by our mechanics before it leaves the shop, and every rental includes a free helmet and a trail map.
   4. Heading 2 with the ID `prices`: **PRICES**
   5. A data table with the caption **Rental Prices**. Put the header row in `<thead>` and the other rows in `<tbody>`. Use `scope="col"` on the column headers and `scope="row"` on the bike type cells.

      | Bike Type | Per Hour | Full Day |
      |---|---|---|
      | Comfort Bike | $8 | $35 |
      | Mountain Bike | $12 | $50 |
      | Electric Bike | $18 | $75 |

   6. Heading 2: **WHAT IS INCLUDED**
   7. A bulleted list:
      - Helmet and bike lock
      - Printed trail map
      - Water bottle holder
      - Child seat **(upon request)** — put "(upon request)" in a `span` with the class `note`
   8. Heading 2 with the ID `rules`: **TRAIL RULES**
   9. A numbered list:
      1. Wear your helmet at all times.
      2. Stay on marked trails.
      3. Yield to people walking.
      4. Return bikes by 7:00 p.m.
   10. A paragraph with the class `contact` that links the text **Email us to reserve a bike** to `rent@riversidebikes.com` as an email link.
4. A horizontal rule after the main content.
5. **Footer** (use the `footer` element) with one paragraph. Use the HTML entity for the copyright symbol:
   > © 2027 Riverside Bike Rentals. All rights reserved.

### Screen Capture

Your finished page should look like this in a normal browser window:

![Finished Riverside Bike Rentals page at full width](screen_capture.png)

To test your media query, make the browser window very narrow. It should look like this:

![Finished page on a narrow screen](screen_capture_phone.png)

---

## Application Rubric

### HTML (180 points)

| Item | Points |
|---|---:|
| Correct HTML5 DOCTYPE | 5 |
| `lang="en"` on the `html` tag | 5 |
| Meta tag for UTF-8 | 5 |
| Viewport meta tag | 5 |
| Title with contestant number in the correct format | 10 |
| `<link>` to the external style sheet | 10 |
| HTML comment in the head | 5 |
| `<body>` tag has no attributes | 5 |
| Wrapper `div` holds all content | 10 |
| `header` element with logo image, correct alt text and ID | 10 |
| Heading 1 and slogan paragraph with class | 10 |
| `nav` element with four links to the correct places | 10 |
| Two horizontal rules in the correct places | 10 |
| Four Heading 2s with correct text in all caps | 5 |
| About Us paragraph typed with no mistakes (minus 5 per mistake) | 15 |
| Trail image with correct alt text and ID | 10 |
| Table with caption, `thead`, `tbody`, `scope` attributes, and all data | 20 |
| Bulleted list with the `note` span | 10 |
| Numbered list | 10 |
| Email link using `mailto:` | 5 |
| `footer` with `&copy;` and correct text | 5 |
| **HTML Total** | **180** |

### CSS (150 points)

| Item | Points |
|---|---:|
| Style sheet is external | 10 |
| Comment at the top of the style sheet | 5 |
| `body`: background color, text color, font stack, font size, margin | 20 |
| `#wrapper`: width, margin, padding, background color, border | 20 |
| `#logo`: width, max-width, block, auto margins | 10 |
| `h1`: font stack, size, color, centered, margin | 10 |
| `.slogan`: color, italic, centered | 5 |
| `nav`: `display: flex`, `justify-content: center`, `gap`, background, padding | 20 |
| `nav a` styles and `nav a:hover` | 10 |
| `hr`: height, background color, no border | 5 |
| `h2`: font stack, size, color, bottom border | 5 |
| `#trailPic` float, width, margin and `#prices` clear | 5 |
| Table: `border-collapse`, caption, cell borders and padding, header colors | 10 |
| `.note` color | 5 |
| Media query for 600px and less with all four changes | 10 |
| **CSS Total** | **150** |

### Quality (20 points)

| Item | Points |
|---|---:|
| Code is indented and the style sheet has section comments | 10 |
| Finished page matches the screen capture | 10 |
| **Quality Total** | **20** |

**Application Total: 350 points**

---

## How to Turn It In

1. Make a folder named `practice01` in your **bpaPrep** repo.
2. Put `index.html`, `styles.css`, `logo.png`, and `trail.png` in it.
3. Add a file named `mc_answers.txt` with your 25 multiple choice answers (one per line, like `1. B`).
4. Commit and push.

At the real regional event you will print your HTML, your CSS, and a screen capture of the page. At nationals you will upload the files instead. Follow whatever your test booklet says.
