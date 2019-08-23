A datastream allows you to read and write data to and from a databuffer in a stream-like way.

## Extends

- <code>Stream</code>

## Constructors

- <code>[New](#New) ( data:[DataBuffer](Class-brl.databuffer.DataBuffer), offset:[Int](Type-Int) )</code>
- <code>[New](#New(2)) ( data:[DataBuffer](Class-brl.databuffer.DataBuffer), offset:[Int](Type-Int), length:[Int](Type-Int) )</code>

## Properties

- <code>[Data](#Data) : [DataBuffer](Class-brl.databuffer.DataBuffer) ()</code>
- <code>[Length](#Length) : [Int](Type-Int) ()</code>
- <code>[Offset](#Offset) : [Int](Type-Int) ()</code>

## Detailed Discussion

A datastream allows you to read and write data to and from a databuffer in a stream-like way.

## Constructor Documentation

<h4 id="New"></h4>

#### <code>Method New ( data:[DataBuffer](Class-brl.databuffer.DataBuffer), offset:[Int](Type-Int) )</code>

Creates a datastream that wraps the specified databuffer.

The wrapped range of data begins at byte address **offset** and extends to the end of the buffer. Data outside this range will not be modified by any stream operations.

<h4 id="New(2)"></h4>

#### <code>Method New ( data:[DataBuffer](Class-brl.databuffer.DataBuffer), offset:[Int](Type-Int), length:[Int](Type-Int) )</code>

Creates a datastream that wraps the specified databuffer.

The wrapped range of data begins at byte address **offset** and extends for **length** bytes. Data outside of this range will not be modified by any stream operations.

## Property Documentation

<h4 id="Data"></h4>

#### <code>Method Data : [DataBuffer](Class-brl.databuffer.DataBuffer) ()</code>

Returns the databuffer object wrapped by this datastream.

<h4 id="Length"></h4>

#### <code>Method Length : [Int](Type-Int) ()</code>

Returns the length of the data in the databuffer object wrapped by this datastream.

<h4 id="Offset"></h4>

#### <code>Method Offset : [Int](Type-Int) ()</code>

Returns the start offset of the data in the databuffer object wrapped by this datastream.
