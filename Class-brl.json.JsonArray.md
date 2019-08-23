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

<h4 id="New"></h4>

#### <code>Method New ( length:[Int](Type-Int) )</code>

Creates a new array of the given length.

<h4 id="New(2)"></h4>

#### <code>Method New ( data:[JsonValue](Class-brl.json.JsonValue) )</code>

Creates a new array with the given data.

## Property Documentation

<h4 id="Length"></h4>

#### <code>Method Length : [Int](Type-Int) ()</code>

Returns length of the array.

## Method Documentation

<h4 id="Get"></h4>

#### <code>Method Get : [JsonValue](Class-brl.json.JsonValue) ( index:[Int](Type-Int) )</code>

Throws a [JsonError](Class-brl.json.JsonError) if **index** is out of bounds.

Returns a [JsonNull](Class-brl.json.JsonNull) object if element at **index** is null.

<h4 id="GetBool"></h4>

#### <code>Method GetBool : [Bool](Type-Bool) ( index:[Int](Type-Int) )</code>

Throws a [JsonError](Class-brl.json.JsonError) if **index** is out of bounds or value at **index** is not a [JsonBool](Class-brl.json.JsonBool).

<h4 id="GetData"></h4>

#### <code>Method GetData : JsonValue[] ()</code>

Gets internal array used to contain values.

<h4 id="GetFloat"></h4>

#### <code>Method GetFloat : [Float](Type-Float) ( index:[Int](Type-Int) )</code>

Throws a [JsonError](Class-brl.json.JsonError) if **index** is out of bounds or value at **index** is not a [JsonNumber](Class-brl.json.JsonNumber).

<h4 id="GetInt"></h4>

#### <code>Method GetInt : [Int](Type-Int) ( index:[Int](Type-Int) )</code>

Throws a [JsonError](Class-brl.json.JsonError) if **index** is out of bounds or value at **index** is not a [JsonNumber](Class-brl.json.JsonNumber).

<h4 id="GetString"></h4>

#### <code>Method GetString : [String](Class-monkey.lang.String) ( index:[Int](Type-Int) )</code>

Throws a [JsonError](Class-brl.json.JsonError) if **index** is out of bounds or value at **index** is not a [JsonString](Class-brl.json.JsonString).

<h4 id="PushJson"></h4>

#### <code>Method PushJson : [Void](Return-type-Void) ( buf:[StringStack](Class-monkey.stack.StringStack) )</code>

<h4 id="Set"></h4>

#### <code>Method Set : [Void](Return-type-Void) ( index:[Int](Type-Int), value:[JsonValue](Class-brl.json.JsonValue) )</code>

Throws a [JsonError](Class-brl.json.JsonError) if **index** is out of bounds.

<h4 id="SetBool"></h4>

#### <code>Method SetBool : [Void](Return-type-Void) ( index:[Int](Type-Int), value:[Bool](Type-Bool) )</code>

Throws a [JsonError](Class-brl.json.JsonError) if **index** is out of bounds.

<h4 id="SetFloat"></h4>

#### <code>Method SetFloat : [Void](Return-type-Void) ( index:[Int](Type-Int), value:[Float](Type-Float) )</code>

Throws a [JsonError](Class-brl.json.JsonError) if **index** is out of bounds.

<h4 id="SetInt"></h4>

#### <code>Method SetInt : [Void](Return-type-Void) ( index:[Int](Type-Int), value:[Int](Type-Int) )</code>

Throws a [JsonError](Class-brl.json.JsonError) if **index** is out of bounds.

<h4 id="SetString"></h4>

#### <code>Method SetString : [Void](Return-type-Void) ( index:[Int](Type-Int), value:[String](Class-monkey.lang.String) )</code>

Throws a [JsonError](Class-brl.json.JsonError) if **index** is out of bounds.
