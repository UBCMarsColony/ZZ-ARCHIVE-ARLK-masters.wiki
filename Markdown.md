# Markdown
For effective communication and maintenance, proper markdown should be used for README files (and similar). To do this, it is vital to understand the syntax of markdown, when it doesn't apply, and some basic markdown elements.

## Some Basics

### File Extension
Whenever applicable, a folder should contain a README file to convey what the contents and purpose of the folder are. Markdown files can be created using the extension *.

## Elements

### Headers
Whenever applicable, separate text into sectioned, legible chunks. Headers are defined by `# MyHeader` . Up to 6 *#* symbols may be used when defining a header, each subsequent one reducing the header size.

### Collapsible Lists
When a large amount of data, such as a stack trace or list of numbers, are to be included in a markdown file, it is often preferable to put them into a collapsible list. These can be defined with as shown below:

`<details>` <br/>
  `<summary>List Title</summary>`<br/>
  `List Element 1 <br/>`<br/>
  `List Element 2`<br/>
`</details>`

<u>Preview<u>: 
<details>
  <summary>List Title</summary>
  List Element 1 <br/>
  List Element 2 <br/>
</details>