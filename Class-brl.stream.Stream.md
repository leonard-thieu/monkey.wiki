Streams are used to read or write data in a sequential manner.

## Extended by

- <code>[DataStream](Class-brl.datastream.DataStream)</code>
- <code>[FileStream](Class-brl.filestream.FileStream)</code>
- <code>[TcpStream](Class-brl.tcpstream.TcpStream)</code>

## Properties

- <code>[Eof](#Eof) : [Int](Type-Int) ()</code>
- <code>[Length](#Length) : [Int](Type-Int) ()</code>
- <code>[Position](#Position) : [Int](Type-Int) ()</code>

## Methods

- <code>[Close](#Close) : [Void](Return-type-Void) ()</code>
- <code>[Read](#Read) : [Int](Type-Int) ( buffer:[DataBuffer](Class-brl.databuffer.DataBuffer), offset:[Int](Type-Int), count:[Int](Type-Int) )</code>
- <code>[ReadAll](#ReadAll) : [DataBuffer](Class-brl.databuffer.DataBuffer) ()</code>
- <code>[ReadAll](#ReadAll(2)) : [Void](Return-type-Void) ( buffer:[DataBuffer](Class-brl.databuffer.DataBuffer), offset:[Int](Type-Int), count:[Int](Type-Int) )</code>
- <code>[ReadByte](#ReadByte) : [Int](Type-Int) ()</code>
- <code>[ReadFloat](#ReadFloat) : [Float](Type-Float) ()</code>
- <code>[ReadInt](#ReadInt) : [Int](Type-Int) ()</code>
- <code>[ReadShort](#ReadShort) : [Int](Type-Int) ()</code>
- <code>[ReadString](#ReadString) : [String](Class-monkey.lang.String) ( encoding:[String](Class-monkey.lang.String) )</code>
- <code>[ReadString](#ReadString(2)) : [String](Class-monkey.lang.String) ( count:[Int](Type-Int), encoding:[String](Class-monkey.lang.String) )</code>
- <code>[Seek](#Seek) : [Int](Type-Int) ( position:[Int](Type-Int) )</code>
- <code>[Write](#Write) : [Int](Type-Int) ( buffer:[DataBuffer](Class-brl.databuffer.DataBuffer), offset:[Int](Type-Int), count:[Int](Type-Int) )</code>
- <code>[WriteAll](#WriteAll) : [Void](Return-type-Void) ( buffer:[DataBuffer](Class-brl.databuffer.DataBuffer), offset:[Int](Type-Int), count:[Int](Type-Int) )</code>
- <code>[WriteByte](#WriteByte) : [Void](Return-type-Void) ( value:[Int](Type-Int) )</code>
- <code>[WriteFloat](#WriteFloat) : [Void](Return-type-Void) ( value:[Float](Type-Float) )</code>
- <code>[WriteInt](#WriteInt) : [Void](Return-type-Void) ( value:[Int](Type-Int) )</code>
- <code>[WriteShort](#WriteShort) : [Void](Return-type-Void) ( value:[Int](Type-Int) )</code>
- <code>[WriteString](#WriteString) : [Void](Return-type-Void) ( value:[String](Class-monkey.lang.String), encoding:[String](Class-monkey.lang.String) )</code>

## Detailed Discussion

Streams are used to read or write data in a sequential manner.

The low level [Read](#Read) and [Write](#Write) methods can be used to transfer data directly to/from databuffer objects. These methods return the number of bytes actually transferred, which may be less than requested if an IO error occurs or end-of-file is reached.

The higher level read and write methods will throw a [StreamReadError](Class-brl.stream.StreamError) or [StreamWriteError](Class-brl.stream.StreamWriteError) exception if an IO error occurs or end-file-file is reached during processing.

The [Eof](#Eof) method can be used detect end-of-file status when reading a stream. If this method returns a non-0 value, there is no data left to be read.

Some types of streams are also seekable, meaning they support an internal 'position' variable that controls where data is read/written and may be manually modified.

## Property Documentation

<h3 id="Eof">

<code>Method Eof : [Int](Type-Int) ()</code>
</h3>

Returns 1 if end-of-file has been reached, -1 if an IO error has occurred or 0 if the stream can be read.

<h3 id="Length">

<code>Method Length : [Int](Type-Int) ()</code>
</h3>

Returns the stream length if the stream is seekable, else 0.

<h3 id="Position">

<code>Method Position : [Int](Type-Int) ()</code>
</h3>

Returns the read/write position within the stream if the stream is seekable, else 0.

## Method Documentation

<h3 id="Close">

<code>Method Close : [Void](Return-type-Void) ()</code>
</h3>

Closes the stream and released any OS resources in use.

This method should always be used when you are finished with a stream.

<h3 id="Read">

<code>Method Read : [Int](Type-Int) ( buffer:[DataBuffer](Class-brl.databuffer.DataBuffer), offset:[Int](Type-Int), count:[Int](Type-Int) )</code>
</h3>

Reads **count** bytes from the stream into **databuffer**, starting at address **offset** within the databuffer.

Returns the number of bytes actually read. This may be less than **count** if an IO error occurs or end-of-file has been reached.

If **count** is non-zero, this method will block until either at least 1 byte is available to be read, an IO error occurs or end-of-file has been reached.

<h3 id="ReadAll">

<code>Method ReadAll : [DataBuffer](Class-brl.databuffer.DataBuffer) ()</code>
</h3>

Reads all remaining bytes from the stream into a databuffer.

<h3 id="ReadAll(2)">

<code>Method ReadAll : [Void](Return-type-Void) ( buffer:[DataBuffer](Class-brl.databuffer.DataBuffer), offset:[Int](Type-Int), count:[Int](Type-Int) )</code>
</h3>

Reads **count** bytes from the stream into **databuffer**, starting at address **offset** within the databuffer.

If **count** is non-zero, this method will block until all bytes have been read.

A [StreamReadError](Class-brl.stream.StreamError) is thrown if not all bytes could be read.

<h3 id="ReadByte">

<code>Method ReadByte : [Int](Type-Int) ()</code>
</h3>

Reads an 8 bit byte from the stream.

A [StreamReadError](Class-brl.stream.StreamError) will be thrown if a value could not be read.

<h3 id="ReadFloat">

<code>Method ReadFloat : [Float](Type-Float) ()</code>
</h3>

Reads a 32 bit float value from the stream.

A [StreamReadError](Class-brl.stream.StreamError) will be thrown if a value could not be read.

<h3 id="ReadInt">

<code>Method ReadInt : [Int](Type-Int) ()</code>
</h3>

Reads a 32 bit int value from the stream.

A [StreamReadError](Class-brl.stream.StreamError) will be thrown if a value could not be read.

<h3 id="ReadShort">

<code>Method ReadShort : [Int](Type-Int) ()</code>
</h3>

Reads a 16 bit int value from the stream.

A [StreamReadError](Class-brl.stream.StreamError) will be thrown if a value could not be read.

<h3 id="ReadString">

<code>Method ReadString : [String](Class-monkey.lang.String) ( encoding:[String](Class-monkey.lang.String) )</code>
</h3>

Reads all bytes from the stream until end-of-file and converts them to a string using the given **encoding**.

**encoding** should be `utf8` or `ascii`.

<h3 id="ReadString(2)">

<code>Method ReadString : [String](Class-monkey.lang.String) ( count:[Int](Type-Int), encoding:[String](Class-monkey.lang.String) )</code>
</h3>

Reads **count** bytes from the stream and converts them to a string using the given **encoding**.

**encoding** should be `utf8` or `ascii`.

<h3 id="Seek">

<code>Method Seek : [Int](Type-Int) ( position:[Int](Type-Int) )</code>
</h3>

If the stream is seekable, adjusts the read/write position within the stream and returns the new read/write position.

<h3 id="Write">

<code>Method Write : [Int](Type-Int) ( buffer:[DataBuffer](Class-brl.databuffer.DataBuffer), offset:[Int](Type-Int), count:[Int](Type-Int) )</code>
</h3>

Writes **count** bytes from **databuffer** to the stream, starting at address **offset** within the databuffer.

Returns the number of bytes actually written. This will be the same as **count** unless an IO error has occured.

This method may block if the underlying stream is full.

<h3 id="WriteAll">

<code>Method WriteAll : [Void](Return-type-Void) ( buffer:[DataBuffer](Class-brl.databuffer.DataBuffer), offset:[Int](Type-Int), count:[Int](Type-Int) )</code>
</h3>

Writes **count** bytes from **databuffer** to the stream, starting at address **offset** within the databuffer.

A [StreamWriteError](Class-brl.stream.StreamWriteError) is thrown if not all bytes could be written.

<h3 id="WriteByte">

<code>Method WriteByte : [Void](Return-type-Void) ( value:[Int](Type-Int) )</code>
</h3>

Writes an 8 bit byte to the stream.

A [StreamWriteError](Class-brl.stream.StreamWriteError) will be thrown if **value** could not be written.

<h3 id="WriteFloat">

<code>Method WriteFloat : [Void](Return-type-Void) ( value:[Float](Type-Float) )</code>
</h3>

Writes a 32 bit float value to the stream.

A [StreamWriteError](Class-brl.stream.StreamWriteError) will be thrown if **value** could not be written.

<h3 id="WriteInt">

<code>Method WriteInt : [Void](Return-type-Void) ( value:[Int](Type-Int) )</code>
</h3>

Writes a 32 bit int value to the stream.

A [StreamWriteError](Class-brl.stream.StreamWriteError) will be thrown if **value** could not be written.

<h3 id="WriteShort">

<code>Method WriteShort : [Void](Return-type-Void) ( value:[Int](Type-Int) )</code>
</h3>

Write a 16 bit int value to the stream.

A [StreamWriteError](Class-brl.stream.StreamWriteError) will be thrown if **value** could not be written.

<h3 id="WriteString">

<code>Method WriteString : [Void](Return-type-Void) ( value:[String](Class-monkey.lang.String), encoding:[String](Class-monkey.lang.String) )</code>
</h3>

Writes a string to the stream using the given **encoding**.

**encoding** should be `utf8` or `ascii`.
