## Methods

- <code>[BeginPrettyBlock](#BeginPrettyBlock) : [String](Class-monkey.lang.String) ()</code>
- <code>[EndPrettyBlock](#EndPrettyBlock) : [String](Class-monkey.lang.String) ()</code>
- <code>[PrettifyLine](#PrettifyLine) : [String](Class-monkey.lang.String) ( text:[String](Class-monkey.lang.String) )</code>

## Method Documentation

<h4 id="BeginPrettyBlock"></h4>

#### <code>Method BeginPrettyBlock : [String](Class-monkey.lang.String) ()</code>

This method is called when a [Markdown](Class-brl.markdown.Markdown) objects encounters a `<pre>` tag, and should return an appropriate html block start tag, eg: `<div>`.

<h4 id="EndPrettyBlock"></h4>

#### <code>Method EndPrettyBlock : [String](Class-monkey.lang.String) ()</code>

This method is called when a [Markdown](Class-brl.markdown.Markdown) object encounters a `</pre>` tag, and should return an appropriate html block end tag, eg: `</div>`.

<h4 id="PrettifyLine"></h4>

#### <code>Method PrettifyLine : [String](Class-monkey.lang.String) ( text:[String](Class-monkey.lang.String) )</code>

This method is called by a [Markdown](Class-brl.markdown.Markdown) object for every line inside a `<pre>` block, and should returned an html 'prettified' version of **text**.
