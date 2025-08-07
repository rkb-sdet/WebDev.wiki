# 1. Introduction to CSS

## What is CSS?
CSS (Cascading Style Sheets) is a language used to **style** and **layout** HTML content. It controls how elements look — including colors, fonts, spacing, positioning, responsiveness, and animations.

### Why use CSS?
- Keeps design separate from content
- Makes styling consistent across pages
- Enables responsive and dynamic designs

---

## Ways to Apply CSS

### 1. Inline CSS
CSS written directly inside an HTML element using the `style` attribute.

```html
<p style="color: blue; font-size: 18px;">This is an inline styled paragraph.</p>
```

**Use Case:** For quick testing or one-off styles (not recommended for production).

---

### 2. Internal CSS
CSS written inside a `<style>` tag in the `<head>` section of the HTML document.

```html
<!DOCTYPE html>
<html>
  <head>
    <style>
      p {
        color: green;
        font-size: 20px;
      }
    </style>
  </head>
  <body>
    <p>This paragraph is styled internally.</p>
  </body>
</html>
```

**Use Case:** Styling a single HTML file (like email templates or prototypes).

---

### 3. External CSS
CSS is written in a separate `.css` file and linked to the HTML document.

**HTML file:**
```html
<link rel="stylesheet" href="styles.css">
```

**styles.css:**
```css
p {
  color: red;
  font-size: 22px;
}
```

**Use Case:** Best practice for all real-world projects. Easy to maintain and reuse.

---

## CSS Syntax

```css
selector {
  property: value;
  property2: value2;
}
```

**Example:**
```css
h1 {
  color: navy;
  text-align: center;
}
```

- `h1` → selector (targets all `<h1>` tags)
- `color` and `text-align` → properties
- `navy` and `center` → values

---

## Basic CSS Selectors

### 1. Element Selector
Targets all instances of a specific HTML element.
```css
p {
  color: gray;
}
```

### 2. Class Selector
Targets elements with a specific class attribute.
```css
.box {
  border: 1px solid black;
}
```

**HTML:**
```html
<div class="box">Styled Box</div>
```

### 3. ID Selector
Targets a specific element by its `id` attribute.
```css
#header {
  background-color: lightblue;
}
```

**HTML:**
```html
<div id="header">Website Header</div>
```

### 4. Universal Selector
Targets *all* elements on the page.
```css
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}
```

---

## Summary
| Type        | How It's Used                  | Best For                          |
|-------------|--------------------------------|-----------------------------------|
| Inline      | `style="..."` inside HTML      | Quick tests, urgent fixes         |
| Internal    | `<style>` inside `<head>`      | One-page HTML files               |
| External    | `.css` file linked via `<link>`| Scalable, maintainable projects   |

---

# 2. CSS Selectors in Depth

## Basic Selectors

### 1. Element Selector
Targets all HTML elements of the specified type.
```css
p {
  color: gray;
}
```
**Use Case:** Style all paragraphs in an article.

---

### 2. Class Selector
Targets elements with a specific `class` attribute.
```css
.card {
  border: 1px solid #ddd;
  padding: 20px;
}
```
**HTML:**
```html
<div class="card">This is a card</div>
```
**Use Case:** Reusable components like cards, buttons, etc.

---

### 3. ID Selector
Targets a specific element using its `id` attribute.
```css
#main-title {
  font-size: 32px;
}
```
**HTML:**
```html
<h1 id="main-title">Welcome</h1>
```
**Use Case:** Unique elements like headers, footers.

---

## Grouping and Universal Selectors

### 1. Grouping Selector
Apply the same style to multiple elements.
```css
h1, h2, h3 {
  font-family: Arial, sans-serif;
}
```
**Use Case:** Style all heading levels consistently.

### 2. Universal Selector
Targets all elements.
```css
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}
```
**Use Case:** Reset default browser styles.

---

## Advanced Selectors

### 1. Descendant Selector
Targets elements inside another element.
```css
nav ul li {
  list-style: none;
}
```
**Use Case:** Style list items inside a navigation menu.

### 2. Child Selector (`>`)
Targets **direct children** of an element.
```css
div > p {
  color: green;
}
```
**Use Case:** Style paragraphs directly inside a `div`, not nested deeper.

### 3. Adjacent Sibling Selector (`+`)
Targets the **next sibling** element.
```css
h2 + p {
  margin-top: 0;
}
```
**Use Case:** Remove spacing right after headings.

### 4. General Sibling Selector (`~`)
Targets **all siblings** that follow an element.
```css
h2 ~ p {
  color: darkgray;
}
```
**Use Case:** Style all paragraphs after a heading.

