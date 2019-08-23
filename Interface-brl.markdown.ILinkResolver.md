## Methods

- <code>[ResolveLink](#ResolveLink) : [String](Class-monkey.lang.String) ( link:[String](Class-monkey.lang.String), text:[String](Class-monkey.lang.String) )</code>

## Method Documentation

<h3 id="ResolveLink">

<code>Method ResolveLink : [String](Class-monkey.lang.String) ( link:[String](Class-monkey.lang.String), text:[String](Class-monkey.lang.String) )</code>
</h3>

This method is called when a [Markdown](#Markdown) object needs to resolve a link.

The **link** parameter contains the link to be resolved, and **text** contains the optional link text.

This method should return an html \<a\>...\</a\> entity.
