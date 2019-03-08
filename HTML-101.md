## What is HTML?
HTML is a markup language used to describe the _structure_ of a web-based document. 

### What does 'marking up' mean?

Here's an example of a header and a paragraph marked up with html tags. 

```html
<h1>The headline of my document</h1>
<p>This is the first paragraph. This is going to be a fantastic document everyone. Blah blah...</p>
```

The headline is wrapped in an `<h1>` (header level one) tag and the paragraph is wrapped in a `<p>` tag. **When a browser or search engine reads the example above, it can use the tags to get an understanding of what the document is about and how to present it to the user.**

If we didn't use the same set of html tags to structure documents we wouldn't have search or the ability to navigate from one site to the next in a browser.

---

## Everything you need to know about HTML Tags

### 01 | Tags open and close around their content
* `<p>` - opening tag.
* `</p>` - closing tag.

```html
<p>Hello world</p>
```

### 02 | Tags can nest inside other tags.

#### The `sup` tag stands for superscript
```html
<p>Hello world for the 2<sup>nd</sup> time.</p>
```

#### Here's an unordered list `<ul>` with nested `<li>` list items.

```html
<ul>
  <li>list item one</li>
  <li>list item two</li>
  <li>list item three</li>
</ul>
```

#### Nesting is a way to create containers and organize your document into more complex content structures.

Here's an example of a blog post contained in an `<article>` tag.
```html
<article>
  <img src='../dist/assets/fpo/blog-preview.png' />
  <div>
    <h6>February 14, 2019</h6>
    <h2>Importance of Regular Eye Exams</h2>
    <ul>
      <li>Medical News</li>
      <li>Prevention</li>
      <li>Education</li>
    </ul>
    <p>Lorem ipsum dolor...</p>
  </div>
</article>
```