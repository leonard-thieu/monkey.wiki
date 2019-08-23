## Extended by

- <code>[JsonArray](Class-brl.json.JsonArray)</code>
- <code>[JsonBool](Class-brl.json.JsonBool)</code>
- <code>[JsonNull](Class-brl.json.JsonNull)</code>
- <code>[JsonNumber](Class-brl.json.JsonNumber)</code>
- <code>[JsonObject](Class-brl.json.JsonObject)</code>
- <code>[JsonString](Class-brl.json.JsonString)</code>

## Methods

- <code>[BoolValue](#BoolValue) : [Bool](Type-Bool) ()</code>
- <code>[FloatValue](#FloatValue) : [Int](Type-Int) ()</code>
- <code>[IntValue](#IntValue) : [Int](Type-Int) ()</code>
- <code>[StringValue](#StringValue) : [String](Class-monkey.lang.String) ()</code>
- <code>[ToJson](#ToJson) : [String](Class-monkey.lang.String) ()</code>

## Method Documentation

<h3 id="BoolValue">

<code>Method BoolValue : [Bool](Type-Bool) ()</code>
</h3>

Throws a [JsonError](Class-brl.json.JsonError) if object is not a [JsonBool](Class-brl.json.JsonBool).

<h3 id="FloatValue">

<code>Method FloatValue : [Int](Type-Int) ()</code>
</h3>

Throws a [JsonError](Class-brl.json.JsonError) if object is not a [JsonNumber](Class-brl.json.JsonNumber).

<h3 id="IntValue">

<code>Method IntValue : [Int](Type-Int) ()</code>
</h3>

Throws a [JsonError](Class-brl.json.JsonError) if object is not a [JsonNumber](Class-brl.json.JsonNumber).

<h3 id="StringValue">

<code>Method StringValue : [String](Class-monkey.lang.String) ()</code>
</h3>

Throws a [JsonError](Class-brl.json.JsonError) if object is not a [JsonString](Class-brl.json.JsonString).

<h3 id="ToJson">

<code>Method ToJson : [String](Class-monkey.lang.String) ()</code>
</h3>

Converts value to a JSON string.
