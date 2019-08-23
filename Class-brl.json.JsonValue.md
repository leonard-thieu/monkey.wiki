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

<h4 id="BoolValue"></h4>

#### <code>Method BoolValue : [Bool](Type-Bool) ()</code>

Throws a [JsonError](Class-brl.json.JsonError) if object is not a [JsonBool](Class-brl.json.JsonBool).

<h4 id="FloatValue"></h4>

#### <code>Method FloatValue : [Int](Type-Int) ()</code>

Throws a [JsonError](Class-brl.json.JsonError) if object is not a [JsonNumber](Class-brl.json.JsonNumber).

<h4 id="IntValue"></h4>

#### <code>Method IntValue : [Int](Type-Int) ()</code>

Throws a [JsonError](Class-brl.json.JsonError) if object is not a [JsonNumber](Class-brl.json.JsonNumber).

<h4 id="StringValue"></h4>

#### <code>Method StringValue : [String](Class-monkey.lang.String) ()</code>

Throws a [JsonError](Class-brl.json.JsonError) if object is not a [JsonString](Class-brl.json.JsonString).

<h4 id="ToJson"></h4>

#### <code>Method ToJson : [String](Class-monkey.lang.String) ()</code>

Converts value to a JSON string.
