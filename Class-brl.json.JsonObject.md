## Extends

- <code>JsonValue</code>

## Constructors

- <code>[New](#New) ()</code>
- <code>[New](#New(2)) ( json:[String](Class-monkey.lang.String) )</code>
- <code>[New](#New(3)) ( data:[StringMap](Class-monkey.map.StringMap˂V˃) )</code>

## Methods

- <code>[Contains](#Contains) : [Bool](Type-Bool) ( key:[String](Class-monkey.lang.String) )</code>
- <code>[Get](#Get) : [JsonValue](Class-brl.json.JsonValue) ( key:[String](Class-monkey.lang.String), defval:[JsonValue](Class-brl.json.JsonValue) )</code>
- <code>[GetBool](#GetBool) : [Int](Type-Int) ( key:[String](Class-monkey.lang.String), defval:[Bool](Type-Bool) )</code>
- <code>[GetData](#GetData) : [StringMap](Class-monkey.map.StringMap˂V˃) ()</code>
- <code>[GetFloat](#GetFloat) : [Float](Type-Float) ( key:[String](Class-monkey.lang.String), defval:[Float](Type-Float) )</code>
- <code>[GetInt](#GetInt) : [Int](Type-Int) ( key:[String](Class-monkey.lang.String), defval:[Int](Type-Int) )</code>
- <code>[GetString](#GetString) : [String](Class-monkey.lang.String) ( key:[String](Class-monkey.lang.String), defval:[String](Class-monkey.lang.String) )</code>
- <code>[PushJson](#PushJson) : [Void](Return-type-Void) ( buf:[StringStack](Class-monkey.stack.StringStack) )</code>
- <code>[Set](#Set) : [Void](Return-type-Void) ( key:[String](Class-monkey.lang.String), value:[JsonValue](Class-brl.json.JsonValue) )</code>
- <code>[SetBool](#SetBool) : [Void](Return-type-Void) ( key:[String](Class-monkey.lang.String), value:[Bool](Type-Bool) )</code>
- <code>[SetFloat](#SetFloat) : [Void](Return-type-Void) ( key:[String](Class-monkey.lang.String), value:[Float](Type-Float) )</code>
- <code>[SetInt](#SetInt) : [Void](Return-type-Void) ( key:[String](Class-monkey.lang.String), value:[Int](Type-Int) )</code>
- <code>[SetString](#SetString) : [Void](Return-type-Void) ( key:[String](Class-monkey.lang.String), value:[String](Class-monkey.lang.String) )</code>

## Constructor Documentation

<h4 id="New"></h4>

#### <code>Method New ()</code>

Creates a new empty json object.

<h4 id="New(2)"></h4>

#### <code>Method New ( json:[String](Class-monkey.lang.String) )</code>

Creates a new json object from the given JSON string.

Throws a [JsonError](Class-brl.json.JsonError) if **json** is invalid.

<h4 id="New(3)"></h4>

#### <code>Method New ( data:[StringMap](Class-monkey.map.StringMap˂V˃) )</code>

Creates a new json object with the given data.

## Method Documentation

<h4 id="Contains"></h4>

#### <code>Method Contains : [Bool](Type-Bool) ( key:[String](Class-monkey.lang.String) )</code>

Returns true if the json object contains **key**.

<h4 id="Get"></h4>

#### <code>Method Get : [JsonValue](Class-brl.json.JsonValue) ( key:[String](Class-monkey.lang.String), defval:[JsonValue](Class-brl.json.JsonValue) )</code>

Returns **defval** if **key** doesn't exist.

Returns a [JsonNull](Class-brl.json.JsonNull) object if **key** is mapped to null.

<h4 id="GetBool"></h4>

#### <code>Method GetBool : [Int](Type-Int) ( key:[String](Class-monkey.lang.String), defval:[Bool](Type-Bool) )</code>

Returns **defval** if **key** doesn't exist.

Throws a [JsonError](Class-brl.json.JsonError) if value mapped to **key** is not a [JsonBool](Class-brl.json.JsonBool).

<h4 id="GetData"></h4>

#### <code>Method GetData : [StringMap](Class-monkey.map.StringMap˂V˃) ()</code>

Gets the internal map used to represent the object.

<h4 id="GetFloat"></h4>

#### <code>Method GetFloat : [Float](Type-Float) ( key:[String](Class-monkey.lang.String), defval:[Float](Type-Float) )</code>

Returns **defval** if **key** doesn't exist.

Throws a [JsonError](Class-brl.json.JsonError) if value mapped to **key** is not a [JsonNumber](Class-brl.json.JsonNumber).

<h4 id="GetInt"></h4>

#### <code>Method GetInt : [Int](Type-Int) ( key:[String](Class-monkey.lang.String), defval:[Int](Type-Int) )</code>

Returns **defval** if **key** doesn't exist.

Throws a [JsonError](Class-brl.json.JsonError) if value mapped to **key** is not a [JsonNumber](Class-brl.json.JsonNumber).

<h4 id="GetString"></h4>

#### <code>Method GetString : [String](Class-monkey.lang.String) ( key:[String](Class-monkey.lang.String), defval:[String](Class-monkey.lang.String) )</code>

Returns **defval** if **key** doesn't exist.

Throws a [JsonError](Class-brl.json.JsonError) if value mapped to **key** is not a [JsonString](Class-brl.json.JsonString).

<h4 id="PushJson"></h4>

#### <code>Method PushJson : [Void](Return-type-Void) ( buf:[StringStack](Class-monkey.stack.StringStack) )</code>

<h4 id="Set"></h4>

#### <code>Method Set : [Void](Return-type-Void) ( key:[String](Class-monkey.lang.String), value:[JsonValue](Class-brl.json.JsonValue) )</code>

<h4 id="SetBool"></h4>

#### <code>Method SetBool : [Void](Return-type-Void) ( key:[String](Class-monkey.lang.String), value:[Bool](Type-Bool) )</code>

<h4 id="SetFloat"></h4>

#### <code>Method SetFloat : [Void](Return-type-Void) ( key:[String](Class-monkey.lang.String), value:[Float](Type-Float) )</code>

<h4 id="SetInt"></h4>

#### <code>Method SetInt : [Void](Return-type-Void) ( key:[String](Class-monkey.lang.String), value:[Int](Type-Int) )</code>

<h4 id="SetString"></h4>

#### <code>Method SetString : [Void](Return-type-Void) ( key:[String](Class-monkey.lang.String), value:[String](Class-monkey.lang.String) )</code>
