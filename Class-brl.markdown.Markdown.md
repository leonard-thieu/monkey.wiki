## Constructors

- <code>[New](#New) ( linkResolver:[ILinkResolver](Interface-brl.markdown.ILinkResolver), prettifier:[IPrettifier](Interface-brl.markdown.IPrettifier) )</code>

## Methods

- <code>[ToHtml](#ToHtml) : [String](Class-monkey.lang.String) ( markdown:[String](Class-monkey.lang.String) )</code>

## Constructor Documentation

<h4 id="New"></h4>

#### <code>Method New ( linkResolver:[ILinkResolver](Interface-brl.markdown.ILinkResolver), prettifier:[IPrettifier](Interface-brl.markdown.IPrettifier) )</code>

Creates a new markdown object with the given link resolver.

The **linkResolver** parameter is used by the markdown object to resolve links.

**linkResolver** may be null, in which case links are not resolved and will instead be converted to plain text.

The **prettifier** parameter is used by the markdown object to process `<pre>` blocks.

**prettifier** may be null, in which case `<pre>` blocks are converted to html without modification.

For a discussion of markdown syntax, please see [brl.markdown](Module-brl.markdown).

## Method Documentation

<h4 id="ToHtml"></h4>

#### <code>Method ToHtml : [String](Class-monkey.lang.String) ( markdown:[String](Class-monkey.lang.String) )</code>

Converts markdown to html.
