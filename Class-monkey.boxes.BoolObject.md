The BoolObject box class can be used to encapsulate an bool value inside an object.

## Constructors

- <code>[New](#New) ()</code>
- <code>[New](#New(2)) ( value:[Bool](Type-Bool) )</code>

## Methods

- <code>[Equals](#Equals) : [Bool](Type-Bool) ( box:[BoolObject](Class-monkey.boxes.BoolObject) )</code>
- <code>[ToBool](#ToBool) : [Bool](Type-Bool) ()</code>

## Detailed Discussion

The BoolObject box class can be used to encapsulate an bool value inside an object.

## Constructor Documentation

<h3 id="New">

<code>Method New ()</code>
</h3>

Creates a new BoolObject that contains the value false.

<h3 id="New(2)">

<code>Method New ( value:[Bool](Type-Bool) )</code>
</h3>

Creates a new BoolObject with the given value.

## Method Documentation

<h3 id="Equals">

<code>Method Equals : [Bool](Type-Bool) ( box:[BoolObject](Class-monkey.boxes.BoolObject) )</code>
</h3>

Returns 'true' if the value contained in the BoolObject equals the value contained in **box**.

<h3 id="ToBool">

<code>Method ToBool : [Bool](Type-Bool) ()</code>
</h3>

Returns the bool value contained in the BoolObject.