---

## Pseudo-classes
Pseudo-classes define a special state of an element.

### :hover
```css
a:hover {
  color: red;
}
```
**Use Case:** Change link color on hover.

### :first-child
```css
li:first-child {
  font-weight: bold;
}
```
**Use Case:** Highlight the first item in a list.

### :nth-child(n)
```css
tr:nth-child(even) {
  background-color: #f9f9f9;
}
```
**Use Case:** Zebra-striped tables.

---

## Pseudo-elements
Used to style specific parts of an element.

### ::before
```css
p::before {
  content: "\2192 ";
  color: blue;
}
```
**Use Case:** Add a decorative arrow before paragraphs.

### ::after
```css
p::after {
  content: " *";
  color: red;
}
```
**Use Case:** Add a symbol or note at the end of an element.

---

## Summary Table
| Selector Type        | Syntax Example        | Use Case                            |
|----------------------|------------------------|--------------------------------------|
| Element              | `p {}`                | Style all paragraphs                 |
| Class                | `.btn {}`             | Style all buttons                    |
| ID                   | `#header {}`          | Style a unique header                |
| Grouping             | `h1, h2 {}`           | Apply same style to many elements   |
| Universal            | `* {}`                | Reset all elements                   |
| Descendant           | `div p {}`            | Paragraphs inside divs               |
| Child                | `ul > li {}`          | Direct list items                    |
| Adjacent Sibling     | `h1 + p {}`           | Paragraph right after heading        |
| General Sibling      | `h1 ~ p {}`           | All paragraphs after heading         |
| Pseudo-class         | `a:hover {}`          | Change state (hover, focus, etc.)   |
| Pseudo-element       | `p::before {}`        | Inject content before or after text |

---

# 2. CSS Selectors in Depth

## Basic Selectors

### 1. Element Selector
Targets all HTML elements of the specified type.
```css
p {
  color: gray;
}
```
**Use Case:** Style all paragraphs in an article.

---

### 2. Class Selector
Targets elements with a specific `class` attribute.
```css
.card {
  border: 1px solid #ddd;
  padding: 20px;
}
```
**HTML:**
```html
<div class="card">This is a card</div>
```
**Use Case:** Reusable components like cards, buttons, etc.

---

### 3. ID Selector
Targets a specific element using its `id` attribute.
```css
#main-title {
  font-size: 32px;
}
```
**HTML:**
```html
<h1 id="main-title">Welcome</h1>
```
**Use Case:** Unique elements like headers, footers.

---

## Grouping and Universal Selectors

### 1. Grouping Selector
Apply the same style to multiple elements.
```css
h1, h2, h3 {
  font-family: Arial, sans-serif;
}
```
**Use Case:** Style all heading levels consistently.

### 2. Universal Selector
Targets all elements.
```css
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}
```
**Use Case:** Reset default browser styles.

---

## Advanced Selectors

### 1. Descendant Selector
Targets elements inside another element.
```css
nav ul li {
  list-style: none;
}
```
**Use Case:** Style list items inside a navigation menu.

### 2. Child Selector (`>`)
Targets **direct children** of an element.
```css
div > p {
  color: green;
}
```
**Use Case:** Style paragraphs directly inside a `div`, not nested deeper.

### 3. Adjacent Sibling Selector (`+`)
Targets the **next sibling** element.
```css
h2 + p {
  margin-top: 0;
}
```
**Use Case:** Remove spacing right after headings.

### 4. General Sibling Selector (`~`)
Targets **all siblings** that follow an element.
```css
h2 ~ p {
  color: darkgray;
}
```
**Use Case:** Style all paragraphs after a heading.

---

## Pseudo-classes
Pseudo-classes define a special state of an element.

### :hover
```css
a:hover {
  color: red;
}
```
**Use Case:** Change link color on hover.

### :first-child
```css
li:first-child {
  font-weight: bold;
}
```
**Use Case:** Highlight the first item in a list.

### :nth-child(n)
```css
tr:nth-child(even) {
  background-color: #f9f9f9;
}
```
**Use Case:** Zebra-striped tables.

---

## Pseudo-elements
Used to style specific parts of an element.

### ::before
```css
p::before {
  content: "\2192 ";
  color: blue;
}
```
**Use Case:** Add a decorative arrow before paragraphs.

### ::after
```css
p::after {
  content: " *";
  color: red;
}
```
**Use Case:** Add a symbol or note at the end of an element.

---

