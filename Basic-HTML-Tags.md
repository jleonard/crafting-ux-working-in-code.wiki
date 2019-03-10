## Basic Text Tags

| tag               | description                                         | docs                                                                       |
|-------------------|-----------------------------------------------------|----------------------------------------------------------------------------|
| `<p>`         | used to wrap paragraphs                             | https://developer.mozilla.org/en-US/docs/Web/HTML/Element/p                |
| `<h1>`        | heading level 1 - the top level heading in the doc  | https://developer.mozilla.org/en-US/docs/Web/HTML/Element/Heading_Elements |
| `<h2> <h6>`        | heading levels 2 - 6                                | https://developer.mozilla.org/en-US/docs/Web/HTML/Element/Heading_Elements |
| `<mark>`     | wraps text that should appear marked or highlighted | https://developer.mozilla.org/en-US/docs/Web/HTML/Element/mark             |
| `<strong>` | wraps text that should appear bold                  | https://developer.mozilla.org/en-US/docs/Web/HTML/Element/strong           |
| `<em>`         | wraps text that should appear emphasized            | https://developer.mozilla.org/en-US/docs/Web/HTML/Element/em               |

### Example - Using mark, strong and em

```html
<p>This is my paragraph. 
 <strong>I can make text appear bold.</strong> 
 <mark>I can highlight text.</mark> 
 And I can also <em>emphasize</em> text.
</p>
```

## Lists

### Unordered Lists

Appear as bulleted lists

`ul` - unordered list tag

`li` - list item tag

```html
<ul>
  <li>List Item One</li>
  <li>List Item Two</li>
  <li>List Item Three</li>
</ul>
```

### Ordered Lists

Appear as numbered lists

`ol` - ordered list tag

```html
<ol>
  <li>List Item One</li>
  <li>List Item Two</li>
  <li>List Item Three</li>
</ol>
```