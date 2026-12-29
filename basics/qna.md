# Web Development Basics — Learning Q&A (300 Questions)

Short, clear answers with **memory hooks** to help you understand fast and remember long-term.

---

## 1. HTML BASICS

**1. What is HTML?**
**HyperText Markup Language** — the standard language used to structure content on the web (headings, paragraphs, links, images).
*Hook:* HTML = the **skeleton** of a webpage.

**2. Is HTML a programming language? Why or why not?**
**No**, it is a **markup language**. It describes structure and content, not logic (no variables, loops, or conditionals).

**3. What is the difference between a tag, an element and an attribute?**
- **Tag:** The markup keyword in angle brackets (`<p>`, `</p>`).
- **Element:** Opening tag + content + closing tag (`<p>Hello</p>`).
- **Attribute:** Extra info inside the opening tag (`<a href="...">`).

**4. Explain the basic structure of an HTML document.**
```html
<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <title>Page</title>
  </head>
  <body>
    <!-- Visible content -->
  </body>
</html>
```

**5. What is `<!DOCTYPE html>` and why is it used?**
An instruction telling the browser to render the page in **HTML5 standards mode** (not legacy quirks mode).

**6. What happens if you omit the DOCTYPE?**
The browser enters **Quirks Mode**, emulating old 1990s browser bugs—causing broken layouts and inconsistent box-model rendering.

**7. What is the difference between `<head>` and `<body>`?**
- **`<head>`:** Metadata *about* the page (not visible on screen).
- **`<body>`:** Everything **visible** to the user.

**8. What goes inside the `<head>` tag?**
`<title>`, `<meta>` tags, `<link>` (CSS/favicons), `<script>` (or `defer` scripts), and `<style>`.

**9. What is the purpose of the `<title>` tag?**
Sets the browser tab name, bookmark title, and the clickable headline in search engine results.

**10. What are meta tags?**
`<meta>` tags provide machine-readable metadata about the HTML document (charset, viewport, SEO description, social previews).

**11. What does `<meta charset="UTF-8">` do?**
Tells the browser to decode text using **UTF-8**, which supports almost all characters and emojis worldwide.

**12. What does the viewport meta tag do?**
`<meta name="viewport" content="width=device-width, initial-scale=1.0">` tells mobile browsers to match the page width to the device screen instead of zooming out a desktop layout.

**13. What is the `lang` attribute and why does it matter?**
`<html lang="en">` declares the page language. Screen readers use it to pick the right pronunciation, and search engines/browsers use it for translation and SEO.

**14. What are void (self-closing) elements? Give examples.**
Elements that cannot have children or closing tags: `<img>`, `<br>`, `<hr>`, `<input>`, `<meta>`, `<link>`.

**15. What is the difference between block and inline elements?**
- **Block:** Starts on a new line, takes full available width (`<div>`, `<p>`, `<h1>`).
- **Inline:** Stays on the same line, takes only content width, ignores `width`/`height` (`<span>`, `<a>`, `<strong>`).

**16. What is the difference between `<div>` and `<span>`?**
Both are generic containers with no semantic meaning: `<div>` is **block-level** (for sections/layout), `<span>` is **inline** (for styling parts of text).

**17. What is the difference between `id` and `class`?**
- **`id`:** Unique identifier for **one** element on a page (`#header`).
- **`class`:** Reusable label for **many** elements (`.btn`).

**18. What are global attributes?**
Attributes that work on *any* HTML element: `id`, `class`, `style`, `title`, `hidden`, `tabindex`, `data-*`, `aria-*`.

**19. What are `data-*` attributes?**
Custom attributes for storing extra data on HTML elements (e.g., `data-user-id="42"`), readable in JS via `element.dataset.userId`.

**20. How do you write comments in HTML?**
`<!-- This is a comment -->` (ignored by the browser, visible in page source).

**21. What are HTML entities? When do you need them?**
Special codes for reserved or invisible characters: `&lt;` (`<`), `&gt;` (`>`), `&amp;` (`&`), `&nbsp;` (non-breaking space). Needed so the browser doesn't treat `<` as a tag.

**22. What is the difference between `<br>` and `<hr>`?**
- **`<br>`:** Line break inside text (like pressing Enter).
- **`<hr>`:** Thematic break / horizontal rule separating topics.

**23. What is the difference between HTML and XHTML?**
**HTML** is forgiving (browsers fix unclosed tags); **XHTML** is strict XML-based HTML (lowercase tags, all tags must close, attributes must be quoted).

**24. What is new in HTML5?**
Semantic tags (`<header>`, `<main>`, `<article>`), native `<audio>`/`<video>`, `<canvas>`/`<svg>`, new input types (`email`, `date`), and `localStorage`/`sessionStorage`.

**25. What is the correct way to nest elements?**
**First opened, last closed** (LIFO): `<p><strong>Text</strong></p>`, never `<p><strong>Text</p></strong>`.

---

## 2. SEMANTIC HTML

**26. What is semantic HTML?**
Using HTML tags that clearly describe the **meaning** of their content (`<nav>`, `<article>`, `<button>`) instead of generic `<div>`s.

**27. Why are semantic tags important?**
1. **Accessibility:** Screen readers navigate by landmarks.
2. **SEO:** Search engines understand page hierarchy.
3. **Readability:** Easier for developers to maintain.

**28. What is the difference between semantic and non-semantic elements?**
- **Semantic:** Describes its content (`<form>`, `<table>`, `<header>`).
- **Non-semantic:** Tells nothing about content (`<div>`, `<span>`).

**29. When do you use `<header>`?**
For introductory content—usually logo, site title, or search/nav at the top of a page or `<article>`.

**30. When do you use `<footer>`?**
For closing info at the bottom of a page or section—copyright, author info, related links.

**31. What is the `<nav>` element for?**
For **major navigation link blocks** (main menu, sidebar nav, breadcrumbs)—not every single link on the page.

**32. What is the `<main>` element? How many can be visible on a page?**
Wraps the **unique primary content** of the page (excluding header, nav, footer). Only **one** visible `<main>` per page.

**33. What is the difference between `<section>` and `<article>`?**
- **`<article>`:** Self-contained, reusable content that makes sense on its own (blog post, news card, comment).
- **`<section>`:** A thematic grouping of related content, usually with a heading (e.g., "Features" section on a landing page).

**34. When would you use `<div>` instead of `<section>`?**
When you only need a wrapper for **CSS styling or layout** (e.g., a flex container) with no thematic meaning.

**35. What is `<aside>` used for?**
Tangentially related content—sidebars, callout boxes, pull quotes, or ad widgets.

**36. What are `<figure>` and `<figcaption>`?**
`<figure>` wraps self-contained media (image, chart, code block) and `<figcaption>` provides its caption.

**37. When should you use `<strong>` and `<em>` over `<b>` and `<i>`?**
Use `<strong>` (important) and `<em>` (stressed emphasis) for **meaning** (screen readers change tone). Use `<b>`/`<i>` only for visual styling without extra importance.

**38. How should headings `<h1>` to `<h6>` be structured?**
In **logical hierarchical order** without skipping levels (`<h1>` → `<h2>` → `<h3>`), like a book outline.