## Summary Table
| Selector Type        | Syntax Example        | Use Case                            |
|----------------------|------------------------|--------------------------------------|
| Element              | `p {}`                | Style all paragraphs                 |
| Class                | `.btn {}`             | Style all buttons                    |
| ID                   | `#header {}`          | Style a unique header                |
| Grouping             | `h1, h2 {}`           | Apply same style to many elements   |
| Universal            | `* {}`                | Reset all elements                   |
| Descendant           | `div p {}`            | Paragraphs inside divs               |
| Child                | `ul > li {}`          | Direct list items                    |
| Adjacent Sibling     | `h1 + p {}`           | Paragraph right after heading        |
| General Sibling      | `h1 ~ p {}`           | All paragraphs after heading         |
| Pseudo-class         | `a:hover {}`          | Change state (hover, focus, etc.)   |
| Pseudo-element       | `p::before {}`        | Inject content before or after text |

---
# 4. Box Model & Spacing

## The CSS Box Model
Every HTML element is considered a box. The box model consists of:

```
+-------------------------------+
|           Margin             |
|  +-----------------------+   |
|  |       Border          |   |
|  |  +---------------+    |   |
|  |  |   Padding     |    |   |
|  |  | +----------+  |    |   |
|  |  | | Content  |  |    |   |
|  |  | +----------+  |    |   |
|  |  +---------------+    |   |
|  +-----------------------+   |
+-------------------------------+
```

### 1. Content
The actual content of the element (text, image, etc.)
```css
div {
  width: 200px;
  height: 100px;
}
```

### 2. Padding
Space between the content and the border.
```css
div {
  padding: 20px;
}
```

### 3. Border
Line that wraps around padding and content.
```css
div {
  border: 2px solid black;
}
```

### 4. Margin
Space outside the border.
```css
div {
  margin: 30px;
}
```

---

## box-sizing Property

### Default: `content-box`
- Padding and border are **added** to the defined width and height.

### Recommended: `border-box`
- Padding and border are **included** in the defined width and height.
```css
* {
  box-sizing: border-box;
}
```

---

## Real-world Example: Blog Card Layout

### HTML
```html
<div class="blog-card">
  <h3>Post Title</h3>
  <p>This is a short excerpt of the blog post...</p>
</div>
```

### CSS
```css
.blog-card {
  width: 300px;
  padding: 20px;
  margin: 15px;
  border: 1px solid #ccc;
  background-color: #fafafa;
  box-sizing: border-box;
}
```

**Explanation:**
- `padding`: adds space inside the card around the content
- `margin`: separates cards from each other
- `box-sizing: border-box`: makes sure card stays 300px wide *including* padding and border

---
# 5. Display and Positioning

## Display Property
Controls how elements are rendered in the document flow.

### 1. `block`
- Takes full width available
- Starts on a new line
```css
div {
  display: block;
}
```
**Example:** `<div>`, `<p>`, `<section>`

### 2. `inline`
- Takes only as much width as needed
- Stays in line with other content
```css
span {
  display: inline;
}
```
**Example:** `<span>`, `<a>`, `<strong>`

### 3. `inline-block`
- Like `inline` but respects width and height
```css
button {
  display: inline-block;
  width: 100px;
  height: 40px;
}
```

### 4. `none`
- Hides the element (not rendered in the layout)
```css
.modal {
  display: none;
}
```

### 5. `flex`
- Flexible box layout
```css
.container {
  display: flex;
  justify-content: space-between;
  align-items: center;
}
```
**Use Case:** Horizontal menus, grids, cards

### 6. `grid`
- Grid-based layout system
```css
.grid-container {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 20px;
}
```
**Use Case:** Dashboards, photo galleries

---

## Position Property
Controls how elements are positioned in the document.

### 1. `static` (default)
- Normal document flow
```css
div {
  position: static;
}
```

### 2. `relative`
- Positioned relative to its normal position
```css
div {
  position: relative;
  top: 10px;
  left: 20px;
}
```

### 3. `absolute`
- Positioned relative to the **nearest positioned ancestor**
```css
.box {
  position: absolute;
  top: 0;
  right: 0;
}
```

### 4. `fixed`
- Positioned relative to the **viewport**
```css
.back-to-top {
  position: fixed;
  bottom: 20px;
  right: 20px;
}
```
**Use Case:** Floating buttons, sticky toolbars

### 5. `sticky`
- Scrolls with the page until a threshold is reached
```css
header {
  position: sticky;
  top: 0;
  background-color: white;
  z-index: 10;
}
```
**Use Case:** Sticky navigation bars

