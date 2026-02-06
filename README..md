# HTML Website Development Assignment

**Student Name:** Brian Nondo  
**Student ID:** 2503972205  
**GitHub Repository:** [BRIAN_NONDO_ASSIGNMENT](https://github.com/BrianNondo/BRIAN_NONDO_ASSIGNMENT.git)  

---

## Question 1: Website Creation

For this assignment, I built a **personal portfolio website** using only HTML. My goal was to make it simple, organized, and easy to navigate, while demonstrating knowledge of HTML elements and attributes.  

The website contains sections like **About Me, Skills, Projects, and Contact**. Each section is separated clearly so visitors can easily find information about me.  

I also focused on including **over 25 HTML elements and 15 attributes**, and used **semantic HTML** to make the structure logical and readable for both humans and browsers.

---

## Question 2: HTML Elements

### 1. Five Most Challenging Elements
1. **`<table>`** – Using `<thead>`, `<tbody>`, `<tr>`, `<th>`, and `<td>` correctly was tricky because wrong nesting breaks the table.
2. **`<form>`** – Connecting `<label>` and `<input>` with the proper `id` attributes required attention.
3. **`<fieldset>`** – Grouping inputs with `<legend>` was tricky since it’s less commonly used.
4. **`<details>`** – Understanding how `<summary>` hides and shows content without JavaScript.
5. **`<progress>`** – Needed proper `value` and `max` attributes to display correctly.

### 2. Use of Semantic Elements
I structured the website using semantic HTML for clarity and meaning:
- **`<header>`** – contains the title and top info  
- **`<nav>`** – groups navigation links (if added later)  
- **`<main>`** – wraps the main content  
- **`<section>`** – divides content into About, Skills, Education, Projects, Contact  
- **`<article>`** – used for independent content blocks like About Me text  
- **`<footer>`** – contains contact info and copyright  

### 3. Most Useful Element
**`<section>`** was the most useful because it allowed me to group related content, making the website organized and easy to read.

---

## Question 3: HTML Attributes

### 1. Three Essential Attributes
- **`href`** – Used for linking to different sections on the page.  
- **`id`** – Allows unique identification of sections and elements.  
- **`type`** – Defines the type of input fields in forms.  

### 2. Class vs ID
- **`id`** – Used for unique elements like sections (`about`, `skills`).  
- **`class`** – Can be used for multiple elements (not extensively used here since no CSS was required).  

### 3. Attribute Improving UX
The **`required`** attribute in form inputs ensures users cannot submit empty fields, which improves the overall user experience.

---

## Question 4: Development Process

1. I **planned the website structure** by sketching the sections and deciding what content goes where.  
2. I **tested and debugged** HTML in a browser after completing each section to make sure elements were nesting correctly and displaying properly.  
3. The main **challenge** was proper nesting of elements like `<table>` and `<fieldset>`, which I overcame by validating HTML and checking the page in a browser.

---

## Question 5: Git & GitHub Implementation

1. **Git commands used:**  
   ```bash
   git init
   git add .
   git commit -m "Initial commit"
   git commit -m "Added content, forms, and tables"
   git push