**39. Can a page have multiple `<h1>` tags?**
Technically valid in HTML5, but **best practice is one `<h1>` per page** for clear accessibility and SEO hierarchy.

**40. What is the `<time>` element?**
Represents a machine-readable date/time: `<time datetime="2026-12-13">Dec 13</time>`.

**41. What is the difference between `<blockquote>` and `<q>`?**
- **`<blockquote>`:** Long, block-level quotation.
- **`<q>`:** Short, inline quotation (browser adds quotes automatically).

**42. What are `<details>` and `<summary>`?**
A native **accordion/toggle** widget without JavaScript: `<summary>` is the clickable heading, `<details>` holds the expandable content.

**43. What is the `<address>` element for?**
Contact information (email, phone, physical address) for the author or owner of the page/article.

**44. What is the difference between `<code>` and `<pre>`?**
- **`<code>`:** Inline code snippet (`let x = 1`).
- **`<pre>`:** Preformatted text that preserves spaces and line breaks. Wrap `<code>` inside `<pre>` for multi-line code blocks.

**45. What is the `<mark>` element?**
Highlights text for reference or search-result matching (like a yellow highlighter).

---

## 3. LINKS, IMAGES, LISTS, TABLES, MEDIA

**46. How do you create a hyperlink?**
`<a href="https://example.com">Visit</a>`.

**47. What is the difference between absolute and relative URLs?**
- **Absolute:** Full path including protocol & domain (`https://site.com/about.html`).
- **Relative:** Path relative to the current file (`/about.html` or `./img.png`).

**48. What does `target="_blank"` do?**
Opens the link in a **new browser tab** (or window).

**49. Why use `rel="noopener noreferrer"`?**
Security & privacy: `noopener` stops the new tab from accessing `window.opener` (preventing tabnabbing), and `noreferrer` hides the referring URL.

**50. How do you link to a section on the same page?**
Give the target an `id="pricing"` and link with `<a href="#pricing">Go to Pricing</a>`.

**51. How do you create email and phone links?**
- Email: `<a href="mailto:hi@site.com">Email</a>`
- Phone: `<a href="tel:+1234567890">Call</a>`

**52. What is the difference between `<a>` and `<link>`?**
- **`<a>`:** Clickable hyperlink in `<body>` for users.
- **`<link>`:** Connects external resources (CSS, favicon) in `<head>` for the browser.

**53. Why is the `alt` attribute important?**
Screen readers read it to visually impaired users, it shows if the image fails to load, and search engines use it for image SEO.

**54. When should `alt` be left empty?**
`alt=""` for **purely decorative** images (icons/backgrounds) so screen readers skip them cleanly. (Never omit `alt` completely.)

**55. What is the difference between `<img>` and CSS `background-image`?**
- **`<img>`:** Content image (indexed by SEO, has `alt`, accessible).
- **`background-image`:** Decorative styling only (not read by screen readers).

**56. Why set `width` and `height` on images?**
So the browser reserves the exact space before the image downloads, preventing **Cumulative Layout Shift (CLS)** (page jumping).

**57. What are `srcset` and `sizes`?**
Responsive image attributes that let the browser pick the best-sized image file for the user's screen width and pixel density (saving bandwidth).

**58. What is the `<picture>` element?**
A wrapper around multiple `<source>` tags and a fallback `<img>` for **art direction** (different crops per screen) or modern format fallbacks (WebP/AVIF → JPEG).

**59. What does `loading="lazy"` do?**
Delays downloading off-screen images until the user scrolls near them, speeding up initial page load.

**60. Compare JPEG, PNG, SVG and WebP.**
- **JPEG:** Lossy, small size—best for **photos**.
- **PNG:** Lossless, supports transparency—good for **screenshots/graphics**.
- **SVG:** Vector (math-based), scales infinitely—best for **logos & icons**.
- **WebP:** Modern format, smaller than JPEG/PNG with transparency—best overall for **web photos**.

**61. What are the types of lists in HTML?**
1. `<ul>`: Unordered (bullets).
2. `<ol>`: Ordered (numbers/letters).
3. `<dl>`: Description list (term + definition).

**62. What is a description list?**
`<dl>` pairs terms (`<dt>`) with descriptions (`<dd>`), ideal for glossaries or key-value metadata.

**63. How do you nest lists?**
Place the inner `<ul>` or `<ol>` **inside** a parent `<li>` element (never directly inside `<ul>`).

**64. What are the main table tags?**
`<table>`, `<tr>` (row), `<th>` (header cell), `<td>` (data cell).

**65. What is the difference between `<th>` and `<td>`?**
`<th>` is a **header cell** (bold, centered, announces column/row meaning to screen readers); `<td>` is a **regular data cell**.

**66. What are `colspan` and `rowspan`?**
Attributes on `<th>`/`<td>` to merge cells horizontally (`colspan="2"`) or vertically (`rowspan="2"`).

**67. What are `<thead>`, `<tbody>` and `<tfoot>`?**
Semantic table sections grouping the header, main data rows, and summary/footer rows (helpful for styling, scrolling, and printing).

**68. Why should tables not be used for page layout?**
Tables are rigid, slow to render, hard to make responsive, and confuse screen readers expecting tabular data. Use Flexbox/Grid instead.

**69. How do you embed audio and video?**
Use `<audio controls src="...">` and `<video controls width="600" src="...">` (or `<source>` children for multiple formats).

**70. What is an `<iframe>`?**
An **Inline Frame** that embeds another HTML page (like a YouTube video or Google Map) inside the current page.

---

## 4. HTML FORMS

**71. What is the purpose of the `<form>` tag?**
Collects user input and sends it to a server (or JavaScript handler) for processing.

**72. What do the `action` and `method` attributes do?**
- **`action`:** The URL where form data is sent.
- **`method`:** The HTTP method used (`GET` or `POST`).

**73. What is the difference between `GET` and `POST` in forms?**
- **`GET`:** Appends data to the URL (`?q=js`); bookmarkable, size-limited, **never for passwords**. Good for search.
- **`POST`:** Sends data in the HTTP request body; not visible in URL, no size limit. Good for login/uploads.

**74. Name the common input types in HTML5.**
`text`, `password`, `email`, `number`, `tel`, `url`, `date`, `checkbox`, `radio`, `file`, `range`, `color`, `search`, `hidden`, `submit`.

**75. Why is `<label>` important?**
1. Screen readers announce what the input is for.
2. Clicking the `<label>` focuses/toggles the input (bigger click target).

**76. How do you connect a label to an input?**
Match `for` on `<label>` with `id` on `<input>`: `<label for="email">Email</label><input id="email">`, or wrap the input inside `<label>`.

**77. What is the `name` attribute used for?**
Acts as the **key** when form data is submitted (`name=value`). Without `name`, the input's value isn't sent!

**78. What is the difference between `id` and `name` in forms?**
- **`id`:** Identifies the element in the DOM (for `<label for>`, CSS, JS).
- **`name`:** Identifies the data field sent to the server (and groups radio buttons).

**79. What is the difference between `placeholder` and `value`?**
- **`placeholder`:** Temporary hint text that disappears when typing (not submitted).
- **`value`:** The actual data inside the input (submitted with the form).

**80. How do radio buttons differ from checkboxes?**
- **Radio:** Single choice from mutually exclusive options.
- **Checkbox:** Multiple independent choices (or a single on/off toggle).

