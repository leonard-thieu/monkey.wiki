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

<h4 id="New"></h4>

#### <code>Method New ( url:[String](Class-monkey.lang.String), defaultScheme:[String](Class-monkey.lang.String), defaultPort:[Int](Type-Int) )</code>

Creates a new url object.

If the url does not contain a scheme or port, the appropriate **defaultScheme** and/or **defaultPort** value is used.

## Property Documentation

<h4 id="Domain"></h4>

#### <code>Method Domain : [String](Class-monkey.lang.String) ()</code>

Returns the domain part of the url.

<h4 id="Fragment"></h4>

#### <code>Method Fragment : [String](Class-monkey.lang.String) ()</code>

Returns the anchor part of the url.

<h4 id="FullPath"></h4>

#### <code>Method FullPath : [String](Class-monkey.lang.String) ()</code>

Returns the path, query and fragment parts of the url, combined with appropriate separators.

<h4 id="Password"></h4>

#### <code>Method Password : [String](Class-monkey.lang.String) ()</code>

Returns the password part of the url.

<h4 id="Path"></h4>

#### <code>Method Path : [String](Class-monkey.lang.String) ()</code>

Returns the path part of the url.

<h4 id="Port"></h4>

#### <code>Method Port : [Int](Type-Int) ()</code>

Returns the port part of the url.

<h4 id="Query"></h4>

#### <code>Method Query : [String](Class-monkey.lang.String) ()</code>

Returns the query part of the url.

<h4 id="Scheme"></h4>

#### <code>Method Scheme : [String](Class-monkey.lang.String) ()</code>

Returns the scheme part of the url.

<h4 id="Username"></h4>

#### <code>Method Username : [String](Class-monkey.lang.String) ()</code>

Returns the username part of the url.

## Method Documentation

<h4 id="Set"></h4>

#### <code>Method Set : [Void](Return-type-Void) ( url:[String](Class-monkey.lang.String) )</code>

Changes the url.

If the url does not contain a scheme or port, the appropriate default scheme and/or port value provided to the constructor is used.

<h4 id="ToString"></h4>

#### <code>Method ToString : [String](Class-monkey.lang.String) ()</code>

Returns the url as a string.
