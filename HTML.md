# 📘 1. Introduction to HTML

## 💡 What is HTML?

HTML stands for **HyperText Markup Language**.  
It is the **standard language** used to create and design **web pages**.

- **HyperText**: Text with links (hyperlinks) to other pages or content.
- **Markup Language**: Uses tags to define elements within a document.

---

## 📄 Structure of an HTML Document

Here's the [basic structure](https://github.com/rkb-sdet/WebDev/blob/main/HTML/001_IntroductionToHTML/BasicStructure.html) of every HTML file:

```html
<!DOCTYPE html>
<html>
  <head>
    <title>My First HTML Page</title>
  </head>
  <body>
    <h1>Hello, World!</h1>
    <p>This is my first HTML page.</p>
  </body>
</html>
```
Output: 
<img width="460" height="260" alt="image" src="https://github.com/user-attachments/assets/9ff080a2-f146-4f03-a4ad-8a2595daf126" />


### Explanation:
- `<!DOCTYPE html>` → Declares the document type (HTML5).
- `<html>` → Root element of the HTML document.
- `<head>` → Metadata (not shown on page): title, styles, scripts.
- `<title>` → Title of the web page (shown in browser tab).
- `<body>` → Visible content of the web page.

---

## 🍿 HTML Tags, Elements, and Attributes

### ✅ Tags
- Tags are the building blocks of HTML.
- Example: `<p>` is a tag for paragraphs.

```html
<p>This is a paragraph.</p>
```

### ✅ Elements
- An **element** is everything from the opening tag to the closing tag.

```html
<h1>Welcome!</h1> <!-- This is an H1 element -->
```

### ✅ Attributes
- Provide **extra information** about elements.
- Always written inside the opening tag.

```html
<img src="cat.jpg" alt="A cute cat" width="200">
```

- `src`: Source of the image
- `alt`: Alternate text
- `width`: Width of image in pixels

---

## 📌 Notes
- HTML is **not case-sensitive**, but **lowercase is recommended**.
- Indentation is optional but helps in readability.
- Every opening tag should have a corresponding closing tag (except self-closing tags like `<img>`, `<br>`, etc.).

---

## 🧠 Practice Time!

> ### Create a basic HTML page with:
- A title: “My Web Page”
- A heading: “Welcome to My Website”
- A paragraph introducing yourself

**Assignment1:**
```html
<!DOCTYPE html5>
<html>
    <head>
        <title>My Web Page</title>
    </head>
    <body>
        <h2>Welcome to my website</h2>
        <p>Hi, My name is Rohit. I belongs to Kanpur, and I am a software test engineer.</p>
    </body>
</html>
```

Output: <img width="554" height="210" alt="image" src="https://github.com/user-attachments/assets/50b83c2a-0488-48ba-b9cb-b12b25540227" />


> ### Identify and label the tags, elements, and attributes in your code.
**Answer: **
#### **Tags** <br/>
Tags are the parts between < >. <br />
Examples from the code: <br />
`<html>`, `</html>`
`<head>`, `<body>`, `<title>`, `<h2>`, `<p>`

#### **Elements** <br />
Elements = Opening tag + Content + Closing tag <br/>

#### Examples:
- ```<title>My Web Page</title>``` → title element
- ```<h2>Welcome to my website</h2>``` → heading element
- ```<p>Hi, My name is Rohit...</p>``` → paragraph element

#### **Attributes** <br />
Your current code does not include any attributes yet.
But here's how you would add some:
```html
<p id="intro" style="color:blue;">Hi, I'm Rohit...</p>
```
```id="intro"``` → attribute id with value "intro"
```style="color:blue;"``` → attribute style with inline CSS


---

## 🖚 Summary

- HTML = HyperText Markup Language
- HTML defines the structure of web pages
- Core components: tags, elements, and attributes
- HTML documents follow a specific structure with `<!DOCTYPE html>` and root `<html>` tags

---

# 🔢 2. Basic HTML Elements

This section covers the most commonly used HTML elements to structure content: headings, paragraphs, line breaks, horizontal lines, and comments.

---

## ⬆️ Headings (`<h1>` to `<h6>`)

HTML provides 6 levels of headings:

Example: [headingExercise.html](https://github.com/rkb-sdet/WebDev/blob/main/HTML/002_BasicHTMLElements/Headings.html)
```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Heading Exercise</title>
</head>
<body>
    <h1>This is heading 1</h1>
    <h2>This is heading 2</h2>
    <h3>This is heading 3</h3>
    <h4>This is heading 4</h4>
    <h5>This is heading 5</h5>
    <h6>This is heading 6</h6>
</body>
</html>
```
Output: 
<img width="548" height="326" alt="image" src="https://github.com/user-attachments/assets/9bd29847-9268-46ec-84e5-748108f281d4" />


### ✅ Notes:
- `<h1>` is the **largest** and most important.
- `<h6>` is the **smallest**.
- Use headings to organize your content in a semantic way.
- Only one `<h1>` per page is recommended (usually for the page title).

---

## 🔍 Paragraphs (`<p>`)

Paragraphs are used to define blocks of text:

```html
<p>This is a paragraph of text.</p>
```

[paragraph.html](https://github.com/rkb-sdet/WebDev/blob/main/HTML/002_BasicHTMLElements/Paragraph.html)

Output: 
<img width="980" height="130" alt="image" src="https://github.com/user-attachments/assets/5420ff6e-fc1d-47d7-94e7-82a2e596e6ff" />


### ✅ Notes:
- Browsers add spacing (margin) above and below paragraphs by default.
- Paragraphs automatically wrap text onto new lines.

---

## 🔊 Line Breaks (`<br>`) and Horizontal Lines (`<hr>`) 

### Line Break `<br>`
Creates a **line break** within the same paragraph.

```html
<p>This is line one.<br>This is line two.</p>
```

- `<br>` is a **self-closing tag** (no need for a closing tag).

[breakline.html](https://github.com/rkb-sdet/WebDev/blob/main/HTML/002_BasicHTMLElements/breakline.html)
```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>break line</title>
</head>
<body>
    <p>Lorem ipsum dolor sit amet consectetur, adipisicing elit. Animi qui ut corrupti eius, <br /> praesentium molestiae temporibus? Obcaecati dolorem nesciunt, vitae vel esse fugiat nihil debitis impedit delectus hic sed nobis.</p>
</body>
</html>
```
Output: 
<img width="950" height="132" alt="image" src="https://github.com/user-attachments/assets/62ccbea0-4de6-4579-a764-e2a8de7f808e" />



### Horizontal Line `<hr>`
Inserts a **horizontal rule** (divider) between sections.

```html
<p>Above the line</p>
<hr>
<p>Below the line</p>
```

- `<hr>` is also a self-closing tag.
- It is often used to separate content visually.

---

[horizontalLine.html](https://github.com/rkb-sdet/WebDev/blob/main/HTML/002_BasicHTMLElements/horizontalLine.html)
```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>break line</title>
</head>
<body>
    <p>Lorem ipsum dolor sit amet consectetur, adipisicing elit. Animi qui ut corrupti eius, <br /> praesentium molestiae temporibus? Obcaecati dolorem nesciunt, vitae vel esse fugiat nihil debitis impedit delectus hic sed nobis.</p>
    <hr>
    <p>Lorem ipsum dolor sit amet consectetur adipisicing elit. Minima perspiciatis quos sapiente voluptates hic perferendis laborum recusandae nesciunt iste beatae adipisci, culpa numquam deleniti ipsa laudantium iure nisi aut? Aperiam eum dolore veritatis omnis exercitationem non, repellendus fugit! Ratione, eum.</p>

</body>
</html>
```

Output: 
<img width="1340" height="206" alt="image" src="https://github.com/user-attachments/assets/4e6ff9aa-eafa-4c14-8d04-1e0dea328746" />

## 💬 Comments (`<!-- -->`)

Comments are ignored by the browser and are used to leave notes in the code:

```html
<!-- This is a comment -->
<p>This is visible content.</p>
<!-- TODO: Add more sections here -->
```

[CommentExercise](https://github.com/rkb-sdet/WebDev/blob/main/HTML/002_BasicHTMLElements/comments.html)
```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>break line</title>
</head>
<body>
    <!-- This is single line comment -->
     
    <p>Lorem ipsum dolor sit amet consectetur, adipisicing elit. Animi qui ut corrupti eius, <br /> praesentium molestiae temporibus? Obcaecati dolorem nesciunt, vitae vel esse fugiat nihil debitis impedit delectus hic sed nobis.</p>
    
    <!-- And This 
    is 
    Multiline
    Comment -->
</body>
</html>
```

### ✅ Notes:
- Helpful for reminders or explanations within your HTML.
- They **do not appear** on the web page.

---

## 🚀 Practice Time!

1. Create an HTML page with all 6 heading levels.
2. Add 2 paragraphs about yourself.
3. Use `<br>` to split a paragraph into two lines.
4. Add an `<hr>` between two paragraphs.
5. Insert at least two HTML comments.

---

## 🔄 Summary

| Element | Purpose                      |
|---------|------------------------------|
| `<h1>`-`<h6>` | Headings from large to small |
| `<p>`   | Paragraphs                    |
| `<br>`  | Line break                   |
| `<hr>`  | Horizontal line/divider       |
| `<!-- -->` | Comment (invisible in browser) |

---

# 🖋️ 3. Text Formatting in HTML

Text formatting tags help you style and present text content in meaningful ways. These tags are mostly inline-level elements.

## ✨ Bold, Italic, Underline

### Bold Text `<b>` or `<strong>`
```html
<p>This is <b>bold</b> text.</p>
```
- `<b>`: Makes text bold.
- `<strong>`: Bold + semantic importance.

### Italic Text `<i>` or `<em>`
```html
<p>This is <i>italic</i> text.</p>
```
- `<i>`: Italicizes text.
- `<em>`: Emphasizes text (italic + meaning).

### Underlined Text `<u>`
```html
<p>This is <u>underlined</u> text.</p>
```
- `<u>`: Underlines the text (not semantic).

## ⁻ Superscript & ₂ Subscript

### Superscript `<sup>`
```html
<p>Area = a<sup>2</sup></p>
```
- Makes text appear above the baseline.

### Subscript `<sub>`
```html
<p>H<sub>2</sub>O is water.</p>
```
- Makes text appear below the baseline.

## 📖 Highlighting Text `<mark>`
```html
<p>Don't forget to <mark>study HTML</mark> daily!</p>
```
- `<mark>`: Highlights text with a yellow background by default.

---

## 📄 Preformatted Text `<pre>`
```html
<pre>
  This text
    preserves
      spaces & line breaks.
</pre>
```
- `<pre>` displays text exactly as written in the code.
- Useful for displaying code or ASCII art.

## 🚀 Practice Time!

1. Write a sentence and use `<b>`, `<i>`, and `<u>` within it.
2. Show a math formula using `<sup>`.
3. Write a chemical formula using `<sub>`.
4. Highlight a motivational quote with `<mark>`.
5. Use `<pre>` to show a short poem or code snippet.

**[Program](https://github.com/rkb-sdet/WebDev/blob/main/HTML/003_TextFormatting/Assignment.html)**
```html
<!DOCTYPE html>
<html>
<head>
    <title>HTML Elements Demo</title>
    <meta charset="UTF-8">
</head>
<body>
    <!-- 1. Sentence with <b>, <i>, and <u> -->
    <h3>1. Sentence with &lt;b&gt;, &lt;i&gt;, and &lt;u&gt;:</h3>
    <p>
        This is a <b>bold</b>, <i>italic</i>, and <u>underlined</u> sentence.
    </p>

    <!-- 2. Math formula using <sup> -->
    <h3>2. Math formula using &lt;sup&gt;:</h3>
    <p>
        The area of a square is given by A = a<sup>2</sup>.
    </p>

    <!-- 3. Chemical formula using <sub> -->
    <h3>3. Chemical formula using &lt;sub&gt;:</h3>
    <p>
        Water has the chemical formula H<sub>2</sub>O.
    </p>

    <!-- 4. Motivational quote with <mark> -->
    <h3>4. Motivational quote with &lt;mark&gt;:</h3>
    <p>
        <mark>The only way to do great work is to love what you do.</mark>
    </p>

    <!-- 5. Short code snippet within <pre> -->
    <h3>5. Short code snippet using &lt;pre&gt;:</h3>
    <pre>
public class HelloWorld {
    public static void main(String[] args) {
        System.out.println("Hello, World!");
    }
}
    </pre>
</body>
</html>

```


## 🔄 Summary

| Tag     | Purpose                    |
|----------|-----------------------------|
| `<b>`    | [Bold text](https://github.com/rkb-sdet/WebDev/blob/main/HTML/003_TextFormatting/Bold.html)                   |
| `<i>`    | [Italic text ](https://github.com/rkb-sdet/WebDev/blob/main/HTML/003_TextFormatting/Italic.html)               |
| `<u>`    | [Underlined text ](https://github.com/rkb-sdet/WebDev/blob/main/HTML/003_TextFormatting/Underline.html)            |
| `<sup>`  | [Superscript (above line)](https://github.com/rkb-sdet/WebDev/blob/main/HTML/003_TextFormatting/SuperScript.html)    |
| `<sub>`  | [Subscript (below line)](https://github.com/rkb-sdet/WebDev/blob/main/HTML/003_TextFormatting/SubScript.html)      |
| `<mark>` | [Highlighted text](https://github.com/rkb-sdet/WebDev/blob/main/HTML/003_TextFormatting/HighlightText.html)          |
| `<pre>`  | [Preformatted block of text](https://github.com/rkb-sdet/WebDev/blob/main/HTML/003_TextFormatting/PreformattedText.html)  |

---

# 📌 4. HTML Links

Links (or hyperlinks) connect web pages and resources. The `<a>` (anchor) tag is used to define them.

---

## 🔗 Anchor Tag `<a>`

```html
<a href="https://www.example.com">Visit Example</a>
```

### ✅ Explanation:
- `<a>`: Defines the link.
- `href`: Specifies the URL (required).
- The text between `<a>` and `</a>` is clickable.

## 🗺️ Absolute vs Relative URLs

### Absolute URL:
Points to a full web address (external site).
```html
<a href="https://www.google.com">Google</a>
```

### Relative URL:
Points to a file or page within your own website.
```html
<a href="about.html">About Us</a>
```

### ✅ When to use:
- Use **absolute URLs** for external links.
- Use **relative URLs** for internal navigation.

## 🔐 `target` Attribute

The `target` attribute defines **where** to open the link.

```html
<a href="https://openai.com" target="_blank">OpenAI</a>
```

| Value       | Behavior                          |
|-------------|-----------------------------------|
| `_self`     | Opens in the **same** tab (default) |
| `_blank`    | Opens in a **new** tab             |
| `_parent`   | Opens in parent frame              |
| `_top`      | Opens in full body of the window   |

## 🚀 Practice Time!

1. Create a link to `https://www.wikipedia.org` that opens in a new tab.
2. Link to a local file named `contact.html`.
3. Add a link inside a paragraph.
4. Experiment with `_blank` and `_self` targets.

## 🔄 Summary

| Concept            | Example                                          |
|--------------------|--------------------------------------------------|
| [Anchor Tag](https://github.com/rkb-sdet/WebDev/blob/main/HTML/004_HTMLLinks/AnchorTag.html)         | `<a href="url">Link Text</a>`                   |
| [Absolute URL](https://github.com/rkb-sdet/WebDev/blob/main/HTML/004_HTMLLinks/AbsoluteURL.html)       | `https://...`                                   |
| [Relative URL](https://github.com/rkb-sdet/WebDev/blob/main/HTML/004_HTMLLinks/RelativeURL.html)     | `about.html`, `folder/page.html`                |
| [Target](https://github.com/rkb-sdet/WebDev/blob/main/HTML/004_HTMLLinks/Target.html) | Opens link in new tab                            |

---

# 🌄 5. HTML Images

Images are added to web pages using the `<img>` tag. They make content more engaging and visual.

---

## 📸 Image Tag `<img>`

```html
<img src="cat.jpg" alt="A cute cat">
```

### ✅ Explanation:
- `<img>`: Self-closing tag to display an image.
- `src`: (Required) The path to the image file.
- `alt`: (Required) Describes the image if it can't be loaded.

---

## ⚖️ Attributes: `alt`, `width`, `height`

### `alt` (Alternative Text)
Provides a description of the image:
```html
<img src="logo.png" alt="Company Logo">
```
- Shown if the image fails to load.
- Used by screen readers for accessibility.

### `width` and `height`
Set the size of the image (in pixels or %):
```html
<img src="pic.jpg" alt="Sample" width="200" height="100">
```
- You can use either or both.
- Responsive designs often use percentages or CSS.

---

## 🔗 Linking Images
Make an image clickable using the `<a>` tag:

```html
<a href="https://example.com">
  <img src="banner.jpg" alt="Visit Example">
</a>
```

- This wraps the image inside a link.
- Clicking the image takes the user to the given URL.

---

## 🚀 Practice Time!

1. Add an image of your favorite animal using `<img>`.
2. Set the `alt`, `width`, and `height` attributes.
3. Make that image a link to a related website.
4. Try breaking the `src` on purpose and see how `alt` behaves.

---

## 🔄 Summary

| Attribute | Description                        |
|-----------|------------------------------------|
| `src`     | Path to the image file              |
| `alt`     | Alternative text for the image      |
| `width`   | Image width (in px or %)            |
| `height`  | Image height (in px or %)           |

- `<img>` is a self-closing tag.
- Images can be clickable using `<a>` around `<img>`.

---

# 📃 6. HTML Lists

Lists are used to group related items. HTML provides three types of lists:
- Unordered lists
- Ordered lists
- Description lists

---

## • Unordered Lists `<ul>`
Used when the order **doesn't matter** (bullets by default).

```html
<ul>
  <li>HTML</li>
  <li>CSS</li>
  <li>JavaScript</li>
</ul>
```

### ✅ Explanation:
- `<ul>`: Unordered list container.
- `<li>`: List item.

---

## 1⃣ Ordered Lists `<ol>`
Used when the order **does matter** (numbers by default).

```html
<ol>
  <li>Wake up</li>
  <li>Brush teeth</li>
  <li>Eat breakfast</li>
</ol>
```

### ✅ Attributes:
- `type` — Changes numbering style (e.g., `type="A"`, `type="i"`).
- `start` — Defines the starting number.

Example:
```html
<ol type="A" start="3">
  <li>Item 1</li>
  <li>Item 2</li>
</ol>
```

---

## 📄 Description Lists `<dl>`
Used for pairs of **terms and descriptions**.

```html
<dl>
  <dt>HTML</dt>
  <dd>A markup language for web pages</dd>
  <dt>CSS</dt>
  <dd>Styles the web page layout and design</dd>
</dl>
```

### ✅ Explanation:
- `<dl>`: Description list container.
- `<dt>`: Term (e.g., HTML)
- `<dd>`: Description of the term

---

## 🚀 Practice Time!

1. Create an unordered list of your hobbies.
2. Make an ordered list of your daily routine.
3. Build a description list of 3 web technologies with their uses.

---

## 🔄 Summary

| Tag      | Purpose                        |
|----------|--------------------------------|
| `<ul>`   | Unordered list (bullets)       |
| `<ol>`   | Ordered list (numbers/letters) |
| `<li>`   | List item                      |
| `<dl>`   | Description list               |
| `<dt>`   | Term (name/title)              |
| `<dd>`   | Definition (description)       |

---

# 📊 7. HTML Tables

HTML tables are used to display data in rows and columns, like in a spreadsheet.

---

## 📄 Basic Table Tags

```html
<table>
  <tr>
    <th>Name</th>
    <th>Age</th>
  </tr>
  <tr>
    <td>Rohit</td>
    <td>25</td>
  </tr>
</table>
```

### ✅ Explanation:
- `<table>`: Defines the table.
- `<tr>` (table row): A row of data.
- `<th>` (table header): A heading cell (bold + centered by default).
- `<td>` (table data): A standard cell.

---

## ⚖️ Table Attributes

### `border`
Sets the width of the border.
```html
<table border="1">
  ...
</table>
```

### `colspan`
Makes a cell span across multiple **columns**.
```html
<td colspan="2">Full-width cell</td>
```

### `rowspan`
Makes a cell span across multiple **rows**.
```html
<td rowspan="2">Vertical cell</td>
```

### `cellpadding` & `cellspacing`
- `cellpadding`: Space **inside** each cell.
- `cellspacing`: Space **between** cells.

```html
<table cellpadding="10" cellspacing="5">
  ...
</table>
```

> ⚠️ Note: These are old attributes. Today, it’s better to use CSS for styling.

---

## 🚀 Practice Time!

1. Create a table of 3 students with name, age, and grade.
2. Add a heading row using `<th>`.
3. Try using `colspan` to combine 2 columns.
4. Try using `rowspan` to merge 2 rows.
5. Add borders and padding to improve readability.

---

## 🔄 Summary

| Tag / Attribute | Purpose                                     |
|------------------|---------------------------------------------|
| `<table>`        | Table container                            |
| `<tr>`           | Table row                                  |
| `<th>`           | Table header cell                          |
| `<td>`           | Table data cell                            |
| `border`         | Sets border size (use CSS if possible)     |
| `colspan`        | Merge columns                              |
| `rowspan`        | Merge rows                                 |
| `cellpadding`    | Space inside cells                         |
| `cellspacing`    | Space between cells                        |

---

# 🖌️ 8. HTML Forms

HTML forms allow users to **input data** that can be sent to a server for processing. They're essential for building interactive websites.

---

## 🔍 Basic Form Structure `<form>`

```html
<form action="/submit" method="post">
  <!-- Form inputs go here -->
</form>
```

### ✅ Attributes:
- `action`: URL where form data is sent.
- `method`: HTTP method (`get` or `post`).
  - `get`: Appends data in URL (used for search forms).
  - `post`: Sends data securely in body (used for login, etc).

---

## 🔢 Common Input Types

```html
<form>
  <label for="name">Name:</label>
  <input type="text" id="name" placeholder="Enter your name">

  <br><br>

  <label for="email">Email:</label>
  <input type="email" id="email" placeholder="Enter your email">

  <br><br>

  <label for="password">Password:</label>
  <input type="password" id="password" placeholder="Enter password">

  <br><br>

  <label>Gender:</label>
  <input type="radio" name="gender" value="male"> Male
  <input type="radio" name="gender" value="female"> Female

  <br><br>

  <label>Skills:</label>
  <input type="checkbox" name="skills" value="html"> HTML
  <input type="checkbox" name="skills" value="css"> CSS

  <br><br>

  <label for="resume">Upload Resume:</label>
  <input type="file" id="resume">

  <br><br>

  <input type="submit" value="Submit">
  <input type="reset" value="Reset">
</form>
```

---

## 📝 Labels and Placeholders

### `<label>`
Links a text label to a form control (accessibility friendly):
```html
<label for="username">Username:</label>
<input type="text" id="username">
```

- The `for` value must match the input's `id`.

### `placeholder`
Displays temporary hint inside the input field:
```html
<input type="text" placeholder="Enter your name">
```

---

## ⏎ Submit & Reset Buttons

```html
<input type="submit" value="Submit">
<input type="reset" value="Reset">
```
- `submit`: Sends the form data to the server.
- `reset`: Clears all the input fields.

---

## 🚀 Practice Time!

1. Create a form with fields: Name, Email, Password.
2. Add radio buttons for gender selection.
3. Add checkboxes for skills.
4. Include a file upload input.
5. Add submit and reset buttons.

---

## 🔄 Summary

| Tag / Attribute  | Purpose                            |
|------------------|------------------------------------|
| `<form>`         | Form container                     |
| `action`         | URL where data is sent             |
| `method`         | GET or POST                        |
| `<input>`        | User input (various types)         |
| `<label>`        | Describes input fields             |
| `placeholder`    | Hint text inside input             |
| `type="submit"`  | Submit button                      |
| `type="reset"`   | Reset button                       |

---

# 📒 9. HTML Semantic Tags

Semantic HTML tags give meaning to your web page structure, making it more **readable**, **accessible**, and **SEO-friendly**.

---

## 📄 What Are Semantic Tags?

Semantic tags clearly describe their purpose in the layout of a web page, both for developers and browsers.

---

## ✅ Common Semantic Elements

### `<header>`
Represents the top section of a webpage or section.
```html
<header>
  <h1>My Website</h1>
  <p>Welcome to my blog</p>
</header>
```

### `<footer>`
Represents the bottom section of a page.
```html
<footer>
  <p>&copy; 2025 My Website</p>
</footer>
```

### `<nav>`
Contains navigation links.
```html
<nav>
  <a href="/home">Home</a>
  <a href="/about">About</a>
</nav>
```

### `<section>`
Defines a **thematic** grouping of content.
```html
<section>
  <h2>Latest Articles</h2>
  <p>Article summary...</p>
</section>
```

### `<article>`
Represents **independent** content like a blog post.
```html
<article>
  <h2>My First Blog Post</h2>
  <p>This is the content of the post...</p>
</article>
```

### `<aside>`
Contains **side content** (like a sidebar or tips).
```html
<aside>
  <h3>Related Links</h3>
  <ul>
    <li><a href="#">HTML Guide</a></li>
  </ul>
</aside>
```

### `<main>`
The main content area of the page (only one per page).
```html
<main>
  <h1>Welcome to My Website</h1>
  <p>Here is the primary content...</p>
</main>
```

---

## 🚀 Practice Time!

1. Create a full HTML structure using all the semantic tags.
2. Add a header, nav, main content with article and section, aside, and footer.
3. Validate your HTML using the [W3C Validator](https://validator.w3.org/).

---

## 🔄 Summary Table

| Tag       | Purpose                               |
|------------|----------------------------------------|
| `<header>` | Top of page or section                 |
| `<footer>` | Bottom of page or section              |
| `<nav>`    | Navigation links                       |
| `<section>`| Thematic group of content              |
| `<article>`| Independent content (e.g., blog post)  |
| `<aside>`  | Sidebar/related info                   |
| `<main>`   | Primary content area                   |

---

# 🎥 10. HTML Multimedia

HTML lets you embed rich media like **videos**, **audio**, and **external content** directly into your web pages.

---

## 🎥 Embedding Videos: `<video>`

```html
<video width="320" height="240" controls>
  <source src="movie.mp4" type="video/mp4">
  Your browser does not support the video tag.
</video>
```

### ✅ Attributes:
- `controls`: Adds play/pause and volume controls.
- `autoplay`: Plays video automatically.
- `muted`: Mutes the video by default.
- `loop`: Repeats the video.

---

## 🎵 Embedding Audio: `<audio>`

```html
<audio controls>
  <source src="audio.mp3" type="audio/mpeg">
  Your browser does not support the audio element.
</audio>
```

### ✅ Attributes:
- `controls`: Adds play/pause controls.
- `autoplay`, `loop`, `muted` work the same as `<video>`.

---

## 🎥 Embedding YouTube & External Content: `<iframe>`

```html
<iframe width="560" height="315"
  src="https://www.youtube.com/embed/VIDEO_ID"
  title="YouTube video"
  frameborder="0"
  allowfullscreen>
</iframe>
```

### ✅ Attributes:
- `src`: URL of the content to embed.
- `width`, `height`: Dimensions.
- `frameborder`: Removes border when set to `0`.
- `allowfullscreen`: Enables full-screen mode.

---

## 🚀 Practice Time!

1. Add a local video with controls and autoplay.
2. Add background music using `<audio>`.
3. Embed a YouTube video using an `<iframe>`.

---

## 🔄 Summary Table

| Tag         | Purpose                     |
|--------------|------------------------------|
| `<video>`    | Embed video files             |
| `<audio>`    | Embed audio files             |
| `<iframe>`   | Embed external content/videos |
| `controls`   | Adds playback controls        |
| `autoplay`   | Auto-start media              |
| `muted`      | Starts muted                  |
| `loop`       | Repeats playback              |

---

# 🔹 11. HTML Attributes and Global Attributes

HTML attributes provide **additional information** about elements. They are always written in the opening tag.

---

## ✅ Common Global Attributes
These attributes can be used on **almost any HTML element**.

### 1. `id`
- Uniquely identifies an element.
- Useful for styling or JavaScript targeting.

```html
<p id="intro">Welcome!</p>
```

---

### 2. `class`
- Groups elements for styling.
- One element can have multiple classes.

```html
<p class="highlight">Important text</p>
```

---

### 3. `style`
- Adds inline CSS.

```html
<p style="color: red; font-size: 20px;">Styled text</p>
```

> ✅ Avoid using `style` for major styling. Use external CSS instead.

---

### 4. `title`
- Adds tooltip text when user hovers over the element.

```html
<button title="Click to submit">Submit</button>
```

---

### 5. `lang`
- Specifies the language of content.

```html
<html lang="en">
```

---

## 🧠 Custom Attributes: `data-*`
These allow you to store **custom data** on HTML elements.

```html
<div data-user-id="123" data-role="admin">John</div>
```

- `data-user-id`: Custom attribute
- Useful in JavaScript for storing and accessing data.

```js
const user = document.querySelector('[data-user-id]');
console.log(user.dataset.userId); // "123"
```

---

## 🚀 Practice Time!

1. Add `id` and `class` to a paragraph.
2. Use `title` to show a tooltip.
3. Add custom `data-*` attributes to a list of users.

---

## 🔄 Summary Table

| Attribute   | Purpose                                   |
|-------------|--------------------------------------------|
| `id`        | Unique identifier for an element           |
| `class`     | CSS or JS targeting group of elements      |
| `style`     | Inline styling                             |
| `title`     | Tooltip text                               |
| `lang`      | Language of the content                    |
| `data-*`    | Custom data for scripts                    |

---

# 🔹 12. HTML Entities

HTML entities are used to display **reserved characters** or **symbols** that can't normally be typed directly in HTML.

---

## ❓ Why Use HTML Entities?

- To display characters that would otherwise be interpreted as code.
- To insert special symbols (like ©, ®, ±, etc.).

---

## 🧩 Basic Syntax

```html
&entity_name;  OR  &#entity_number;
```

---

## 💠 Commonly Used HTML Entities

| Character | Entity Name | Entity Number | Description            |
|-----------|-------------|---------------|------------------------|
| `&`       | `&amp;`      | `&#38;`        | Ampersand             |
| `<`       | `&lt;`       | `&#60;`        | Less than             |
| `>`       | `&gt;`       | `&#62;`        | Greater than          |
| `"`       | `&quot;`      | `&#34;`        | Double quote          |
| `'`       | `&apos;`      | `&#39;`        | Single quote (apostrophe) |
| ` ` (space) | `&nbsp;`      | `&#160;`       | Non-breaking space     |
| `©`       | `&copy;`     | `&#169;`       | Copyright             |
| `®`       | `&reg;`      | `&#174;`       | Registered trademark  |
| `™`       | `&trade;`    | `&#8482;`      | Trademark             |
| `€`       | `&euro;`     | `&#8364;`      | Euro sign             |

---

## 🧪 Example:
```html
<p>5 &lt; 10 &amp; 10 &gt; 5</p>
<p>&copy; 2025 MyWebsite. All rights reserved.</p>
<p>Price: 99&nbsp;USD</p>
```

**Output:**
> 5 < 10 & 10 > 5  
> © 2025 MyWebsite. All rights reserved.  
> Price: 99 USD

---

## 🧠 Practice Tip:
Try writing a sentence in HTML that includes:
- Less than and greater than symbols
- Copyright symbol
- A non-breaking space

---

# 🔷 13. HTML Block vs Inline Elements

Understanding the difference between **block-level** and **inline** elements is key to mastering page layout in HTML.

---

## 🧱 Block-Level Elements

- Start on a **new line**.
- Take up the **full width** available (by default).
- Often used to structure the layout.

### 🧩 Common Block Elements:
```html
<div>, <p>, <h1> to <h6>, <ul>, <ol>, <li>, <table>, <section>, <article>, <header>, <footer>, <form>, <nav>, <main>
```

### 🧪 Example:
```html
<p>This is a paragraph.</p>
<div>This is a div block.</div>
```

---

## 🧬 Inline Elements

- Do **not** start on a new line.
- Only take up as much **width as necessary**.
- Used for formatting parts of text.

### 🧩 Common Inline Elements:
```html
<span>, <a>, <b>, <i>, <u>, <strong>, <em>, <img>, <label>, <input>
```

### 🧪 Example:
```html
<p>This is <strong>bold</strong> and <em>italic</em> text.</p>
```

---

## 🧠 Visual Comparison

```html
<!-- Block -->
<div style="background: lightblue">Block 1</div>
<div style="background: lightcoral">Block 2</div>

<!-- Inline -->
<span style="background: lightgreen">Inline 1</span>
<span style="background: lightpink">Inline 2</span>
```

> Block elements stack **vertically**, inline elements appear **side by side**.

---

## 🧪 Practice Tip
1. Create a sample page mixing block and inline elements.
2. Add background colors to visually distinguish them.
3. Try putting block elements inside inline elements and observe the behavior (not allowed).

---

## 📋 Summary Table

| Type       | Behavior                   | Example Tags                       |
|------------|----------------------------|------------------------------------|
| Block      | Starts on new line, full width | `<div>`, `<p>`, `<section>`        |
| Inline     | Flows with text            | `<span>`, `<a>`, `<strong>`, `<img>` |

---

# 🚀 14. HTML5 APIs Overview (Intro)

HTML5 introduced several **powerful APIs** that let web developers create rich, interactive experiences directly in the browser — no plugins required.

> 📌 An **API (Application Programming Interface)** is a set of tools and definitions that let you interact with browser features using JavaScript.

---

## 🌐 Common HTML5 APIs

### 1. Geolocation API
- Get user's geographic location.
- Requires user permission.

```js
navigator.geolocation.getCurrentPosition(function(position) {
  console.log(position.coords.latitude, position.coords.longitude);
});
```

---

### 2. Web Storage API
- Store data in the browser.
- Two types:
  - `localStorage`: persists even after browser is closed.
  - `sessionStorage`: clears when tab is closed.

```js
// Local Storage
localStorage.setItem('name', 'Rohit');
console.log(localStorage.getItem('name'));
```

---

### 3. Canvas API
- Used for drawing graphics, charts, games, etc.

```html
<canvas id="myCanvas" width="200" height="100"></canvas>
```
```js
const canvas = document.getElementById("myCanvas");
const ctx = canvas.getContext("2d");
ctx.fillStyle = "blue";
ctx.fillRect(20, 20, 150, 50);
```

---

### 4. Drag & Drop API
- Make elements draggable and handle drop zones.

```html
<div draggable="true">Drag me</div>
```

---

### 5. Audio/Video API
- Control media playback using JavaScript.

```js
const video = document.querySelector("video");
video.play();
video.pause();
```

---

## 🧪 Practice Suggestions
1. Use Geolocation to detect location and display it.
2. Save user input into `localStorage`.
3. Draw a rectangle on a canvas.

---

## 📋 Summary Table

| API             | Purpose                            |
|------------------|-------------------------------------|
| Geolocation      | Get user's location                |
| Web Storage      | Store data in browser              |
| Canvas           | Draw 2D graphics                   |
| Drag & Drop      | Create interactive elements        |
| Audio/Video      | Control media with JavaScript      |

---

# ✅ 15. HTML Best Practices

Following best practices ensures your HTML code is **clean**, **accessible**, **maintainable**, and **SEO-friendly**.

---

## 🧼 1. Use Semantic HTML
- Use proper tags like `<article>`, `<section>`, `<nav>`, `<header>` instead of `<div>` everywhere.
- Improves readability and accessibility.

```html
<!-- Bad -->
<div class="header">Welcome</div>

<!-- Good -->
<header>Welcome</header>
```

---

## 🔍 2. Use Meaningful `alt` Text
- Always describe images using the `alt` attribute for accessibility and SEO.

```html
<img src="team.jpg" alt="Our team photo">
```

---

## 📐 3. Keep Structure Consistent
- Properly nest elements.
- Don’t skip heading levels (e.g., `<h1>` → `<h3>`).

```html
<h1>Main Title</h1>
  <h2>Subsection</h2>
    <h3>Detail</h3>
```

---

## 🧠 4. Use `id` and `class` Wisely
- Use `id` for unique elements and `class` for reusable styles/components.

```html
<div id="main-content" class="container highlight">
```

---

## 📋 5. Comment Your Code
- Helps others (and future you) understand it.

```html
<!-- Navigation bar starts here -->
<nav>...</nav>
```

---

## 🌐 6. Set Language in `<html>`
- Improves screen reader support and SEO.

```html
<html lang="en">
```

---

## 💡 7. Always Use `<!DOCTYPE html>`
- Ensures browser uses the correct rendering mode.

```html
<!DOCTYPE html>
```

---

## 🚀 8. Optimize for Performance
- Minimize inline CSS & JS.
- Use external stylesheets and scripts.
- Compress images.

---

## 🧪 9. Validate Your Code
- Use [W3C Validator](https://validator.w3.org/) to check errors.

---

## 📋 Summary Table

| Practice               | Why It Matters                          |
|------------------------|------------------------------------------|
| Semantic HTML          | Better structure, accessibility          |
| Alt Text               | Essential for screen readers             |
| Consistent Headings    | Organized content hierarchy              |
| Proper Comments        | Easier maintenance                       |
| External CSS/JS        | Cleaner and faster pages                 |
| Language Setting       | Better accessibility and SEO             |
| Code Validation        | Catch errors early                       |

---

🎯 Following best practices leads to **better performance, usability, and code quality**.

✅ You're now fully equipped with the fundamentals of HTML!