**81. How do you group radio buttons?**
Give all radio buttons in the group the **exact same `name` attribute**.

**82. What are `<select>` and `<option>`?**
`<select>` creates a dropdown menu, and each `<option>` defines a selectable choice inside it.

**83. When do you use `<textarea>`?**
For **multi-line** text input (comments, bios, messages), unlike single-line `<input type="text">`.

**84. What are `<fieldset>` and `<legend>`?**
`<fieldset>` groups related form controls together; `<legend>` provides a caption for that group (great for accessibility).

**85. What is the difference between `disabled` and `readonly`?**
- **`disabled`:** Cannot be edited, focused, or **submitted** with the form (grayed out).
- **`readonly`:** Cannot be edited, but **can** be focused and **is submitted** with the form.

**86. What does the `required` attribute do?**
Prevents form submission until the field is filled in, triggering browser validation.

**87. How does built-in HTML validation work?**
Attributes like `required`, `type="email"`, `min`/`max`, `minlength`/`maxlength`, and `pattern` let the browser validate inputs automatically before submit.

**88. What is the `pattern` attribute?**
Validates an input's value against a **Regular Expression** (e.g., `pattern="[0-9]{5}"` for a 5-digit zip code).

**89. What are the types of `<button>`?**
- `submit` (default inside forms — submits the form).
- `button` (does nothing by default — use for JS click handlers).
- `reset` (resets form fields to initial values).

**90. How do you upload a file using a form?**
Use `<input type="file">` inside a `<form method="POST" enctype="multipart/form-data">`.

---

## 5. CSS BASICS AND SELECTORS

**91. What is CSS?**
**Cascading Style Sheets** — the language used to style and lay out HTML elements (colors, fonts, spacing, positioning).
*Hook:* HTML = skeleton, CSS = **skin & clothes**.

**92. What are inline, internal and external CSS?**
- **Inline:** `style="..."` directly on an HTML tag.
- **Internal:** `<style>` block inside `<head>`.
- **External:** Separate `.css` file linked via `<link rel="stylesheet" href="styles.css">`.

**93. Which of the three is preferred and why?**
**External CSS** — separates content from presentation, is reusable across pages, and is cached by the browser.

**94. What is the syntax of a CSS rule?**
`selector { property: value; }` (e.g., `p { color: blue; }`).

**95. What are the types of CSS selectors?**
Universal (`*`), Element (`p`), Class (`.btn`), ID (`#nav`), Attribute (`[type="text"]`), Pseudo-class (`:hover`), Pseudo-element (`::before`), and Combinators (` `, `>`, `+`, `~`).

**96. What is the difference between class and ID selectors?**
- **`.class`:** Reusable on many elements; lower specificity `(0,1,0)`.
- **`#id`:** Unique to one element; high specificity `(1,0,0)`. Prefer classes for styling.

**97. What is the universal selector?**
`*` — matches **every element** on the page (commonly used for `* { box-sizing: border-box; }`).

**98. What is a grouping selector?**
Separating multiple selectors with commas to share styles: `h1, h2, p { font-family: sans-serif; }`.

**99. What is the difference between descendant and child selectors?**
- **Descendant (`div p`):** Matches `<p>` at *any* depth inside `<div>`.
- **Child (`div > p`):** Matches `<p>` that is a **direct child** of `<div>` only.

**100. What are sibling selectors (`+` and `~`)?**
- **`+` (Adjacent):** Matches the **immediately following** sibling (`h1 + p`).
- **`~` (General):** Matches **all** following siblings sharing the same parent (`h1 ~ p`).

**101. What are attribute selectors?**
Target elements by their attributes: `input[type="email"]`, `a[href^="https"]` (starts with), `a[href$=".pdf"]` (ends with).

**102. What are pseudo-classes?**
Keywords starting with `:` that style a **special state** of an element: `:hover`, `:focus`, `:active`, `:first-child`, `:nth-child(2)`.

**103. What are pseudo-elements?**
Keywords starting with `::` that style a **specific part** of an element or insert virtual content: `::before`, `::after`, `::first-line`, `::placeholder`.

**104. What is the difference between `:` and `::`?**
Single colon `:` = **pseudo-class** (element state). Double colon `::` = **pseudo-element** (part of an element).

**105. How do `::before` and `::after` work?**
They insert generated content as the first or last child inside an element. They **require** the `content: ""` property to appear.

**106. What is the difference between `:nth-child` and `:nth-of-type`?**
- **`p:nth-child(2)`:** Matches only if the 2nd child (counting *all* siblings) is a `<p>`.
- **`p:nth-of-type(2)`:** Matches the 2nd `<p>` among siblings, ignoring other tags.

**107. What is CSS specificity?**
The scoring system browsers use to decide which conflicting CSS rule wins on an element.

**108. How is specificity calculated?**
Think of a 3-column score `(IDs, Classes/Attributes/Pseudo-classes, Elements/Pseudo-elements)`:
- Inline `style=""` beats all `(1,0,0,0)`
- `#id` = `(1,0,0)`
- `.class`, `[attr]`, `:hover` = `(0,1,0)`
- `div`, `::before` = `(0,0,1)`
- `*` = `(0,0,0)`

**109. What does `!important` do? Why avoid it?**
Forces a declaration to override all normal specificity. Avoid it because it breaks the natural cascade and makes debugging a nightmare.

**110. What is the cascade?**
The algorithm that resolves conflicting styles using **Origin/Importance → Specificity → Source Order**.

**111. Which rule wins when specificity is equal?**
The **last rule written** in the CSS (source order) wins.

**112. What is inheritance in CSS?**
Child elements automatically receive certain property values from their parent without redeclaring them.

**113. Which properties are inherited by default?**
Mostly **text/font** properties: `color`, `font-family`, `font-size`, `line-height`, `text-align`. (Box properties like `margin`, `padding`, `border` are *not* inherited.)

**114. What are `inherit`, `initial`, `unset` and `revert`?**
- **`inherit`:** Forces inheritance from the parent.
- **`initial`:** Resets to the CSS spec default value.
- **`unset`:** Acts like `inherit` if the property is naturally inherited, otherwise `initial`.
- **`revert`:** Resets to the browser's default user-agent stylesheet.

**115. What is the difference between `<link>` and `@import`?**
`<link>` in HTML downloads stylesheets **in parallel** (fast). `@import` inside CSS downloads sequentially, blocking rendering (avoid for performance).

---

## 6. CSS BOX MODEL

**116. What is the CSS box model?**
Every HTML element is a rectangular box made of 4 layers (inside-out): **Content → Padding → Border → Margin**.

**117. What are content, padding, border and margin?**
- **Content:** Text/image inside.
- **Padding:** Space *inside* the border (around content).
- **Border:** The line wrapping padding + content.
- **Margin:** Space *outside* the border (separating elements).

**118. What is the difference between margin and padding?**
**Padding** is *inside* the element (shows background color, increases clickable area). **Margin** is *outside* the element (always transparent, separates neighbors).

**119. What is `box-sizing`?**
Controls how `width` and `height` are calculated—whether they include padding and border or not.

