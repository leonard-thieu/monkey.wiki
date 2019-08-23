Databuffer objects provide storage for arbitrary data.

## Constructors

- <code>[New](#New) ( length:[Int](Type-Int), direct:[Bool](Type-Bool) )</code>

## Properties

- <code>[Length](#Length) : [Int](Type-Int) ()</code>

## Methods

- <code>[CopyBytes](#CopyBytes) : [Void](Return-type-Void) ( srcAddress:[Int](Type-Int), dst:[DataBuffer](Class-brl.databuffer.DataBuffer), dstAddress:[Int](Type-Int), count:[Int](Type-Int) )</code>
- <code>[Discard](#Discard) : [Void](Return-type-Void) ()</code>
- <code>[PeekByte](#PeekByte) : [Int](Type-Int) ( address:[Int](Type-Int) )</code>
- <code>[PeekBytes](#PeekBytes) : [Void](Return-type-Void) ( address:[Int](Type-Int), bytes:[Int](Type-Int), offset:[Int](Type-Int), count:[Int](Type-Int) )</code>
- <code>[PeekFloat](#PeekFloat) : [Float](Type-Float) ( address:[Int](Type-Int) )</code>
- <code>[PeekFloats](#PeekFloats) : [Void](Return-type-Void) ( address:[Int](Type-Int), floats:[Float](Type-Float), offset:[Int](Type-Int), count:[Int](Type-Int) )</code>
- <code>[PeekInt](#PeekInt) : [Int](Type-Int) ( address:[Int](Type-Int) )</code>
- <code>[PeekInts](#PeekInts) : [Void](Return-type-Void) ( address:[Int](Type-Int), ints:[Int](Type-Int), offset:[Int](Type-Int), count:[Int](Type-Int) )</code>
- <code>[PeekShort](#PeekShort) : [Int](Type-Int) ( address:[Int](Type-Int) )</code>
- <code>[PeekShorts](#PeekShorts) : [Void](Return-type-Void) ( address:[Int](Type-Int), shorts:[Int](Type-Int), offset:[Int](Type-Int), count:[Int](Type-Int) )</code>
- <code>[PeekString](#PeekString) : [String](Class-monkey.lang.String) ( address:[Int](Type-Int), encoding:[String](Class-monkey.lang.String) )</code>
- <code>[PeekString](#PeekString(2)) : [String](Class-monkey.lang.String) ( address:[Int](Type-Int), count:[Int](Type-Int), encoding:[String](Class-monkey.lang.String) )</code>
- <code>[PokeByte](#PokeByte) : [Void](Return-type-Void) ( address:[Int](Type-Int), value:[Int](Type-Int) )</code>
- <code>[PokeBytes](#PokeBytes) : [Void](Return-type-Void) ( address:[Int](Type-Int), bytes:[Int](Type-Int), offset:[Int](Type-Int), count:[Int](Type-Int) )</code>
- <code>[PokeFloat](#PokeFloat) : [Void](Return-type-Void) ( address:[Int](Type-Int), value:[Float](Type-Float) )</code>
- <code>[PokeFloats](#PokeFloats) : [Void](Return-type-Void) ( address:[Int](Type-Int), floats:[Float](Type-Float), offset:[Int](Type-Int), count:[Int](Type-Int) )</code>
- <code>[PokeInt](#PokeInt) : [Void](Return-type-Void) ( address:[Int](Type-Int), value:[Int](Type-Int) )</code>
- <code>[PokeInts](#PokeInts) : [Void](Return-type-Void) ( address:[Int](Type-Int), ints:[Int](Type-Int), offset:[Int](Type-Int), count:[Int](Type-Int) )</code>
- <code>[PokeShort](#PokeShort) : [Void](Return-type-Void) ( address:[Int](Type-Int), value:[Int](Type-Int) )</code>
- <code>[PokeShorts](#PokeShorts) : [Void](Return-type-Void) ( address:[Int](Type-Int), shorts:[Int](Type-Int), offset:[Int](Type-Int), count:[Int](Type-Int) )</code>
- <code>[PokeString](#PokeString) : [Int](Type-Int) ( address:[Int](Type-Int), value:[String](Class-monkey.lang.String), encoding:[String](Class-monkey.lang.String) )</code>

## Functions

- <code>[Load](#Load) : [DataBuffer](Class-brl.databuffer.DataBuffer) ( path:[String](Class-monkey.lang.String) )</code>
- <code>[LoadAsync](#LoadAsync) : [Void](Return-type-Void) ( path:[String](Class-monkey.lang.String), onComplete:[IOnLoadDataComplete](Interface-brl.databuffer.IOnLoadDataComplete) )</code>

## Detailed Discussion

Databuffer objects provide storage for arbitrary data.

Data may be written to a databufffer using one of the 'poke' methods, and read from a databuffer using one of the 'peek' methods.

Parameters that specify buffer addresses or array indices for data transfers are not currently range checked. In general, you should always ensure that these are always valid, ie: >=0 And <=length of the buffer/array. Any transfer count parameters should always be >=0, but will always be clipped to make sure no overreads or overwrites occur.

## Constructor Documentation

<h4 id="New"></h4>

#### <code>Method New ( length:[Int](Type-Int), direct:[Bool](Type-Bool) )</code>

Creates a new data buffer of the specified byte length.

Values can be written into the databuffer using the various 'poke' methods, or read using the 'peek' methods.

The **direct** parameter should be set to true when creating VBO databuffers for use with OpenGL on android. Direct databuffers cannot be used for reading/writing streams. This parameter only affects the android target and is ignored on all other targets.

## Property Documentation

<h4 id="Length"></h4>

#### <code>Method Length : [Int](Type-Int) ()</code>

Returns the length, in bytes, of the data buffer.

## Method Documentation

<h4 id="CopyBytes"></h4>

#### <code>Method CopyBytes : [Void](Return-type-Void) ( srcAddress:[Int](Type-Int), dst:[DataBuffer](Class-brl.databuffer.DataBuffer), dstAddress:[Int](Type-Int), count:[Int](Type-Int) )</code>

Copies **count** bytes starting at **srcAddress** from this buffer to **dst**.

<h4 id="Discard"></h4>

#### <code>Method Discard : [Void](Return-type-Void) ()</code>

Releases any resources used by the data buffer.

Once discarded, a data buffer should not be used again.

<h4 id="PeekByte"></h4>

#### <code>Method PeekByte : [Int](Type-Int) ( address:[Int](Type-Int) )</code>

Returns the 8 bit byte contained in the databuffer at **address**.

<h4 id="PeekBytes"></h4>

#### <code>Method PeekBytes : [Void](Return-type-Void) ( address:[Int](Type-Int), bytes:[Int](Type-Int), offset:[Int](Type-Int), count:[Int](Type-Int) )</code>

Copies **count** bytes starting at **address** from the databuffer to **bytes**.

Data is written to **bytes** starting at index **offset**.

<h4 id="PeekFloat"></h4>

#### <code>Method PeekFloat : [Float](Type-Float) ( address:[Int](Type-Int) )</code>

Returns the 32 bit float value stored in the data buffer at **address**.

<h4 id="PeekFloats"></h4>

#### <code>Method PeekFloats : [Void](Return-type-Void) ( address:[Int](Type-Int), floats:[Float](Type-Float), offset:[Int](Type-Int), count:[Int](Type-Int) )</code>

Copies **count** 32 bit floats starting at **address** from the databuffer to **bytes**.

Data is written to **data** starting at index **offset**.

<h4 id="PeekInt"></h4>

#### <code>Method PeekInt : [Int](Type-Int) ( address:[Int](Type-Int) )</code>

Returns the 32 bit int value contained in the data buffer at **address**.

<h4 id="PeekInts"></h4>

#### <code>Method PeekInts : [Void](Return-type-Void) ( address:[Int](Type-Int), ints:[Int](Type-Int), offset:[Int](Type-Int), count:[Int](Type-Int) )</code>

Copies **count** 32 bit ints starting at **address** from the databuffer to **bytes**.

Data is written to **ints** starting at index **offset**.

<h4 id="PeekShort"></h4>

#### <code>Method PeekShort : [Int](Type-Int) ( address:[Int](Type-Int) )</code>

Returns the 16 bit int value contained in the data buffer at **address**.

<h4 id="PeekShorts"></h4>

#### <code>Method PeekShorts : [Void](Return-type-Void) ( address:[Int](Type-Int), shorts:[Int](Type-Int), offset:[Int](Type-Int), count:[Int](Type-Int) )</code>

Copies **count** 16 bit shorts starting at **address** from the databuffer to **bytes**.

Data is written to **shorts** starting at index **offset**.

<h4 id="PeekString"></h4>

#### <code>Method PeekString : [String](Class-monkey.lang.String) ( address:[Int](Type-Int), encoding:[String](Class-monkey.lang.String) )</code>

Peeks and returns a string from the data buffer.

Data is read from **address** up until the end of the data buffer.

The **encoding** parameter should be one of:

| Encoding | Description |
| --- | --- |
| "utf8" | Unicode |
| "ascii" | 8 bit ascii |

<h4 id="PeekString(2)"></h4>

#### <code>Method PeekString : [String](Class-monkey.lang.String) ( address:[Int](Type-Int), count:[Int](Type-Int), encoding:[String](Class-monkey.lang.String) )</code>

Peeks and returns a string from the data buffer.

Up to **count** bytes are read from the data buffer starting from **address**.

The **encoding** parameter should be one of:

| Encoding | Description |
| --- | --- |
| "utf8" | Unicode |
| "ascii" | 8 bit ascii |

<h4 id="PokeByte"></h4>

#### <code>Method PokeByte : [Void](Return-type-Void) ( address:[Int](Type-Int), value:[Int](Type-Int) )</code>

Writes an 8 bit byte into the data buffer at **address**.

<h4 id="PokeBytes"></h4>

#### <code>Method PokeBytes : [Void](Return-type-Void) ( address:[Int](Type-Int), bytes:[Int](Type-Int), offset:[Int](Type-Int), count:[Int](Type-Int) )</code>

Copies **count** 8 bit bytes from the **bytes** array to the databuffer.

**offset** is the starting index within the source array, and **address** is the starting byte address within the databuffer.

<h4 id="PokeFloat"></h4>

#### <code>Method PokeFloat : [Void](Return-type-Void) ( address:[Int](Type-Int), value:[Float](Type-Float) )</code>

Writes a 32 bit float value into the data buffer at **address**.

<h4 id="PokeFloats"></h4>

#### <code>Method PokeFloats : [Void](Return-type-Void) ( address:[Int](Type-Int), floats:[Float](Type-Float), offset:[Int](Type-Int), count:[Int](Type-Int) )</code>

Copies **count** 32 bit floats from the **floats** array to the databuffer.

**offset** is the starting index within the source array, and **address** is the starting byte address within the databuffer.

<h4 id="PokeInt"></h4>

#### <code>Method PokeInt : [Void](Return-type-Void) ( address:[Int](Type-Int), value:[Int](Type-Int) )</code>

Writes a 32 bit int value into the data buffer at **address**.

<h4 id="PokeInts"></h4>

#### <code>Method PokeInts : [Void](Return-type-Void) ( address:[Int](Type-Int), ints:[Int](Type-Int), offset:[Int](Type-Int), count:[Int](Type-Int) )</code>

Copies **count** 32 bit ints from the **ints** array to the databuffer.

**offset** is the starting index within the source array, and **address** is the starting byte address within the databuffer.

<h4 id="PokeShort"></h4>

#### <code>Method PokeShort : [Void](Return-type-Void) ( address:[Int](Type-Int), value:[Int](Type-Int) )</code>

Writes a 16 bit int value into the data buffer at **address**.

<h4 id="PokeShorts"></h4>

#### <code>Method PokeShorts : [Void](Return-type-Void) ( address:[Int](Type-Int), shorts:[Int](Type-Int), offset:[Int](Type-Int), count:[Int](Type-Int) )</code>

Copies **count** 16 bit shorts from the **shorts** array to the databuffer.

**offset** is the starting index within the source array, and **address** is the starting byte address within the databuffer.

<h4 id="PokeString"></h4>

#### <code>Method PokeString : [Int](Type-Int) ( address:[Int](Type-Int), value:[String](Class-monkey.lang.String), encoding:[String](Class-monkey.lang.String) )</code>

Pokes **value** into the data buffer at location **address**.

The **encoding** parameter should be one of:

| Encoding | Description |
| --- | --- |
| "utf8" | Unicode |
| "ascii" | 8 bit ascii |

The returned value is the number of bytes poked into the databuffer.

## Function Documentation

<h4 id="Load"></h4>

#### <code>Function Load : [DataBuffer](Class-brl.databuffer.DataBuffer) ( path:[String](Class-monkey.lang.String) )</code>

Creates and returns a databuffer containing the binary contents of the specified file.

If the file does not exist or cannot be read, null is returned instead.

#### See also

- [Resource paths](Resource-paths-in-monkey)

<h4 id="LoadAsync"></h4>

#### <code>Function LoadAsync : [Void](Return-type-Void) ( path:[String](Class-monkey.lang.String), onComplete:[IOnLoadDataComplete](Interface-brl.databuffer.IOnLoadDataComplete) )</code>

Loads a databuffer asynchronously.

When data has finished loading, the [OnLoadDataComplete](Interface-brl.databuffer.IOnLoadDataComplete#OnLoadDataComplete) method of the **onComplete** object is called.

#### See also

- [Resource paths](Resource-paths-in-monkey)
