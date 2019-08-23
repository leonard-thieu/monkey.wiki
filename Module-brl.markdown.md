The markdown module converts easy to read/write plain text (known as markdown) to html, using a simple text formatting syntax.

## Classes

- <code>[Markdown](Class-brl.markdown.Markdown)</code>

## Interfaces

- <code>[ILinkResolver](Interface-brl.markdown.ILinkResolver)</code>
- <code>[IPrettifier](Interface-brl.markdown.IPrettifier)</code>

## Detailed Discussion

The markdown module converts easy to read/write plain text (known as markdown) to html, using a simple text formatting syntax.

Markdown may also include html. Note that the special html characters \<, > and & must therefore be 'escaped' using a backslash, the markdown escape character. For example, to insert a literal \< into your markdown, you should use \\<.

To convert markdown text to html, you must create a [Markdown](Class-brl.markdown.Markdown) object and call its [ToHtml](Class-brl.markdown.Markdown#ToHtml) method.

## Markdown syntax

### Paragraph separators

A blank line inserts a paragraph separator into the output.

_Example_

```monkeydoc
This
is
on
one
line...

This is a new paragraph!
```

_Output_

This
is
on
one
line...

This is a new paragraph!

---

### Line breaks

Appending ~n to the end of a line will cause a line break to be inserted.

_Example_

```monkey
Tightly~n
Packed~n
Lines~n
```

_Output_

Tightly
Packed
Lines

---

### Text style

Text may be enclosed in the following style tags to control text style. Style tags may not span multiple lines.

\*bold\*<br>
%italic%<br>
\`code\`<br>

_Example_

```monkeydoc
*This is in bold*, while %this is in italics%. And `this is some code`.
```

_Output_

**This is in bold**, while _this is in italics_. And `this is some code`.

---

### Lists

\* Unordered list<br>
\+ Ordered list<br>

_Example_

```monkeydoc
* Item
* Another item
* Yet another item

+ Item 1
+ Item 2
+ Item 3
```

_Output_

- Item
- Another item
- Yet another item

1) Item 1
2) Item 2
3) Item 3

Lists may contain paragraph separators.

---

### Tables

\| Header 1 | Header 2<br>
\| Cell 1 | Cell 2<br>
\| Cell 3 | Cell 4<br>

Tables may not contain paragraph separators - a blank line ends the table.

_Example_

```monkeydoc
| Flags   | Meaning
| 1       | Enable
| 2       | MidHandle
```

_Output_

| Flags | Meaning |
| --- | --- |
| 1 | Enable |
| 2 | MidHandle |

---

### Headers

\> Top level header<br>
\>> Second level header<br>
\>>> Third level header<br>
\>>>> Fourth level header<br>
\>>>>> Fifth level header<br>
\>>>>>> Sixth level header<br>

_Example_

```monkeydoc
> Title
>> Chapter 1
>> Chapter 2
>>> Figure 1
```

_Output_

# Title
## Chapter 1
## Chapter 2
### Figure 1

---

### Links

Links may be created by enclosing the link target in [[ and ]]. In addition, alternate link text may be added using | .

_Example_

```monkeydoc
* [[Home]]
* [[Home|Go Home]]
```

_Output_

- [Home](#Home)
- [Go Home](#Home)

---

### Horizontal dividers

A horizontal divider may be inserted by using one to three dash characters alone on a line.

_Example_

```monkeydoc
Above
---
Below
```

_Output_

Above
---
Below

---

### Escaping markdown characters

The backslash character may be used to escape any special markdown characters. To insert a literal backslash, use \\\\.

_Example_

```monkeydoc
*This is bold*, but \*this isn't\*.
```

_Output_

**This is bold**, but \*this isn't\*.
