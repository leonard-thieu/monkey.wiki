The FloatObject box class can be used to encapsulate a float value inside an object.

## Constructors

- <code>[New](#New) ()</code>
- <code>[New](#New(2)) ( value:[Int](Type-Int) )</code>
- <code>[New](#New(3)) ( value:[Float](Type-Float) )</code>

## Methods

- <code>[Compare](#Compare) : [Int](Type-Int) ( box:[FloatObject](Class-monkey.boxes.FloatObject) )</code>
- <code>[Equals](#Equals) : [Bool](Type-Bool) ( box:[FloatObject](Class-monkey.boxes.FloatObject) )</code>
- <code>[ToFloat](#ToFloat) : [Float](Type-Float) ()</code>
- <code>[ToInt](#ToInt) : [Int](Type-Int) ()</code>
- <code>[ToString](#ToString) : [String](Class-monkey.lang.String) ()</code>

## Detailed Discussion

The FloatObject box class can be used to encapsulate a float value inside an object.

## Constructor Documentation

<h3 id="New">

<code>Method New ()</code>
</h3>

Creates a new FloatObject with the value 0.0

<h3 id="New(2)">

<code>Method New ( value:[Int](Type-Int) )</code>
</h3>

Creates a new FloatObject with the given int value converted to a float.

<h3 id="New(3)">

<code>Method New ( value:[Float](Type-Float) )</code>
</h3>

Creates a new FloatObject with the given float value.

## Method Documentation

<h3 id="Compare">

<code>Method Compare : [Int](Type-Int) ( box:[FloatObject](Class-monkey.boxes.FloatObject) )</code>
</h3>

Compares FloatObjects. Returns a value \<0 if this float value is less than **box**, a value \>0 if this float value is greater than **box**, or 0 if both float values are equal.

<h3 id="Equals">

<code>Method Equals : [Bool](Type-Bool) ( box:[FloatObject](Class-monkey.boxes.FloatObject) )</code>
</h3>

Tests FloatObjects for equality. Returns true if the values are equal, else false.

<h3 id="ToFloat">

<code>Method ToFloat : [Float](Type-Float) ()</code>
</h3>

Returns the float value contained in the FloatObject.

<h3 id="ToInt">

<code>Method ToInt : [Int](Type-Int) ()</code>
</h3>

Returns the float value contained in the FloatObject converted to an int.

<h3 id="ToString">

<code>Method ToString : [String](Class-monkey.lang.String) ()</code>
</h3>

Returns the float value contained in the FloatObject converted to a string.