---

## z-index
Defines the stacking order of positioned elements.
```css
.modal {
  position: fixed;
  z-index: 1000;
}
```
Higher `z-index` appears above lower ones.

---

## Real-world Examples

### Sticky Navigation
```css
nav {
  position: sticky;
  top: 0;
  background-color: #fff;
  z-index: 100;
}
```

### Floating Action Button
```css
.fab {
  position: fixed;
  bottom: 20px;
  right: 20px;
  background: #007bff;
  color: white;
  padding: 15px;
  border-radius: 50%;
  box-shadow: 0 4px 6px rgba(0,0,0,0.2);
  z-index: 100;
}
```

---

# 6. Flexbox (1D Layout)

Flexbox is a CSS layout model designed for arranging items in a single dimension (either row or column).

---

## Flex Container Properties
Apply `display: flex` to make an element a flex container.

### Example:
```css
.container {
  display: flex;
}
```

### 1. `flex-direction`
Defines the main axis.
```css
.container {
  flex-direction: row; /* row | row-reverse | column | column-reverse */
}
```

### 2. `justify-content`
Aligns items along the main axis.
```css
.container {
  justify-content: space-between; /* flex-start | center | space-around | space-evenly */
}
```

### 3. `align-items`
Aligns items along the cross axis.
```css
.container {
  align-items: center; /* flex-start | stretch | baseline | flex-end */
}
```

### 4. `flex-wrap`
Allows items to wrap to the next line.
```css
.container {
  flex-wrap: wrap; /* nowrap (default) | wrap | wrap-reverse */
}
```

### 5. `gap`
Adds space between items.
```css
.container {
  gap: 20px;
}
```

---

## Flex Item Properties

### 1. `flex-grow`
Defines how much an item will grow relative to others.
```css
.item {
  flex-grow: 1;
}
```

### 2. `flex-shrink`
Defines how much an item will shrink.
```css
.item {
  flex-shrink: 1;
}
```

### 3. `flex-basis`
Initial main size before growing or shrinking.
```css
.item {
  flex-basis: 200px;
}
```

### 4. `flex` (shorthand)
```css
.item {
  flex: 1 1 200px; /* grow shrink basis */
}
```

### 5. `align-self`
Override `align-items` for a specific item.
```css
.item {
  align-self: flex-end;
}
```

---

## Real-world Examples

### Horizontal Navigation Menu
```css
.navbar {
  display: flex;
  justify-content: space-between;
  align-items: center;
  background: #eee;
  padding: 10px 20px;
}
```

```html
<nav class="navbar">
  <div>Logo</div>
  <div>About</div>
  <div>Services</div>
  <div>Contact</div>
</nav>
```

### Pricing Table Layout
```css
.pricing {
  display: flex;
  justify-content: space-around;
  gap: 30px;
}

.card {
  flex: 1;
  padding: 20px;
  border: 1px solid #ccc;
  text-align: center;
}
```

```html
<div class="pricing">
  <div class="card">Basic</div>
  <div class="card">Standard</div>
  <div class="card">Premium</div>
</div>
```

---

# 7. CSS Grid (2D Layout)

CSS Grid is a layout system for creating two-dimensional layouts — both columns and rows.

---

## Grid Container Properties

### 1. `display: grid`
Enables grid layout on the container.
```css
.container {
  display: grid;
}
```

### 2. `grid-template-columns` & `grid-template-rows`
Defines columns and rows.
```css
.container {
  grid-template-columns: 1fr 2fr 1fr;
  grid-template-rows: 100px auto;
}
```

### 3. `gap`
Sets spacing between rows and columns.
```css
.container {
  gap: 20px; /* or use row-gap and column-gap separately */
}
```

### 4. `grid-template-areas`
Defines named layout areas.
```css
.container {
  grid-template-areas:
    "header header"
    "sidebar content"
    "footer footer";
}
```

### 5. `justify-items` and `align-items`
Align grid items within their cells.
```css
.container {
  justify-items: center;
  align-items: start;
}
```

---

## Grid Item Properties

### 1. `grid-column` & `grid-row`
Controls where the item starts and ends.
```css
.item1 {
  grid-column: 1 / 3;
  grid-row: 1 / 2;
}
```

### 2. `grid-area`
Assigns an item to a named area.
```css
.header {
  grid-area: header;
}
```

---

## Real-world Examples

