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

