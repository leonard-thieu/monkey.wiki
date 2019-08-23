## Extends

- <code>JsonValue</code>

## Constructors

- <code>[New](#New) ( length:[Int](Type-Int) )</code>
- <code>[New](#New(2)) ( data:[JsonValue](Class-brl.json.JsonValue) )</code>

## Properties

- <code>[Length](#Length) : [Int](Type-Int) ()</code>

## Methods

- <code>[Get](#Get) : [JsonValue](Class-brl.json.JsonValue) ( index:[Int](Type-Int) )</code>
- <code>[GetBool](#GetBool) : [Bool](Type-Bool) ( index:[Int](Type-Int) )</code>
- <code>[GetData](#GetData) : JsonValue[] ()</code>
- <code>[GetFloat](#GetFloat) : [Float](Type-Float) ( index:[Int](Type-Int) )</code>
- <code>[GetInt](#GetInt) : [Int](Type-Int) ( index:[Int](Type-Int) )</code>
- <code>[GetString](#GetString) : [String](Class-monkey.lang.String) ( index:[Int](Type-Int) )</code>
- <code>[PushJson](#PushJson) : [Void](Return-type-Void) ( buf:[StringStack](Class-monkey.stack.StringStack) )</code>
- <code>[Set](#Set) : [Void](Return-type-Void) ( index:[Int](Type-Int), value:[JsonValue](Class-brl.json.JsonValue) )</code>
- <code>[SetBool](#SetBool) : [Void](Return-type-Void) ( index:[Int](Type-Int), value:[Bool](Type-Bool) )</code>
- <code>[SetFloat](#SetFloat) : [Void](Return-type-Void) ( index:[Int](Type-Int), value:[Float](Type-Float) )</code>
- <code>[SetInt](#SetInt) : [Void](Return-type-Void) ( index:[Int](Type-Int), value:[Int](Type-Int) )</code>
- <code>[SetString](#SetString) : [Void](Return-type-Void) ( index:[Int](Type-Int), value:[String](Class-monkey.lang.String) )</code>

## Constructor Documentation

<h3 id="New">

<code>Method New ( length:[Int](Type-Int) )</code>
</h3>

Creates a new array of the given length.

<h3 id="New(2)">

<code>Method New ( data:[JsonValue](Class-brl.json.JsonValue) )</code>
</h3>

Creates a new array with the given data.

## Property Documentation

<h3 id="Length">

<code>Method Length : [Int](Type-Int) ()</code>
</h3>

Returns length of the array.

## Method Documentation

<h3 id="Get">

<code>Method Get : [JsonValue](Class-brl.json.JsonValue) ( index:[Int](Type-Int) )</code>
</h3>

Throws a [JsonError](Class-brl.json.JsonError) if **index** is out of bounds.

Returns a [JsonNull](Class-brl.json.JsonNull) object if element at **index** is null.

<h3 id="GetBool">

<code>Method GetBool : [Bool](Type-Bool) ( index:[Int](Type-Int) )</code>
</h3>

Throws a [JsonError](Class-brl.json.JsonError) if **index** is out of bounds or value at **index** is not a [JsonBool](Class-brl.json.JsonBool).

<h3 id="GetData">

<code>Method GetData : JsonValue[] ()</code>
</h3>

Gets internal array used to contain values.

<h3 id="GetFloat">

<code>Method GetFloat : [Float](Type-Float) ( index:[Int](Type-Int) )</code>
</h3>

Throws a [JsonError](Class-brl.json.JsonError) if **index** is out of bounds or value at **index** is not a [JsonNumber](Class-brl.json.JsonNumber).

<h3 id="GetInt">

<code>Method GetInt : [Int](Type-Int) ( index:[Int](Type-Int) )</code>
</h3>

Throws a [JsonError](Class-brl.json.JsonError) if **index** is out of bounds or value at **index** is not a [JsonNumber](Class-brl.json.JsonNumber).

<h3 id="GetString">

<code>Method GetString : [String](Class-monkey.lang.String) ( index:[Int](Type-Int) )</code>
</h3>

Throws a [JsonError](Class-brl.json.JsonError) if **index** is out of bounds or value at **index** is not a [JsonString](Class-brl.json.JsonString).

<h3 id="PushJson">

<code>Method PushJson : [Void](Return-type-Void) ( buf:[StringStack](Class-monkey.stack.StringStack) )</code>
</h3>

<h3 id="Set">

<code>Method Set : [Void](Return-type-Void) ( index:[Int](Type-Int), value:[JsonValue](Class-brl.json.JsonValue) )</code>
</h3>

Throws a [JsonError](Class-brl.json.JsonError) if **index** is out of bounds.

<h3 id="SetBool">

<code>Method SetBool : [Void](Return-type-Void) ( index:[Int](Type-Int), value:[Bool](Type-Bool) )</code>
</h3>

Throws a [JsonError](Class-brl.json.JsonError) if **index** is out of bounds.

<h3 id="SetFloat">

<code>Method SetFloat : [Void](Return-type-Void) ( index:[Int](Type-Int), value:[Float](Type-Float) )</code>
</h3>

Throws a [JsonError](Class-brl.json.JsonError) if **index** is out of bounds.

<h3 id="SetInt">

<code>Method SetInt : [Void](Return-type-Void) ( index:[Int](Type-Int), value:[Int](Type-Int) )</code>
</h3>

Throws a [JsonError](Class-brl.json.JsonError) if **index** is out of bounds.

<h3 id="SetString">

<code>Method SetString : [Void](Return-type-Void) ( index:[Int](Type-Int), value:[String](Class-monkey.lang.String) )</code>
</h3>

Throws a [JsonError](Class-brl.json.JsonError) if **index** is out of bounds.