### Dashboard Layout
```css
.dashboard {
  display: grid;
  grid-template-areas:
    "header header"
    "sidebar main"
    "footer footer";
  grid-template-columns: 250px 1fr;
  grid-template-rows: auto 1fr auto;
  gap: 10px;
}

.header { grid-area: header; }
.sidebar { grid-area: sidebar; }
.main { grid-area: main; }
.footer { grid-area: footer; }
```

```html
<div class="dashboard">
  <div class="header">Header</div>
  <div class="sidebar">Sidebar</div>
  <div class="main">Main Content</div>
  <div class="footer">Footer</div>
</div>
```

### Portfolio Gallery
```css
.gallery {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(250px, 1fr));
  gap: 20px;
}

.gallery-item {
  border: 1px solid #ccc;
  padding: 10px;
  background: #f9f9f9;
}
```

```html
<div class="gallery">
  <div class="gallery-item">Project 1</div>
  <div class="gallery-item">Project 2</div>
  <div class="gallery-item">Project 3</div>
  <!-- Add more items as needed -->
</div>
```

---

# 8. Typography and Fonts

Typography in CSS involves styling the text to improve readability, hierarchy, and design aesthetics.

---

## Font Properties

### 1. `font-family`
Specifies the typeface.
```css
body {
  font-family: 'Roboto', Arial, sans-serif;
}
```

### 2. `font-size`
Sets the size of the font.
```css
h1 {
  font-size: 32px;
}
```

### 3. `line-height`
Controls the spacing between lines of text.
```css
p {
  line-height: 1.6;
}
```

### 4. `letter-spacing`
Adjusts space between characters.
```css
h2 {
  letter-spacing: 1px;
}
```

---

## Using Google Fonts

### 1. Import via `<link>` in HTML
```html
<link href="https://fonts.googleapis.com/css2?family=Roboto&display=swap" rel="stylesheet">
```

### 2. Use in CSS
```css
body {
  font-family: 'Roboto', sans-serif;
}
```

---

## Real-World Examples

### Blog Article Styling
```css
.article p {
  font-family: 'Merriweather', serif;
  font-size: 18px;
  line-height: 1.8;
  color: #333;
}
```

### Product Description
```css
.product-description {
  font-family: 'Open Sans', sans-serif;
  font-size: 16px;
  letter-spacing: 0.5px;
  line-height: 1.5;
  color: #444;
}
```

---

# 9. Backgrounds and Images

CSS allows you to style background colors, images, and gradients to enhance layout and visuals.

---

## Background Properties

### 1. `background-color`
Sets the background color.
```css
body {
  background-color: #f0f0f0;
}
```

### 2. `background-image`
Applies a background image.
```css
.hero {
  background-image: url('hero.jpg');
}
```

### 3. `background-size`
Defines how the background image is scaled.
```css
.hero {
  background-size: cover; /* or contain */
}
```

### 4. `background-repeat`
Controls the repetition of the background image.
```css
.hero {
  background-repeat: no-repeat;
}
```

### 5. `background-position`
Sets the position of the background image.
```css
.hero {
  background-position: center;
}
```

### Shorthand
```css
.hero {
  background: url('hero.jpg') center/cover no-repeat;
}
```

---

## Gradients

### 1. Linear Gradient
```css
.gradient-box {
  background: linear-gradient(to right, #ff7e5f, #feb47b);
}
```

### 2. Radial Gradient
```css
.gradient-box {
  background: radial-gradient(circle, #ff7e5f, #feb47b);
}
```

---

## Real-World Example: Hero Section with Overlay

```html
<div class="hero">
  <div class="overlay">
    <h1>Welcome to Our Site</h1>
    <p>Your success starts here</p>
  </div>
</div>
```

```css
.hero {
  background-image: url('hero.jpg');
  background-size: cover;
  background-position: center;
  height: 100vh;
  position: relative;
  color: white;
}

.overlay {
  background-color: rgba(0, 0, 0, 0.5);
  position: absolute;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  display: flex;
  flex-direction: column;
  justify-content: center;
  align-items: center;
  text-align: center;
}
```

---
# 10. Transitions and Animations

CSS provides powerful tools to animate and transition elements for enhanced user experiences.

---

## Transitions
Enable smooth changes between property values.

### Syntax
```css
selector {
  transition: property duration timing-function delay;
}
```

### Example: Button Hover Effect
```css
.button {
  background-color: #3498db;
  color: white;
  padding: 10px 20px;
  transition: background-color 0.3s ease;
}

.button:hover {
  background-color: #2980b9;
}
```

---

## Transformations
Used to scale, rotate, skew, or move elements.

### Example
```css
.card:hover {
  transform: scale(1.05);
  transition: transform 0.3s ease;
}
```

