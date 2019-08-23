## Extends

- <code>JsonValue</code>

## Constructors

- <code>[New](#New) ()</code>
- <code>[New](#New(2)) ( json:[String](Class-monkey.lang.String) )</code>
- <code>[New](#New(3)) ( data:[StringMap](Class-monkey.map.StringMap) )</code>

## Methods

- <code>[Contains](#Contains) : [Bool](Type-Bool) ( key:[String](Class-monkey.lang.String) )</code>
- <code>[Get](#Get) : [JsonValue](Class-brl.json.JsonValue) ( key:[String](Class-monkey.lang.String), defval:[JsonValue](Class-brl.json.JsonValue) )</code>
- <code>[GetBool](#GetBool) : [Int](Type-Int) ( key:[String](Class-monkey.lang.String), defval:[Bool](Type-Bool) )</code>
- <code>[GetData](#GetData) : [StringMap](Class-monkey.map.StringMap) ()</code>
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

<h3 id="New">

<code>Method New ()</code>
</h3>

Creates a new empty json object.

<h3 id="New(2)">

<code>Method New ( json:[String](Class-monkey.lang.String) )</code>
</h3>

Creates a new json object from the given JSON string.

Throws a [JsonError](Class-brl.json.JsonError) if **json** is invalid.

<h3 id="New(3)">

<code>Method New ( data:[StringMap](Class-monkey.map.StringMap) )</code>
</h3>

Creates a new json object with the given data.

## Method Documentation

<h3 id="Contains">

<code>Method Contains : [Bool](Type-Bool) ( key:[String](Class-monkey.lang.String) )</code>
</h3>

Returns true if the json object contains **key**.

<h3 id="Get">

<code>Method Get : [JsonValue](Class-brl.json.JsonValue) ( key:[String](Class-monkey.lang.String), defval:[JsonValue](Class-brl.json.JsonValue) )</code>
</h3>

Returns **defval** if **key** doesn't exist.

Returns a [JsonNull](Class-brl.json.JsonNull) object if **key** is mapped to null.

<h3 id="GetBool">

<code>Method GetBool : [Int](Type-Int) ( key:[String](Class-monkey.lang.String), defval:[Bool](Type-Bool) )</code>
</h3>

Returns **defval** if **key** doesn't exist.

Throws a [JsonError](Class-brl.json.JsonError) if value mapped to **key** is not a [JsonBool](Class-brl.json.JsonBool).

<h3 id="GetData">

<code>Method GetData : [StringMap](Class-monkey.map.StringMap) ()</code>
</h3>

Gets the internal map used to represent the object.

<h3 id="GetFloat">

<code>Method GetFloat : [Float](Type-Float) ( key:[String](Class-monkey.lang.String), defval:[Float](Type-Float) )</code>
</h3>

Returns **defval** if **key** doesn't exist.

Throws a [JsonError](Class-brl.json.JsonError) if value mapped to **key** is not a [JsonNumber](Class-brl.json.JsonNumber).

<h3 id="GetInt">

<code>Method GetInt : [Int](Type-Int) ( key:[String](Class-monkey.lang.String), defval:[Int](Type-Int) )</code>
</h3>

Returns **defval** if **key** doesn't exist.

Throws a [JsonError](Class-brl.json.JsonError) if value mapped to **key** is not a [JsonNumber](Class-brl.json.JsonNumber).

<h3 id="GetString">

<code>Method GetString : [String](Class-monkey.lang.String) ( key:[String](Class-monkey.lang.String), defval:[String](Class-monkey.lang.String) )</code>
</h3>

Returns **defval** if **key** doesn't exist.

Throws a [JsonError](Class-brl.json.JsonError) if value mapped to **key** is not a [JsonString](Class-brl.json.JsonString).

<h3 id="PushJson">

<code>Method PushJson : [Void](Return-type-Void) ( buf:[StringStack](Class-monkey.stack.StringStack) )</code>
</h3>

<h3 id="Set">

<code>Method Set : [Void](Return-type-Void) ( key:[String](Class-monkey.lang.String), value:[JsonValue](Class-brl.json.JsonValue) )</code>
</h3>

<h3 id="SetBool">

<code>Method SetBool : [Void](Return-type-Void) ( key:[String](Class-monkey.lang.String), value:[Bool](Type-Bool) )</code>
</h3>

<h3 id="SetFloat">

<code>Method SetFloat : [Void](Return-type-Void) ( key:[String](Class-monkey.lang.String), value:[Float](Type-Float) )</code>
</h3>

<h3 id="SetInt">

<code>Method SetInt : [Void](Return-type-Void) ( key:[String](Class-monkey.lang.String), value:[Int](Type-Int) )</code>
</h3>

<h3 id="SetString">

<code>Method SetString : [Void](Return-type-Void) ( key:[String](Class-monkey.lang.String), value:[String](Class-monkey.lang.String) )</code>
</h3>
