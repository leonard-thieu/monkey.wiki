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

<h4 id="New"></h4>

#### <code>Method New ()</code>

Creates a new BoolObject that contains the value false.

<h4 id="New(2)"></h4>

#### <code>Method New ( value:[Bool](Type-Bool) )</code>

Creates a new BoolObject with the given value.

## Method Documentation

<h4 id="Equals"></h4>

#### <code>Method Equals : [Bool](Type-Bool) ( box:[BoolObject](Class-monkey.boxes.BoolObject) )</code>

Returns 'true' if the value contained in the BoolObject equals the value contained in **box**.

<h4 id="ToBool"></h4>

#### <code>Method ToBool : [Bool](Type-Bool) ()</code>

Returns the bool value contained in the BoolObject.
