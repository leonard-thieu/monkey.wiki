The StringObject box class can be used to encapsulate a string value inside an object.

## Constructors

- <code>[New](#New) ()</code>
- <code>[New](#New(2)) ( value:[Int](Type-Int) )</code>
- <code>[New](#New(3)) ( value:[Float](Type-Float) )</code>
- <code>[New](#New(4)) ( value:[String](Class-monkey.lang.String) )</code>

## Methods

- <code>[Compare](#Compare) : [Int](Type-Int) ( box:[StringObject](Class-monkey.boxes.StringObject) )</code>
- <code>[Equals](#Equals) : [Bool](Type-Bool) ( box:[StringObject](Class-monkey.boxes.StringObject) )</code>
- <code>[ToString](#ToString) : [String](Class-monkey.lang.String) ()</code>

## Detailed Discussion

The StringObject box class can be used to encapsulate a string value inside an object.

## Constructor Documentation

<h3 id="New">

<code>Method New ()</code>
</h3>

Creates a new StringObject containing an empty string.

<h3 id="New(2)">

<code>Method New ( value:[Int](Type-Int) )</code>
</h3>

Creates a new StringObject containing a string representing the given int value.

<h3 id="New(3)">

<code>Method New ( value:[Float](Type-Float) )</code>
</h3>

Creates a new StringObject containing a string representing the given float value.

<h3 id="New(4)">

<code>Method New ( value:[String](Class-monkey.lang.String) )</code>
</h3>

Creates a new StringObject containing the given string value.

## Method Documentation

<h3 id="Compare">

<code>Method Compare : [Int](Type-Int) ( box:[StringObject](Class-monkey.boxes.StringObject) )</code>
</h3>

Compares StringObjects. Returns a value \<0 if this string value is less than **box**, a value \>0 if this string value is greater than **box**, or 0 if both string values are equal.

<h3 id="Equals">

<code>Method Equals : [Bool](Type-Bool) ( box:[StringObject](Class-monkey.boxes.StringObject) )</code>
</h3>

Tests StringObjects for equality. Returns true if the values are equal, else false.

<h3 id="ToString">

<code>Method ToString : [String](Class-monkey.lang.String) ()</code>
</h3>

Returns the string value contained in the StringObject.