**120. What is the difference between `content-box` and `border-box`?**
- **`content-box` (default):** `width` = content only. Adding padding/border makes the box *bigger*.
- **`border-box`:** `width` = content + padding + border. Adding padding/border shrinks content inside instead of growing the box.

**121. How is an element's total width calculated?**
- With `content-box`: `width + padding-left/right + border-left/right`.
- With `border-box`: Total visible width = `width` (margin is always outside).

**122. Why do developers apply `border-box` globally?**
`* { box-sizing: border-box; }` makes sizing predictable—if you set `width: 50%` and add `padding: 20px`, two columns still fit side by side (`50% + 50% = 100%`).

**123. What is margin collapsing?**
When two **vertical** margins meet (e.g., bottom margin `20px` + top margin `30px`), they combine into **one** margin of the larger size (`30px`, not `50px`).

**124. How do you prevent margin collapsing?**
Use **Flexbox or Grid** on the parent (margins don't collapse in flex/grid), add `padding`/`border` between them, or set `overflow: hidden`/`display: flow-root`.

**125. Can margin be negative? Can padding?**
- **Margin:** **Yes**, negative margins pull elements closer or overlap them.
- **Padding:** **No**, negative padding is invalid and ignored.

**126. How does `margin: 0 auto` center an element?**
`auto` splits remaining horizontal space equally between left and right margins. Works on **block** elements with a **defined `width`** (e.g., `width: 600px`).

**127. Explain margin and padding shorthand order.**
Clockwise from top:
- 4 values: `top right bottom left`
- 3 values: `top left/right bottom`
- 2 values: `top/bottom left/right`
- 1 value: `all 4 sides`
*Hook:* **TRouBLe** (Top, Right, Bottom, Left).

**128. What is the difference between `border` and `outline`?**
**Border** takes up layout space and can be rounded with `border-radius`. **Outline** sits outside the border, takes **zero layout space**, and doesn't shift elements (great for `:focus` rings).

**129. What does `border-radius` do?**
Rounds the corners of an element's border/background (`border-radius: 50%` makes a circle on a square).

**130. How do vertical margins behave on inline elements?**
They are **ignored** (`margin-top` and `margin-bottom` have no effect on `<span>`, though horizontal margins work).

**131. What is the `overflow` property?**
Controls what happens when content is bigger than its container box (`visible`, `hidden`, `scroll`, `auto`).

**132. Compare `overflow: hidden`, `scroll` and `auto`.**
- **`hidden`:** Clips overflowing content (no scrollbars).
- **`scroll`:** Always shows scrollbars, even if content fits.
- **`auto`:** Shows scrollbars **only when needed**.

**133. What is the difference between `width`, `min-width` and `max-width`?**
- **`width`:** Exact target width.
- **`min-width`:** Floor (won't shrink smaller).
- **`max-width`:** Ceiling (won't grow larger—e.g., `max-width: 1200px` keeps text readable on big screens).

**134. Why can `height: 100%` fail to work?**
Percentage height depends on the **parent having an explicit height**. If the parent's height is `auto` (content-driven), `100%` resolves to `auto`.

**135. How do you inspect the box model in DevTools?**
Right-click → **Inspect** → open the **Computed** (or **Layout**) tab to see the color-coded diagram of content, padding, border, and margin.

---

## 7. DISPLAY AND POSITIONING

**136. What does the `display` property do?**
Defines how an element participates in layout—both its outer behavior (`block`, `inline`) and inner layout (`flex`, `grid`, `none`).

**137. Compare `block`, `inline` and `inline-block`.**
- **`block`:** New line, full width, respects `width`/`height` and all margins.
- **`inline`:** Same line, content width, ignores `width`/`height` and vertical margins.
- **`inline-block`:** Same line like inline, **but** respects `width`/`height` and vertical margins like block.

**138. Compare `display: none`, `visibility: hidden` and `opacity: 0`.**
- **`display: none`:** Gone from screen **and** layout space (and screen readers).
- **`visibility: hidden`:** Invisible, **keeps** its layout space, not clickable.
- **`opacity: 0`:** Invisible, **keeps** layout space, **still clickable/focusable** (can be animated).

**139. What are the values of `position`?**
`static` (default), `relative`, `absolute`, `fixed`, `sticky`.

**140. What is `position: static`?**
The default positioning—element sits in normal document flow and ignores `top`, `right`, `bottom`, `left`, and `z-index`.

**141. How does `position: relative` work?**
Stays in normal flow, can be nudged with `top`/`left` without affecting neighbors, and acts as the **anchor (containing block)** for `position: absolute` children.

**142. How does `position: absolute` work?**
Removed from normal flow (leaves no gap) and positioned relative to its **nearest positioned ancestor** (any non-`static` parent).

**143. What is the containing block of an absolute element?**
Its nearest ancestor with `position` set to `relative`, `absolute`, `fixed`, or `sticky` (or the initial viewport if none exists).

**144. What is the difference between `fixed` and `sticky`?**
- **`fixed`:** Always pinned to the **viewport** (doesn't move on scroll, removed from flow).
- **`sticky`:** Starts in normal flow, then **sticks** at a `top`/`bottom` threshold while scrolling inside its parent container.

**145. Why might `position: sticky` not work?**
1. Missing threshold (`top: 0` is required).
2. An ancestor has `overflow: hidden` / `auto` / `scroll`.
3. Its parent container is no taller than the sticky element itself.

**146. What is `z-index`?**
Controls **stacking order** (front-to-back) along the Z-axis for overlapping elements. Higher number = closer to the viewer.

**147. Why might `z-index` not work?**
1. Element is `position: static` (default)—`z-index` only works on positioned elements or flex/grid children.
2. It's trapped inside a lower **stacking context**.

**148. What is a stacking context?**
A 3D group of elements (created by `position` + `z-index`, `opacity < 1`, `transform`, etc.) whose children's `z-index` values are compared **only against each other**, not against outside elements.

**149. What is `float`?**
Pushes an element to the left or right so text wraps around it. (Old layout method—now replaced by Flexbox and Grid.)

**150. What does `clear` do?**
Prevents an element from wrapping next to a floated element (`clear: both` forces it below).

**151. What is the clearfix hack?**
A CSS trick (`::after { content: ""; display: table; clear: both; }`) so a parent container doesn't collapse to `0px` height when all its children are floated. (Modern fix: `display: flow-root`.)

**152. How do you center a div horizontally and vertically?**
- **Flexbox:** `display: flex; justify-content: center; align-items: center;`
- **Grid:** `display: grid; place-items: center;`

**153. What is normal document flow?**
The default way browsers lay out HTML: block elements stack top-to-bottom, inline elements flow left-to-right.

**154. What is the difference between `top`/`left` and `margin` for positioning?**
`margin` pushes neighbors away and alters layout flow; `top`/`left` (on `relative`/`absolute`) moves the element visually without pushing siblings.

**155. What does `object-fit` do?**
Controls how an `<img>` or `<video>` fills its box (like `background-size`): `cover` (fills & crops cleanly), `contain` (fits whole image).

---

## 8. FLEXBOX

**156. What is Flexbox?**
A **1-dimensional** CSS layout system (`display: flex`) for aligning and distributing space among items in a row or column.

**157. What are the main axis and cross axis?**
- **Main axis:** Direction items flow (`row` = horizontal, `column` = vertical).
- **Cross axis:** Perpendicular to the main axis.

**158. What is the difference between a flex container and a flex item?**
- **Flex container:** The parent with `display: flex`.
- **Flex item:** Its **direct children** (grandchildren are *not* flex items).

**159. What does `flex-direction` do?**
Sets the main axis direction: `row` (default), `row-reverse`, `column`, `column-reverse`.

**160. Compare `justify-content` and `align-items`.**
- **`justify-content`:** Aligns items along the **main axis**.
- **`align-items`:** Aligns items along the **cross axis**.

**161. What is the difference between `align-items` and `align-content`?**
- **`align-items`:** Aligns items on a **single line** along the cross axis.
- **`align-content`:** Aligns **multiple wrapped lines** when `flex-wrap: wrap` is active.

**162. What does `align-self` do?**
Overrides `align-items` for **one specific flex item** on the cross axis.

**163. What does `flex-wrap` do?**
Allows flex items to wrap onto multiple lines (`wrap`) instead of squeezing onto a single line (`nowrap`, default).

**164. Explain `flex-grow`.**
Determines how much a flex item **grows** to fill extra free space (`0` = don't grow, `1` = share extra space equally).

**165. Explain `flex-shrink`.**
Determines how much a flex item **shrinks** when there isn't enough space (`1` = shrinks proportionally, `0` = refuses to shrink).

**166. What is `flex-basis`? How does it differ from `width`?**
`flex-basis` sets the **initial size** of an item along the main axis before growing/shrinking. Unlike `width`, it adapts automatically if `flex-direction` switches to `column` (becomes height).

**167. What does `flex: 1` mean?**
Shorthand for `flex-grow: 1; flex-shrink: 1; flex-basis: 0%;` — makes items grow/shrink equally to fill the container.

**168. What is the `gap` property?**
Adds space **between** flex (or grid) items without adding extra outer margins on the edges.

**169. What does the `order` property do?**
Changes the **visual** order of flex/grid items (`order: -1` moves an item first) without changing HTML DOM order (keep a11y in mind!).

**170. How do you build a navbar using Flexbox?**
```css
nav {
  display: flex;
  justify-content: space-between;
  align-items: center;
  gap: 1rem;
}
```

---

## 9. CSS GRID

**171. What is CSS Grid?**
A **2-dimensional** CSS layout system (`display: grid`) for controlling rows and columns at the same time.

**172. When do you use Grid instead of Flexbox?**
- **Grid:** 2D layouts (page skeletons, dashboards, card grids) where rows & columns must align.
- **Flexbox:** 1D layouts (navbars, button rows, centering) driven by content size.

**173. What are grid tracks, lines, cells and areas?**
- **Line:** Dividing lines between columns/rows (numbered 1, 2, 3...).
- **Track:** Space between two lines (a whole row or column).
- **Cell:** Single intersection of one row and one column.
- **Area:** A rectangular group of cells.

**174. What do `grid-template-columns` and `rows` do?**
Define the number and sizes of columns and rows: e.g., `grid-template-columns: 200px 1fr 1fr;`.

**175. What is the `fr` unit?**
**Fractional unit** — represents a fraction of the **remaining free space** in the grid container.

**176. What does `repeat()` do?**
Avoids writing repetitive track sizes: `repeat(3, 1fr)` = `1fr 1fr 1fr`.

**177. What does `minmax()` do?**
Sets a size range `[min, max]` for a track: `minmax(250px, 1fr)` ensures a column is at least `250px` wide but grows equally.

**178. Compare `auto-fit` and `auto-fill`.**
Used in `repeat(auto-fit, minmax(250px, 1fr))` for responsive grids without media queries:
- **`auto-fit`:** Collapses empty tracks to `0`, stretching existing items to fill the row.
- **`auto-fill`:** Keeps empty tracks as reserved space.

**179. What is `grid-template-areas`?**
Lets you draw your layout visually with named strings:
```css
grid-template-areas:
  "header header"
  "sidebar main";
```

**180. How do you make an item span multiple columns?**
`grid-column: span 2;` or `grid-column: 1 / 3;` (from line 1 to line 3).

---

## 10. RESPONSIVE DESIGN AND UNITS

**181. What is responsive web design?**
Designing pages that automatically adapt smoothly to any screen size (mobile, tablet, desktop) using fluid grids, flexible media, and media queries.

**182. What are media queries?**
CSS rules that apply only when device conditions match: `@media (min-width: 768px) { ... }`.

**183. What is mobile-first design?**
Writing base CSS for **mobile screens first**, then adding `@media (min-width: ...)` rules to progressively enhance for tablets and desktops.

**184. What are breakpoints?**
The screen-width thresholds (commonly `640px`, `768px`, `1024px`, `1280px`) where your layout adjusts.

**185. What is the difference between responsive and adaptive design?**
- **Responsive:** One fluid layout that continuously adapts to *any* width.
- **Adaptive:** Fixed layouts designed for a few *specific* screen widths.

**186. Compare `px`, `em` and `rem`.**
- **`px`:** Fixed pixel size (doesn't scale with user browser font settings).
- **`em`:** Relative to the **parent's** (or element's own) `font-size` (can compound in nested lists).
- **`rem`:** Relative to the **root `<html>`** `font-size` (usually `16px`). Predictable & accessible!

**187. What is the difference between `%` and `vw`/`vh`?**
- **`%`:** Relative to the **parent element**.
- **`vw` / `vh`:** Relative to the **browser viewport** (`1vw` = 1% of viewport width).

**188. Which units are absolute and which are relative?**
- **Absolute:** `px`, `pt`, `cm`, `in`.
- **Relative:** `rem`, `em`, `%`, `vw`, `vh`, `dvh`, `ch`.

**189. How do you make images responsive?**
```css
img {
  max-width: 100%;
  height: auto;
  display: block;
}
```

**190. What does `calc()` do?**
Performs math mixing different CSS units: `width: calc(100% - 40px);`.

**191. What does `clamp()` do?**
Clamps a value between a min and max with a fluid middle: `clamp(min, preferred, max)` — e.g., `font-size: clamp(1rem, 2.5vw, 2rem);`.

**192. Compare `min-width` and `max-width` media queries.**
- **`min-width: 768px`:** Applies at `768px` and **up** (mobile-first).
- **`max-width: 767px`:** Applies at `767px` and **below** (desktop-first).

**193. What are container queries?**
`@container (min-width: 400px)` styles a component based on its **parent container's width** instead of the whole viewport—huge for reusable components!

**194. How do you make a table responsive?**
Wrap it in `<div style="overflow-x: auto;">` so it scrolls horizontally on small screens, or stack rows into cards on mobile.

**195. What is fluid typography?**
Font size that scales smoothly with viewport width (using `clamp()`) instead of jumping abruptly at breakpoints.

---

## 11. STYLING, ANIMATION, ARCHITECTURE

**196. What are the ways to define colors in CSS?**
Named (`red`), Hex (`#ff0000`), RGB/RGBA (`rgba(255, 0, 0, 0.5)`), HSL/HSLA (`hsl(0, 100%, 50%)`), and modern `oklch()`.

**197. Compare `opacity` and `rgba()`.**
- **`opacity: 0.5`:** Makes the **entire element + all children** semi-transparent.
- **`rgba(..., 0.5)`:** Makes **only that color** (e.g., background) transparent while keeping text crisp.

**198. What are CSS variables?**
Custom properties (`--primary: #3b82f6;`) defined in `:root` and reused with `var(--primary)`. They cascade and can be updated live in JS (great for dark mode).

**199. What is the difference between CSS variables and Sass variables?**
- **CSS variables (`--x`):** Live in the **browser**, cascade, and change dynamically at runtime.
- **Sass variables (`$x`):** Compiled away at **build time** into static CSS.

**200. What is a CSS preprocessor?**
A tool (like **Sass/SCSS** or Less) that extends CSS with nesting, variables, and mixins, then compiles down to standard CSS.

**201. What are CSS transitions?**
Smoothly animate property changes between two states (e.g., normal → `:hover`): `transition: background-color 0.2s ease;`.

**202. How do animations differ from transitions?**
- **Transitions:** Need a trigger (`:hover`, class toggle) and go from A → B.
- **Animations (`@keyframes`):** Run automatically, loop infinitely, and support multiple intermediate steps.

**203. What are `@keyframes`?**
Rules defining the stages of a CSS animation (`0%` / `from` to `100%` / `to`), attached via `animation: fadeIn 0.5s ease;`.

**204. What does the `transform` property do?**
Moves, rotates, scales, or skews an element (`translateX`, `scale`, `rotate`) on the **GPU** without triggering layout reflows (super smooth 60fps animations).

**205. What are CSS sprites?**
Combining many small icons into one image and showing parts with `background-position` to reduce HTTP requests (mostly replaced by SVGs & HTTP/2).

**206. What are web fonts and `@font-face`?**
Custom fonts downloaded from a server (Google Fonts or self-hosted `.woff2`), registered with `@font-face { font-family: ...; src: url(...); }`.

**207. What is a font fallback stack?**
A comma-separated list of fonts (`font-family: 'Inter', Arial, sans-serif;`) so if the custom font fails or is loading, the browser uses the next available font.

**208. What is a CSS reset? How does `normalize.css` differ?**
- **CSS Reset:** Strips **all** browser default styles (margins, headings) to zero.
- **`normalize.css`:** Keeps useful defaults while making them **consistent** across browsers.

**209. What is BEM naming?**
**Block__Element--Modifier** (e.g., `.card__title--active`) — a naming convention that keeps CSS flat, readable, and avoids specificity wars.

**210. Compare Bootstrap and Tailwind CSS.**
- **Bootstrap:** Pre-built **component** library (`.btn`, `.navbar`) — fast to prototype, harder to customize deeply.
- **Tailwind CSS:** **Utility-first** classes (`p-4 flex bg-blue-500`) — full design freedom, tiny purged production CSS.

---

## 12. BROWSER AND WEB BASICS

**211. What happens when you type a URL and press Enter?**
1. **DNS lookup** converts domain → IP address.
2. **TCP + TLS handshake** connects securely to the server.
3. Browser sends an **HTTP GET** request; server returns HTML.
4. Browser parses HTML/CSS/JS and **renders** the page.

**212. How does a browser render a page?**
HTML → **DOM** + CSS → **CSSOM** → combined into **Render Tree** → **Layout** (calculate sizes/positions) → **Paint** (draw pixels) → **Composite** (layer on GPU).

**213. What is the DOM?**
**Document Object Model** — a live, tree-like JS representation of the HTML document that JavaScript can read and modify.

**214. What is the CSSOM?**
**CSS Object Model** — the browser's tree representation of all CSS rules, computed styles, and cascade/specificity.

**215. What is the render tree?**
The combination of **DOM + CSSOM** containing **only visible elements** (excludes `<head>`, `display: none`).

**216. What is the difference between reflow and repaint?**
- **Reflow (Layout):** Recalculating element sizes/positions (triggered by `width`, `margin`, `font-size`). **Expensive!**
- **Repaint:** Redrawing visual appearance without changing geometry (triggered by `color`, `background-color`). Cheaper.

**217. What is the difference between a website and a web application?**
- **Website:** Mostly informational/read-only (blogs, portfolios).
- **Web Application:** Highly interactive, stateful software in the browser (Gmail, Figma, Notion).

**218. What is the difference between static and dynamic websites?**
- **Static:** Pre-built HTML files served as-is to every user (fast, cheap, CDN-friendly).
- **Dynamic:** Pages or data generated on the fly per user/request from a database/server.

**219. What are client and server?**
- **Client:** The requester (your browser/phone) displaying the UI.
- **Server:** The remote computer listening for requests, running business logic, and returning data/files.

**220. What is DNS?**
**Domain Name System** — the "phonebook of the internet" that translates human-friendly domains (`google.com`) into IP addresses (`142.250.x.x`).

**221. What are a domain name and web hosting?**
- **Domain name:** Your site's street address (`example.com`).
- **Web hosting:** The actual computer/server space where your site's files live.

**222. What are cookies?**
Small text files (`~4KB`) stored by the browser and **automatically sent with every HTTP request** to the same server (used for auth sessions and preferences).

**223. Compare cookies, `localStorage` and `sessionStorage`.**
- **Cookies:** `~4KB`, sent to server on every request, supports `HttpOnly` & expiration.
- **`localStorage`:** `~5-10MB`, client-only, persists forever until cleared.
- **`sessionStorage`:** `~5-10MB`, client-only, cleared when the tab closes.

**224. What is browser caching?**
Storing static files (CSS, JS, images) locally so repeat visits load instantly without re-downloading them (controlled via `Cache-Control` headers).

**225. What are vendor prefixes?**
Prefixes like `-webkit-`, `-moz-`, `-ms-` used for experimental CSS features before standardization (handled automatically today by Autoprefixer).

---

## 13. ACCESSIBILITY, SEO, PERFORMANCE

**226. What is web accessibility?**
Building websites so **everyone**—including people with visual, auditory, motor, or cognitive disabilities—can perceive, navigate, and use them.

**227. What is WCAG?**
**Web Content Accessibility Guidelines** — the global standard for accessibility, organized around **POUR** (Perceivable, Operable, Understandable, Robust) with levels A, AA (standard target), and AAA.

**228. What are ARIA attributes?**
**Accessible Rich Internet Applications** attributes (`aria-label`, `aria-expanded`, `role="dialog"`) that add screen-reader meaning to custom JS widgets when native HTML isn't enough.

**229. Why prefer native HTML over ARIA?**
Native `<button>` gives you keyboard focus, `Enter`/`Space` activation, and screen-reader role **for free**. `<div role="button">` requires manually coding all of that.
*Rule:* "No ARIA is better than bad ARIA."

**230. How do you make a site keyboard accessible?**
Use semantic `<button>`/`<a>`/`<input>`, ensure logical `Tab` order, keep visible `:focus-visible` outlines, and support `Enter`/`Space`/`Escape` in custom modals/menus.

**231. What does `tabindex` do?**
Controls keyboard `Tab` focusability:
- `tabindex="0"`: Adds element to natural Tab order.
- `tabindex="-1"`: Focusable via JS (`.focus()`), skipped by Tab.
- `tabindex=">0"`: **Avoid!** Breaks natural order.

**232. Why should focus outlines not be removed?**
`outline: none` leaves keyboard users completely blind to where they are on the page. Style it nicely with `:focus-visible` instead of removing it.

**233. What is a screen reader?**
Assistive software (NVDA, JAWS, VoiceOver) that reads webpage text, headings, links, and ARIA states aloud or to a Braille display.

**234. Why is color contrast important?**
Low-contrast text is unreadable for users with low vision, color blindness, or glare on mobile screens. WCAG AA requires **4.5:1** for normal text (3:1 for large text).

**235. What is SEO?**
**Search Engine Optimization** — improving a site's structure, content, and speed so search engines rank it higher in organic results.

**236. Which HTML tags matter for SEO?**
`<title>`, `<meta name="description">`, `<h1>`–`<h3>` hierarchy, semantic tags (`<main>`, `<article>`), `<a href>`, and `<img alt>`.

**237. What is the meta description?**
`<meta name="description" content="...">` — the short summary snippet shown under your page title in Google search results.

**238. What are Open Graph tags?**
`<meta property="og:title" ...>`, `og:image`, `og:description` — control how your link preview card looks when shared on WhatsApp, X, LinkedIn, or Slack.

**239. What are `robots.txt` and `sitemap.xml`?**
- **`robots.txt`:** Tells search engine crawlers which pages they *can* or *cannot* crawl.
- **`sitemap.xml`:** Lists all important URLs on your site so search engines index them faster.

**240. How do you improve page load speed?**
Compress/resize images (WebP/AVIF + lazy loading), minify & code-split JS/CSS, enable Brotli/Gzip, use a CDN, and set proper `Cache-Control` headers.

**241. What is minification?**
Stripping whitespace, comments, and shortening variable names in JS/CSS/HTML files to make downloads smaller and faster.

**242. What is a CDN?**
**Content Delivery Network** — a global network of edge servers that caches your static assets geographically close to each user for ultra-low latency.

**243. What are Core Web Vitals?**
Google's 3 UX metrics:
- **LCP** (Largest Contentful Paint): Loading speed (`≤ 2.5s`).
- **INP** (Interaction to Next Paint): Click/tap responsiveness (`≤ 200ms`).
- **CLS** (Cumulative Layout Shift): Visual stability (`≤ 0.1`).

**244. What is cross-browser compatibility?**
Ensuring your site works and looks consistent across different browsers (Chrome, Safari, Firefox, Edge) and devices (iOS, Android, desktop).

**245. What is the difference between progressive enhancement and graceful degradation?**
- **Progressive enhancement (bottom-up):** Start with a solid baseline that works everywhere, then layer on modern features for capable browsers.
- **Graceful degradation (top-down):** Build for modern browsers first, then add fallbacks so older browsers don't break.

---

## 14. BACKEND AND HTTP

**246. What is backend development?**
Server-side programming that handles business logic, databases, authentication, file storage, and APIs behind the scenes.

**247. What is the difference between frontend and backend?**
- **Frontend:** Runs in the user's **browser** (UI, layout, client state).
- **Backend:** Runs on the **server** (data persistence, security, business rules).

**248. What is a web server?**
Software (like Nginx, Apache, or Node/Express) that listens for HTTP requests and sends back HTML, JSON, or static files.

**249. What is an API?**
**Application Programming Interface** — a defined contract of endpoints/methods allowing two software systems (like frontend and backend) to talk to each other.

**250. What is a REST API?**
An architectural style for web APIs using **HTTP methods** (`GET`, `POST`, `PUT`, `DELETE`) on **resource URLs** (`/users/42`), returning **stateless** JSON responses.

**251. What is HTTP?**
**HyperText Transfer Protocol** — the request-response protocol that powers communication between browsers and web servers.

**252. What is the difference between HTTP and HTTPS?**
**HTTPS = HTTP + TLS/SSL encryption**. It encrypts data in transit, prevents tampering, and verifies the server's identity.

**253. Name the common HTTP methods.**
`GET` (read), `POST` (create), `PUT` (replace), `PATCH` (partial update), `DELETE` (remove).

**254. What is the difference between `PUT` and `PATCH`?**
- **`PUT`:** Replaces the **entire** resource (missing fields get reset).
- **`PATCH`:** Updates **only the specified fields** (partial update).

**255. What does idempotent mean?**
Calling the same request **multiple times** produces the **exact same result** on the server as calling it once (`GET`, `PUT`, `DELETE` are idempotent; `POST` is not).

**256. What are HTTP status codes?**
3-digit numbers in a response telling the client what happened:
- `2xx`: Success
- `3xx`: Redirect
- `4xx`: Client error
- `5xx`: Server error

**257. Compare `200`, `201` and `204`.**
- **`200 OK`:** Standard success with response body.
- **`201 Created`:** New resource successfully created (after `POST`).
- **`204 No Content`:** Success, but nothing to return (common after `DELETE`).

**258. Compare `301` and `302`.**
- **`301 Moved Permanently`:** Permanent redirect (browsers/SEO transfer link equity to the new URL).
- **`302 Found`:** Temporary redirect (keep indexing the original URL).

**259. Compare `400`, `401`, `403` and `404`.**
- **`400 Bad Request`:** Invalid syntax/validation error from client.
- **`401 Unauthorized`:** **Not logged in** (missing/invalid credentials).
- **`403 Forbidden`:** Logged in, but **no permission** for this resource.
- **`404 Not Found`:** Resource doesn't exist.

**260. Compare `500`, `502` and `503`.**
- **`500 Internal Server Error`:** Unhandled crash/bug in backend code.
- **`502 Bad Gateway`:** Proxy/gateway received an invalid response from an upstream server.
- **`503 Service Unavailable`:** Server is overloaded or down for maintenance.

**261. What are request and response headers?**
Key-value metadata sent alongside HTTP requests/responses (e.g., `Content-Type: application/json`, `Authorization: Bearer ...`, `Cache-Control`).

**262. What is JSON?**
**JavaScript Object Notation** — a lightweight, human-readable text format (`{"name": "Ada"}`) used as the standard for API data exchange.

**263. Why is HTTP called stateless?**
Each HTTP request is completely independent—the server **forgets** previous requests unless you send an identifier (cookie/token) every time.

**264. What is a session?**
A server-side record storing a user's logged-in state, linked to the browser via a **Session ID cookie**.

**265. Compare session-based and token-based authentication.**
- **Session-based:** Server stores session in memory/DB; client holds a `sessionId` cookie. Easy to revoke, stateful on server.
- **Token-based (JWT):** Server signs a self-contained token; client sends it in `Authorization: Bearer <token>`. Stateless, scales easily across microservices.

**266. What is the difference between authentication and authorization?**
- **Authentication (AuthN):** *Who are you?* (Login with password/OAuth).
- **Authorization (AuthZ):** *What are you allowed to do?* (Admin vs regular user).

**267. Why are passwords hashed instead of encrypted?**
**Encryption** is two-way (can be decrypted if the key leaks). **Hashing** (with bcrypt/Argon2 + salt) is **one-way**—even if the DB leaks, attackers can't reverse the original passwords.

**268. What is CORS?**
**Cross-Origin Resource Sharing** — a browser security rule blocking requests to a different domain/port unless the server explicitly sends `Access-Control-Allow-Origin`.

**269. What are XSS and CSRF?**
- **XSS (Cross-Site Scripting):** Attacker injects malicious JS into your page. *Fix:* Escape/sanitize output, CSP, `HttpOnly` cookies.
- **CSRF (Cross-Site Request Forgery):** Malicious site tricks a logged-in user's browser into sending an unwanted request. *Fix:* `SameSite` cookies, CSRF tokens.

**270. What is MVC architecture?**
**Model–View–Controller** — separates app logic into:
- **Model:** Data & business rules.
- **View:** UI presented to the user.
- **Controller:** Handles input and coordinates Model & View.

---

## 15. DATABASE AND SQL

**271. What is a database?**
An organized collection of structured data stored electronically for fast retrieval, updating, and management.

**272. What is the difference between DBMS and RDBMS?**
- **DBMS:** General software to manage data (could be files/hierarchical).
- **RDBMS:** Relational DBMS (PostgreSQL, MySQL) that stores data in **tables** linked by relationships (keys) and enforces ACID.

**273. Compare SQL and NoSQL.**
- **SQL (Relational):** Fixed schema, tables + joins, strong ACID consistency (PostgreSQL, MySQL). Great for structured/financial data.
- **NoSQL (Non-relational):** Flexible schema (documents/key-value like MongoDB, Redis), scales horizontally easily. Great for rapid/unstructured data.

**274. What are tables, rows and columns?**
- **Table:** Entity collection (e.g., `Users`).
- **Row (Record):** One single item (one user).
- **Column (Field):** One attribute of that item (`email`, `age`).

**275. What is a primary key?**
A column (or combination) that **uniquely identifies every row** in a table. Cannot be `NULL` or duplicated.

**276. What is a foreign key?**
A column in one table that references the **primary key** of another table, linking the two tables and enforcing referential integrity.

**277. Compare primary key and unique key.**
- **Primary Key:** Only **one** per table, **cannot** be `NULL`.
- **Unique Key:** Can have **multiple** per table, **allows** `NULL` (usually one or more depending on DB).

**278. What are candidate and composite keys?**
- **Candidate key:** Any column(s) eligible to be the primary key (`id`, `email`).
- **Composite key:** A primary key made of **two or more columns** combined (`(student_id, course_id)`).

**279. What are constraints?**
Rules enforced on table columns to keep data valid: `NOT NULL`, `UNIQUE`, `PRIMARY KEY`, `FOREIGN KEY`, `CHECK`, `DEFAULT`.

**280. What are DDL, DML, DCL and TCL?**
- **DDL (Definition):** Structure — `CREATE`, `ALTER`, `DROP`, `TRUNCATE`.
- **DML (Manipulation):** Data — `SELECT`, `INSERT`, `UPDATE`, `DELETE`.
- **DCL (Control):** Permissions — `GRANT`, `REVOKE`.
- **TCL (Transaction):** Transactions — `COMMIT`, `ROLLBACK`, `SAVEPOINT`.

**281. Compare `DELETE`, `TRUNCATE` and `DROP`.**
- **`DELETE`:** Removes specific rows (`WHERE`), logged, **can be rolled back**.
- **`TRUNCATE`:** Wipes **all** rows fast, resets auto-increment, keeps table structure.
- **`DROP`:** Destroys the **entire table** (data + structure).

**282. What is the difference between `WHERE` and `HAVING`?**
- **`WHERE`:** Filters **individual rows** *before* grouping.
- **`HAVING`:** Filters **grouped results** *after* `GROUP BY` (used with `COUNT`, `SUM`, etc.).

**283. What does `GROUP BY` do?**
Groups rows with identical values into summary rows so you can run aggregate functions per group (e.g., total sales *per* country).

**284. What does `ORDER BY` do?**
Sorts query results ascending (`ASC`, default) or descending (`DESC`).

**285. What are aggregate functions?**
Functions that compute a single summary value from multiple rows: `COUNT()`, `SUM()`, `AVG()`, `MIN()`, `MAX()`.

**286. What is a `JOIN`?**
Combines rows from two or more tables based on a related column (usually a foreign key).

**287. Compare `INNER`, `LEFT`, `RIGHT` and `FULL` joins.**
- **`INNER JOIN`:** Only matching rows in **both** tables.
- **`LEFT JOIN`:** **All** rows from left table + matching right rows (`NULL` if no match).
- **`RIGHT JOIN`:** **All** rows from right table + matching left rows.
- **`FULL JOIN`:** **All** rows from both tables (`NULL` where no match).

**288. What is a self join?**
Joining a table **to itself** (using table aliases)—classic use case: an `Employees` table where `manager_id` points to `employee.id`.

**289. Compare `UNION` and `UNION ALL`.**
Both stack results of two `SELECT` queries vertically:
- **`UNION`:** Removes duplicate rows (slower).
- **`UNION ALL`:** Keeps **all** rows including duplicates (faster).

**290. What is a subquery?**
A `SELECT` query nested inside another SQL query (in `WHERE`, `FROM`, or `SELECT`).

**291. How do you find the second highest salary?**
```sql
SELECT MAX(salary)
FROM employees
WHERE salary < (SELECT MAX(salary) FROM employees);
```
*(Or with `DENSE_RANK() OVER (ORDER BY salary DESC)` for Nth highest.)*

**292. How do you find duplicate rows?**
```sql
SELECT email, COUNT(*)
FROM users
GROUP BY email
HAVING COUNT(*) > 1;
```

**293. What is normalization?**
Organizing database tables to **eliminate redundant data** and prevent update/insert/delete anomalies.

**294. Explain 1NF, 2NF and 3NF.**
- **1NF:** Atomic values only (no comma-separated lists in a cell) + unique rows.
- **2NF:** 1NF + no partial dependency (every non-key column depends on the *whole* primary key).
- **3NF:** 2NF + no transitive dependency (non-key columns depend *only* on the primary key, not on other non-key columns).

**295. What is denormalization?**
Intentionally adding some redundant data back into tables to **speed up read queries** by avoiding expensive `JOIN`s.

**296. What is an index? What are its drawbacks?**
A data structure (usually a B-Tree) that makes **`SELECT` lookups super fast** (like a book's index).
- **Drawbacks:** Uses extra disk space and slows down **`INSERT`/`UPDATE`/`DELETE`** because the index must also be updated.

**297. What are ACID properties?**
Guarantees for reliable database transactions:
- **Atomicity:** All-or-nothing.
- **Consistency:** Data stays valid per rules/constraints.
- **Isolation:** Concurrent transactions don't corrupt each other.
- **Durability:** Committed data survives crashes/power loss.

**298. What is a transaction?**
A sequence of SQL operations executed as **one single atomic unit** (`BEGIN` → operations → `COMMIT` or `ROLLBACK`).

**299. What is a view?**
A **virtual table** saved from a `SELECT` query—simplifies complex joins and restricts which columns/rows users can see.

**300. What is SQL injection and how do you prevent it?**
An attack where malicious SQL is slipped into user input (e.g., `' OR '1'='1`).
- **Prevention:** Always use **parameterized queries / prepared statements** (never concatenate user input directly into SQL strings).
