## Constructors

- <code>[New](#New) ( url:[String](Class-monkey.lang.String), defaultScheme:[String](Class-monkey.lang.String), defaultPort:[Int](Type-Int) )</code>

## Properties

- <code>[Domain](#Domain) : [String](Class-monkey.lang.String) ()</code>
- <code>[Fragment](#Fragment) : [String](Class-monkey.lang.String) ()</code>
- <code>[FullPath](#FullPath) : [String](Class-monkey.lang.String) ()</code>
- <code>[Password](#Password) : [String](Class-monkey.lang.String) ()</code>
- <code>[Path](#Path) : [String](Class-monkey.lang.String) ()</code>
- <code>[Port](#Port) : [Int](Type-Int) ()</code>
- <code>[Query](#Query) : [String](Class-monkey.lang.String) ()</code>
- <code>[Scheme](#Scheme) : [String](Class-monkey.lang.String) ()</code>
- <code>[Username](#Username) : [String](Class-monkey.lang.String) ()</code>

## Methods

- <code>[Set](#Set) : [Void](Return-type-Void) ( url:[String](Class-monkey.lang.String) )</code>
- <code>[ToString](#ToString) : [String](Class-monkey.lang.String) ()</code>

## Constructor Documentation

<h3 id="New">

<code>Method New ( url:[String](Class-monkey.lang.String), defaultScheme:[String](Class-monkey.lang.String), defaultPort:[Int](Type-Int) )</code>
</h3>

Creates a new url object.

If the url does not contain a scheme or port, the appropriate **defaultScheme** and/or **defaultPort** value is used.

## Property Documentation

<h3 id="Domain">

<code>Method Domain : [String](Class-monkey.lang.String) ()</code>
</h3>

Returns the domain part of the url.

<h3 id="Fragment">

<code>Method Fragment : [String](Class-monkey.lang.String) ()</code>
</h3>

Returns the anchor part of the url.

<h3 id="FullPath">

<code>Method FullPath : [String](Class-monkey.lang.String) ()</code>
</h3>

Returns the path, query and fragment parts of the url, combined with appropriate separators.

<h3 id="Password">

<code>Method Password : [String](Class-monkey.lang.String) ()</code>
</h3>

Returns the password part of the url.

<h3 id="Path">

<code>Method Path : [String](Class-monkey.lang.String) ()</code>
</h3>

Returns the path part of the url.

<h3 id="Port">

<code>Method Port : [Int](Type-Int) ()</code>
</h3>

Returns the port part of the url.

<h3 id="Query">

<code>Method Query : [String](Class-monkey.lang.String) ()</code>
</h3>

Returns the query part of the url.

<h3 id="Scheme">

<code>Method Scheme : [String](Class-monkey.lang.String) ()</code>
</h3>

Returns the scheme part of the url.

<h3 id="Username">

<code>Method Username : [String](Class-monkey.lang.String) ()</code>
</h3>

Returns the username part of the url.

## Method Documentation

<h3 id="Set">

<code>Method Set : [Void](Return-type-Void) ( url:[String](Class-monkey.lang.String) )</code>
</h3>

Changes the url.

If the url does not contain a scheme or port, the appropriate default scheme and/or port value provided to the constructor is used.

<h3 id="ToString">

<code>Method ToString : [String](Class-monkey.lang.String) ()</code>
</h3>

Returns the url as a string.
