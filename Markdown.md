# Markdown
For effective communication and maintenance, proper markdown should be used for README files (and similar). To do this, it is vital to understand the syntax of markdown, some basic markdown elements, and when markdown does and doesn't apply to a page.

Most of the MD knowledge required can be found [here](https://github.com/adam-p/markdown-here/wiki/Markdown-Cheatsheet). However, some custom elements prove to be very useful, and are listed below.



## HTML Elements
HTML can be used in Markdown, and provides a variety of benefits to the user.

### Line breaks
HTML can force line breaks, simply by adding the line break tag, as shown below: 

`</br>`

### Collapsible Lists
When a large amount of data, such as a stack trace or list of numbers, are to be included in a markdown file, it is often preferable to put them into a collapsible list. These can be defined with as shown below:

`<details>` <br/>
  `<summary>Preview</summary>`<br/>
  `List Element 1 <br/>`<br/>
  `List Element 2`<br/>
`</details>`

<details>
  <summary>Preview</summary>
  List Element 1 <br/>
  List Element 2 <br/>
</details> <br/>

Note that a collapsible list is defined as HTML element, and therefore uses HTML tags. For instance, bold text is defined using `<b></b>` tags, italicized text is defined using `<i></i>` tags, and a line break is defined by using the `<br/>` tag.