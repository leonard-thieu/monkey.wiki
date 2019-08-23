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

<h4 id="New"></h4>

#### <code>Method New ()</code>

Creates a new IntObject with the value 0.

<h4 id="New(2)"></h4>

#### <code>Method New ( value:[Int](Type-Int) )</code>

Creates a new IntObject with the given value.

<h4 id="New(3)"></h4>

#### <code>Method New ( value:[Float](Type-Float) )</code>

Creates a new IntObject with the given float value converted to an int.

## Method Documentation

<h4 id="Compare"></h4>

#### <code>Method Compare : [Int](Type-Int) ( box:[IntObject](Class-monkey.boxes.IntObject) )</code>

Compares IntObjects. Returns a value \<0 if this int value is less than **box**, a value \>0 if this int value is greater than **box**, or 0 if both int values are equal.

<h4 id="Equals"></h4>

#### <code>Method Equals : [Bool](Type-Bool) ( box:[IntObject](Class-monkey.boxes.IntObject) )</code>

Tests IntObjects for equality. Returns true if the values are equal, else false.

<h4 id="ToFloat"></h4>

#### <code>Method ToFloat : [Float](Type-Float) ()</code>

Returns the int value contained in the IntObject converted to a float.

<h4 id="ToInt"></h4>

#### <code>Method ToInt : [Int](Type-Int) ()</code>

Returns the int value contained in the IntObject.

<h4 id="ToString"></h4>

#### <code>Method ToString : [String](Class-monkey.lang.String) ()</code>

Returns the int value contained in the IntObject converted to a string.