---

## Animations with `@keyframes`
Allows you to define custom animations.

### Syntax
```css
@keyframes slideIn {
  from {
    transform: translateX(-100%);
    opacity: 0;
  }
  to {
    transform: translateX(0);
    opacity: 1;
  }
}

.element {
  animation: slideIn 1s ease forwards;
}
```

---

## Real-World Use Cases

### 1. Hover Effects
```css
.nav-link {
  transition: color 0.3s;
}

.nav-link:hover {
  color: crimson;
}
```

### 2. Modal Transitions
```css
.modal {
  opacity: 0;
  transform: scale(0.9);
  transition: opacity 0.3s, transform 0.3s;
}

.modal.show {
  opacity: 1;
  transform: scale(1);
}
```

### 3. Loaders
```css
@keyframes spin {
  to {
    transform: rotate(360deg);
  }
}

.loader {
  width: 40px;
  height: 40px;
  border: 4px solid #ccc;
  border-top-color: #333;
  border-radius: 50%;
  animation: spin 1s linear infinite;
}
```

---
# 11. Media Queries and Responsive Design

Responsive design ensures that your website looks good on all devices (desktops, tablets, phones).

---

## Media Queries
Media queries allow you to apply CSS rules conditionally based on screen size, orientation, and resolution.

### Syntax
```css
@media (condition) {
  /* CSS rules */
}
```

### Example: Basic Media Query
```css
body {
  background-color: white;
}

@media (max-width: 600px) {
  body {
    background-color: lightgray;
  }
}
```

---

## Breakpoints for Different Screens
Common breakpoints used in responsive design:

| Device          | Max Width   |
|----------------|-------------|
| Mobile         | 600px       |
| Tablet         | 768px       |
| Laptop         | 992px       |
| Desktop        | 1200px      |

---

## Mobile-First Approach
Start designing for the smallest screens first, then add styles for larger screens.

### Example
```css
.card {
  width: 100%;
  padding: 10px;
}

@media (min-width: 768px) {
  .card {
    width: 48%;
  }
}

@media (min-width: 992px) {
  .card {
    width: 30%;
  }
}
```

---

## Real-World Example: Responsive Card Grid

### HTML
```html
<div class="grid">
  <div class="card">Card 1</div>
  <div class="card">Card 2</div>
  <div class="card">Card 3</div>
</div>
```

### CSS
```css
.grid {
  display: flex;
  flex-wrap: wrap;
  gap: 20px;
}

.card {
  flex: 1 1 100%;
  background: #f4f4f4;
  padding: 20px;
  box-shadow: 0 0 5px rgba(0,0,0,0.1);
}

@media (min-width: 768px) {
  .card {
    flex: 1 1 48%;
  }
}

@media (min-width: 1024px) {
  .card {
    flex: 1 1 30%;
  }
}
```

---

# 12. CSS Variables and Custom Properties

CSS variables (custom properties) make your styles more maintainable and flexible.

---

## Declaring Variables
Variables are defined within a selector using `--` prefix.

### Syntax
```css
:root {
  --primary-color: #3498db;
  --padding: 20px;
}
```

`:root` is a pseudo-class that targets the highest-level parent of the document (typically `html`). This makes your variables globally accessible.

---

## Using Variables
Use `var(--variable-name)` to apply the variable.

### Example
```css
.button {
  background-color: var(--primary-color);
  padding: var(--padding);
  color: white;
}
```

---

## Real-World Example: Light/Dark Theme

### HTML
```html
<body class="light-theme">
  <button class="toggle-btn">Toggle Theme</button>
  <div class="card">This is a card</div>
</body>
```

### CSS
```css
:root {
  --bg-color: #ffffff;
  --text-color: #333333;
  --card-bg: #f4f4f4;
}

.light-theme {
  --bg-color: #ffffff;
  --text-color: #333333;
  --card-bg: #f4f4f4;
}

.dark-theme {
  --bg-color: #1e1e1e;
  --text-color: #f4f4f4;
  --card-bg: #2c2c2c;
}

body {
  background-color: var(--bg-color);
  color: var(--text-color);
  transition: all 0.3s ease;
}

.card {
  background: var(--card-bg);
  padding: 20px;
  margin-top: 10px;
}
```

### JavaScript (Toggle Logic)
```js
document.querySelector('.toggle-btn').addEventListener('click', () => {
  document.body.classList.toggle('dark-theme');
  document.body.classList.toggle('light-theme');
});
```

---
# 13. Organizing CSS Code

