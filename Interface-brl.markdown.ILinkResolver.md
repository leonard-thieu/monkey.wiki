## Methods

- <code>[ResolveLink](#ResolveLink) : [String](Class-monkey.lang.String) ( link:[String](Class-monkey.lang.String), text:[String](Class-monkey.lang.String) )</code>

## Method Documentation

<h4 id="ResolveLink"></h4>

#### <code>Method ResolveLink : [String](Class-monkey.lang.String) ( link:[String](Class-monkey.lang.String), text:[String](Class-monkey.lang.String) )</code>

This method is called when a [Markdown](Class-brl.markdown.Markdown) object needs to resolve a link.

The **link** parameter contains the link to be resolved, and **text** contains the optional link text.

This method should return an html `<a>...</a>` entity.
