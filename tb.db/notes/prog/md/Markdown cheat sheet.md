
---

# Markdown Cheat Sheet

Thanks for visiting [The Markdown Guide](https://www.markdownguide.org)!

This Markdown cheat sheet provides a quick overview of all the Markdown syntax elements. It can’t cover every edge case, so if you need more information about any of these elements, refer to the reference guides for [basic syntax](https://www.markdownguide.org/basic-syntax) and [extended syntax](https://www.markdownguide.org/extended-syntax).
  
___
___

### Basic Syntax

These are the elements outlined in John Gruber’s original design document. All Markdown applications support these elements.

___

### Headings

# Heading 1
## Heading 2
### Heading 3
#### Heading 4
##### Heading 5
###### Heading 6

___

### Emphasis

#### Bold

**bold 1**
__bold 2__

#### Italic

*italics 1*
_italics 2_

#### Strikeout

~~strikeout text~~

#### Highlight

==highlight==.

___

### Blockquote

> blockquote

___

### Un/Ordered List

1. First ordered list item
1. Another item
  * Unordered sub-list.
1. Actual numbers don't matter, just that it's a number
  1. Ordered sub-list
1. And another item

   You can have properly indented paragraphs within list items. Notice the blank line above, and the leading spaces (at least one, but we'll use three here to also align the raw Markdown).

   To have a line break without a paragraph, you will need to use two trailing spaces.  
   Note that this line is separate, but within the same paragraph.  

* Unordered list can use asterisks
- Or minuses
+ Or pluses


___

### Code

`code`

___

### Horizontal Rule

Three or more...

Hyphens

---

Asterisks

***

Underscores

___

___

### Line Breaks

Here's a line for us to start with.

This line is separated from the one above by two newlines, so it will be a *separate paragraph*.

This line is also a separate paragraph, but...
This line is only separated by a single newline, so it's a separate line in the *same paragraph*.

___
### Link

[I'm an inline-style link](https://www.markdownguide.org)

[I'm an inline-style link with title](https://www.google.com "Google's Homepage")

[I'm a reference-style link][Arbitrary case-insensitive reference text]

[I'm a relative reference to a repository file](../blob/master/LICENSE)

[You can use numbers for reference-style link definitions][1]

Or leave it empty and use the [link text itself].

URLs and URLs in angle brackets will automatically get turned into links. 
http://www.example.com or <http://www.example.com> and sometimes 
example.com (but not on Github, for example).

Some text to show that the reference links can follow later.

[arbitrary case-insensitive reference text]: https://www.mozilla.org
[1]: http://slashdot.org
[link text itself]: http://www.reddit.com

___  

### Image

Inline-style: 
![alt text](https://www.markdownguide.org/assets/images/tux.png "Logo Title Text 1")


___
___

## Extended Syntax

These elements extend the basic syntax by adding additional features. Not all Markdown applications support these elements.

___

### Table

Colons can be used to align columns.

| Tables        |      Are      |  Cool |
| ------------- | :-----------: | ----: |
| col 3 is      | right-aligned | $1600 |
| col 2 is      |   centered    |   $12 |
| zebra stripes |   are neat    |    $1 |
|               |               |       |
|               |               |       |

There must be at least 3 dashes separating each header cell.
The outer pipes (|) are optional, and you don't need to make the 
raw Markdown line up prettily. You can also use inline Markdown.

| Markdown | Less      | Pretty     |
| -------- | --------- | ---------- |
| *Still*  | `renders` | **nicely** |
| 1        | 2         | 3          |

___

### Fenced Code Block

```

{

 "firstName": "John",

 "lastName": "Smith",

 "age": 25

}

```

#### bash

```bash
  npm install

  npm start
```

#### Python

```python
  def add(num1, num2):
    return num1 + num2
```

#### Javascript

```javascript
  function add(num1, num2) {
    return num1 + num2;
  }
```

___

### Inline HTML

You can also use raw HTML in your Markdown, and it'll mostly work pretty well.
<dl>
  <dt>Definition list</dt>
  <dd>Is something people use sometimes.</dd>

  <dt>Markdown in HTML</dt>
  <dd>Does *not* work **very** well. Use HTML <em>tags</em>.</dd>
</dl>

**Indenting**  
Text line  
&nbsp Indented text line  
&nbsp&nbsp Indented text line  
&nbsp&nbsp&nbsp Indented text line  
&nbsp&nbsp&nbsp&nbsp Indented text line  

___

### Footnote

Here's a sentence with a footnote. [^1]

[^1]: This is the footnote.

___

### Heading ID

__My Great Heading {#custom-id}__

---
### Links
[[History Notes]]

##### Aliases
[[History Notes | Important]]

##### Headers in the same page
[[Markdown cheat sheet#Basic Syntax| Syntax]]

##### Headers not in the same page
[[keyboards#60 v1 | 60%]]

##### Embedding links
![[Markdown cheat sheet#Basic Syntax| Syntax]]


___

### Task List

- [x] Write the press release

- [ ] Update the website

- [ ] Contact the media

___

### YouTube Videos

They can't be added directly but you can add an image with a link to the video like this:

<a href="https://www.youtube.com/watch?v=FEa2diI2qgA" 
target="_blank"><img src="http://img.youtube.com/vi/YOUTUBE_VIDEO_ID_HERE/0.jpg" 
alt="IMAGE ALT TEXT HERE" width="240" height="180" border="10" /></a>

Or, in pure Markdown, but losing the image sizing and border:

[![IMAGE ALT TEXT HERE](http://img.youtube.com/vi/YOUTUBE_VIDEO_ID_HERE/0.jpg)]([http://www.youtube.com/watch?v=YOUTUBE_VIDEO_ID_HERE](https://www.youtube.com/watch?v=FEa2diI2qgA))