Writing organized CSS improves readability, reusability, and maintainability.

---

## DRY Principle (Don't Repeat Yourself)
Avoid repeating the same CSS rules.

### Bad Example
```css
.card {
  padding: 20px;
  margin: 10px;
  border-radius: 8px;
}

.box {
  padding: 20px;
  margin: 10px;
  border-radius: 8px;
}
```

### Good Example (Use a Utility Class)
```css
.common-style {
  padding: 20px;
  margin: 10px;
  border-radius: 8px;
}
```
```html
<div class="card common-style">...</div>
<div class="box common-style">...</div>
```

---

## Reusable Utility Classes
Utility classes are single-purpose and reusable.

### Example
```css
.mt-1 { margin-top: 10px; }
.p-2 { padding: 20px; }
.text-center { text-align: center; }
```

### Usage
```html
<div class="card mt-1 p-2 text-center">Reusable Card</div>
```

---

## Naming Conventions: BEM
**BEM** (Block Element Modifier) is a popular naming convention to structure CSS classes.

### Syntax
```
.block {}
.block__element {}
.block--modifier {}
```

### Example
```css
.button {}
.button__icon {}
.button--primary {}
```
```html
<button class="button button--primary">
  <span class="button__icon">🔍</span> Search
</button>
```

**Block** – The component name

**Element** – A part of the block, e.g., icon in a button

**Modifier** – A variation of the block (color, size, etc.)

---

## Best Practices Summary
- Keep CSS modular and reusable
- Use utility classes for repetitive styles
- Follow naming conventions like BEM
- Group related styles together
- Comment sections for clarity

---

# 13. Organizing CSS Code

Writing organized CSS improves readability, reusability, and maintainability.

---

## DRY Principle (Don't Repeat Yourself)
Avoid repeating the same CSS rules.

### Bad Example
```css
.card {
  padding: 20px;
  margin: 10px;
  border-radius: 8px;
}

.box {
  padding: 20px;
  margin: 10px;
  border-radius: 8px;
}
```

### Good Example (Use a Utility Class)
```css
.common-style {
  padding: 20px;
  margin: 10px;
  border-radius: 8px;
}
```
```html
<div class="card common-style">...</div>
<div class="box common-style">...</div>
```

---

## Reusable Utility Classes
Utility classes are single-purpose and reusable.

### Example
```css
.mt-1 { margin-top: 10px; }
.p-2 { padding: 20px; }
.text-center { text-align: center; }
```

### Usage
```html
<div class="card mt-1 p-2 text-center">Reusable Card</div>
```

---

## Naming Conventions: BEM
**BEM** (Block Element Modifier) is a popular naming convention to structure CSS classes.

### Syntax
```
.block {}
.block__element {}
.block--modifier {}
```

### Example
```css
.button {}
.button__icon {}
.button--primary {}
```
```html
<button class="button button--primary">
  <span class="button__icon">🔍</span> Search
</button>
```

**Block** – The component name

**Element** – A part of the block, e.g., icon in a button

**Modifier** – A variation of the block (color, size, etc.)

---

## Best Practices Summary
- Keep CSS modular and reusable
- Use utility classes for repetitive styles
- Follow naming conventions like BEM
- Group related styles together
- Comment sections for clarity

---

# 14. CSS Frameworks (Introduction)

CSS frameworks speed up development with pre-written classes and components.

---

## Bootstrap Basics
Bootstrap is a popular, component-rich framework based on a 12-column grid system.

### Key Features
- Predefined responsive grid
- Built-in UI components (buttons, cards, modals)
- Utility classes for spacing, text, etc.

### Example
```html
<link rel="stylesheet" href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.0/dist/css/bootstrap.min.css">

<div class="container">
  <div class="row">
    <div class="col-md-6">
      <button class="btn btn-primary">Click Me</button>
    </div>
  </div>
</div>
```

---

## Tailwind CSS Basics
Tailwind CSS is a utility-first framework that promotes writing custom designs with utility classes.

### Key Features
- Atomic classes for each CSS property
- Highly customizable
- Encourages consistent design without writing custom CSS

### Example
```html
<script src="https://cdn.tailwindcss.com"></script>

<div class="p-4 bg-gray-100 text-center">
  <h2 class="text-xl font-bold text-blue-600">Tailwind Card</h2>
  <p class="text-sm text-gray-700">Responsive, utility-based styling</p>
</div>
```

---

## When and Why to Use a Framework

### Use a Framework When:
- You need to build layouts quickly
- You want responsive design out of the box
- You aim to follow best practices without reinventing the wheel

