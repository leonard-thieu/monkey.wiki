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

<h4 id="New"></h4>

#### <code>Method New ()</code>

Creates a new StringObject containing an empty string.

<h4 id="New(2)"></h4>

#### <code>Method New ( value:[Int](Type-Int) )</code>

Creates a new StringObject containing a string representing the given int value.

<h4 id="New(3)"></h4>

#### <code>Method New ( value:[Float](Type-Float) )</code>

Creates a new StringObject containing a string representing the given float value.

<h4 id="New(4)"></h4>

#### <code>Method New ( value:[String](Class-monkey.lang.String) )</code>

Creates a new StringObject containing the given string value.

## Method Documentation

<h4 id="Compare"></h4>

#### <code>Method Compare : [Int](Type-Int) ( box:[StringObject](Class-monkey.boxes.StringObject) )</code>

Compares StringObjects. Returns a value \<0 if this string value is less than **box**, a value \>0 if this string value is greater than **box**, or 0 if both string values are equal.

<h4 id="Equals"></h4>

#### <code>Method Equals : [Bool](Type-Bool) ( box:[StringObject](Class-monkey.boxes.StringObject) )</code>

Tests StringObjects for equality. Returns true if the values are equal, else false.

<h4 id="ToString"></h4>

#### <code>Method ToString : [String](Class-monkey.lang.String) ()</code>

Returns the string value contained in the StringObject.
