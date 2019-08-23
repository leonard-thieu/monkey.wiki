## Methods

- <code>[BeginPrettyBlock](#BeginPrettyBlock) : [String](Class-monkey.lang.String) ()</code>
- <code>[EndPrettyBlock](#EndPrettyBlock) : [String](Class-monkey.lang.String) ()</code>
- <code>[PrettifyLine](#PrettifyLine) : [String](Class-monkey.lang.String) ( text:[String](Class-monkey.lang.String) )</code>

## Method Documentation

<h3 id="BeginPrettyBlock">

<code>Method BeginPrettyBlock : [String](Class-monkey.lang.String) ()</code>
</h3>

This method is called when a [Markdown](#Markdown) objects encounters a \<pre\> tag, and should return an appropriate html block start tag, eg: \<div\>.

<h3 id="EndPrettyBlock">

<code>Method EndPrettyBlock : [String](Class-monkey.lang.String) ()</code>
</h3>

This method is called when a [Markdown](#Markdown) object encounters a \</pre\> tag, and should return an appropriate html block end tag, eg: \</div\>.

<h3 id="PrettifyLine">

<code>Method PrettifyLine : [String](Class-monkey.lang.String) ( text:[String](Class-monkey.lang.String) )</code>
</h3>

This method is called by a [Markdown](#Markdown) object for every line inside a \<pre\> block, and should returned an html 'prettified' version of **text**.