### Choose Bootstrap if:
- You prefer pre-built components (buttons, navbars, modals)

### Choose Tailwind if:
- You want full control over design
- You prefer utility-first workflow
- You are building a custom UI from scratch

---

# 13. Organizing CSS Code

Writing organized CSS improves readability, reusability, and maintainability.

---

## DRY Principle (Don't Repeat Yourself)
Avoid repeating the same CSS rules.

### Bad Example
```css
.card {
  padding: 20px;
  margin: 10px;
  border-radius: 8px;
}

.box {
  padding: 20px;
  margin: 10px;
  border-radius: 8px;
}
```

### Good Example (Use a Utility Class)
```css
.common-style {
  padding: 20px;
  margin: 10px;
  border-radius: 8px;
}
```
```html
<div class="card common-style">...</div>
<div class="box common-style">...</div>
```

---

## Reusable Utility Classes
Utility classes are single-purpose and reusable.

### Example
```css
.mt-1 { margin-top: 10px; }
.p-2 { padding: 20px; }
.text-center { text-align: center; }
```

### Usage
```html
<div class="card mt-1 p-2 text-center">Reusable Card</div>
```

---

## Naming Conventions: BEM
**BEM** (Block Element Modifier) is a popular naming convention to structure CSS classes.

### Syntax
```
.block {}
.block__element {}
.block--modifier {}
```

### Example
```css
.button {}
.button__icon {}
.button--primary {}
```
```html
<button class="button button--primary">
  <span class="button__icon">🔍</span> Search
</button>
```

**Block** – The component name

**Element** – A part of the block, e.g., icon in a button

**Modifier** – A variation of the block (color, size, etc.)

---

## Best Practices Summary
- Keep CSS modular and reusable
- Use utility classes for repetitive styles
- Follow naming conventions like BEM
- Group related styles together
- Comment sections for clarity

---

# 14. CSS Frameworks (Introduction)

CSS frameworks speed up development with pre-written classes and components.

---

## Bootstrap Basics
Bootstrap is a popular, component-rich framework based on a 12-column grid system.

### Key Features
- Predefined responsive grid
- Built-in UI components (buttons, cards, modals)
- Utility classes for spacing, text, etc.

### Example
```html
<link rel="stylesheet" href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.0/dist/css/bootstrap.min.css">

<div class="container">
  <div class="row">
    <div class="col-md-6">
      <button class="btn btn-primary">Click Me</button>
    </div>
  </div>
</div>
```

---

## Tailwind CSS Basics
Tailwind CSS is a utility-first framework that promotes writing custom designs with utility classes.

### Key Features
- Atomic classes for each CSS property
- Highly customizable
- Encourages consistent design without writing custom CSS

### Example
```html
<script src="https://cdn.tailwindcss.com"></script>

<div class="p-4 bg-gray-100 text-center">
  <h2 class="text-xl font-bold text-blue-600">Tailwind Card</h2>
  <p class="text-sm text-gray-700">Responsive, utility-based styling</p>
</div>
```

---

## When and Why to Use a Framework

### Use a Framework When:
- You need to build layouts quickly
- You want responsive design out of the box
- You aim to follow best practices without reinventing the wheel

### Choose Bootstrap if:
- You prefer pre-built components (buttons, navbars, modals)

### Choose Tailwind if:
- You want full control over design
- You prefer utility-first workflow
- You are building a custom UI from scratch

---

# 15. CSS Debugging Tools

Inspecting and fixing style issues quickly is an essential part of CSS development.

---

## Using Browser DevTools
Every modern browser provides developer tools to inspect and debug CSS.

### Open DevTools
- Right-click on an element → Inspect
- Or press `F12` or `Ctrl+Shift+I` / `Cmd+Opt+I`

### What You Can Do:
- View computed styles and applied CSS rules
- Toggle or modify styles in real-time
- View layout dimensions (box model)
- Simulate screen sizes and devices
- Inspect CSS variables, transitions, and animations

---

## Identifying Layout Issues
Use the **Layout** or **Computed** tabs to detect:
- Overflows
- Misaligned elements
- Incorrect box model usage

### Common Fixes
- Adjust margins/padding
- Use `box-sizing: border-box`
- Apply Flexbox/Grid for alignment

---

## Tips for Debugging CSS
- Use `outline: 1px solid red;` to visualize element boundaries
- Temporarily disable conflicting rules in DevTools
- Use `!important` sparingly, only for overrides
- Keep your CSS modular and scoped to avoid conflicts

---



