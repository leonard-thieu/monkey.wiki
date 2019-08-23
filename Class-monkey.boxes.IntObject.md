The IntObject box class can be used to encapsulate an int value inside an object.

## Constructors

- <code>[New](#New) ()</code>
- <code>[New](#New(2)) ( value:[Int](Type-Int) )</code>
- <code>[New](#New(3)) ( value:[Float](Type-Float) )</code>

## Methods

- <code>[Compare](#Compare) : [Int](Type-Int) ( box:[IntObject](Class-monkey.boxes.IntObject) )</code>
- <code>[Equals](#Equals) : [Bool](Type-Bool) ( box:[IntObject](Class-monkey.boxes.IntObject) )</code>
- <code>[ToFloat](#ToFloat) : [Float](Type-Float) ()</code>
- <code>[ToInt](#ToInt) : [Int](Type-Int) ()</code>
- <code>[ToString](#ToString) : [String](Class-monkey.lang.String) ()</code>

## Detailed Discussion

The IntObject box class can be used to encapsulate an int value inside an object.

## Constructor Documentation

<h3 id="New">

<code>Method New ()</code>
</h3>

Creates a new IntObject with the value 0.

<h3 id="New(2)">

<code>Method New ( value:[Int](Type-Int) )</code>
</h3>

Creates a new IntObject with the given value.

<h3 id="New(3)">

<code>Method New ( value:[Float](Type-Float) )</code>
</h3>

Creates a new IntObject with the given float value converted to an int.

## Method Documentation

<h3 id="Compare">

<code>Method Compare : [Int](Type-Int) ( box:[IntObject](Class-monkey.boxes.IntObject) )</code>
</h3>

Compares IntObjects. Returns a value \<0 if this int value is less than **box**, a value \>0 if this int value is greater than **box**, or 0 if both int values are equal.

<h3 id="Equals">

<code>Method Equals : [Bool](Type-Bool) ( box:[IntObject](Class-monkey.boxes.IntObject) )</code>
</h3>

Tests IntObjects for equality. Returns true if the values are equal, else false.

<h3 id="ToFloat">

<code>Method ToFloat : [Float](Type-Float) ()</code>
</h3>

Returns the int value contained in the IntObject converted to a float.

<h3 id="ToInt">

<code>Method ToInt : [Int](Type-Int) ()</code>
</h3>

Returns the int value contained in the IntObject.

<h3 id="ToString">

<code>Method ToString : [String](Class-monkey.lang.String) ()</code>
</h3>

Returns the int value contained in the IntObject converted to a string.
