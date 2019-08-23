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

<h4 id="Eof"></h4>

#### <code>Method Eof : [Int](Type-Int) ()</code>

Returns 1 if end-of-file has been reached, -1 if an IO error has occurred or 0 if the stream can be read.

<h4 id="Length"></h4>

#### <code>Method Length : [Int](Type-Int) ()</code>

Returns the stream length if the stream is seekable, else 0.

<h4 id="Position"></h4>

#### <code>Method Position : [Int](Type-Int) ()</code>

Returns the read/write position within the stream if the stream is seekable, else 0.

## Method Documentation

<h4 id="Close"></h4>

#### <code>Method Close : [Void](Return-type-Void) ()</code>

Closes the stream and released any OS resources in use.

This method should always be used when you are finished with a stream.

<h4 id="Read"></h4>

#### <code>Method Read : [Int](Type-Int) ( buffer:[DataBuffer](Class-brl.databuffer.DataBuffer), offset:[Int](Type-Int), count:[Int](Type-Int) )</code>

Reads **count** bytes from the stream into **databuffer**, starting at address **offset** within the databuffer.

Returns the number of bytes actually read. This may be less than **count** if an IO error occurs or end-of-file has been reached.

If **count** is non-zero, this method will block until either at least 1 byte is available to be read, an IO error occurs or end-of-file has been reached.

<h4 id="ReadAll"></h4>

#### <code>Method ReadAll : [DataBuffer](Class-brl.databuffer.DataBuffer) ()</code>

Reads all remaining bytes from the stream into a databuffer.

<h4 id="ReadAll(2)"></h4>

#### <code>Method ReadAll : [Void](Return-type-Void) ( buffer:[DataBuffer](Class-brl.databuffer.DataBuffer), offset:[Int](Type-Int), count:[Int](Type-Int) )</code>

Reads **count** bytes from the stream into **databuffer**, starting at address **offset** within the databuffer.

If **count** is non-zero, this method will block until all bytes have been read.

A [StreamReadError](Class-brl.stream.StreamError) is thrown if not all bytes could be read.

<h4 id="ReadByte"></h4>

#### <code>Method ReadByte : [Int](Type-Int) ()</code>

Reads an 8 bit byte from the stream.

A [StreamReadError](Class-brl.stream.StreamError) will be thrown if a value could not be read.

<h4 id="ReadFloat"></h4>

#### <code>Method ReadFloat : [Float](Type-Float) ()</code>

Reads a 32 bit float value from the stream.

A [StreamReadError](Class-brl.stream.StreamError) will be thrown if a value could not be read.

<h4 id="ReadInt"></h4>

#### <code>Method ReadInt : [Int](Type-Int) ()</code>

Reads a 32 bit int value from the stream.

A [StreamReadError](Class-brl.stream.StreamError) will be thrown if a value could not be read.

<h4 id="ReadShort"></h4>

#### <code>Method ReadShort : [Int](Type-Int) ()</code>

Reads a 16 bit int value from the stream.

A [StreamReadError](Class-brl.stream.StreamError) will be thrown if a value could not be read.

<h4 id="ReadString"></h4>

#### <code>Method ReadString : [String](Class-monkey.lang.String) ( encoding:[String](Class-monkey.lang.String) )</code>

Reads all bytes from the stream until end-of-file and converts them to a string using the given **encoding**.

**encoding** should be `utf8` or `ascii`.

<h4 id="ReadString(2)"></h4>

#### <code>Method ReadString : [String](Class-monkey.lang.String) ( count:[Int](Type-Int), encoding:[String](Class-monkey.lang.String) )</code>

Reads **count** bytes from the stream and converts them to a string using the given **encoding**.

**encoding** should be `utf8` or `ascii`.

<h4 id="Seek"></h4>

#### <code>Method Seek : [Int](Type-Int) ( position:[Int](Type-Int) )</code>

If the stream is seekable, adjusts the read/write position within the stream and returns the new read/write position.

<h4 id="Write"></h4>

#### <code>Method Write : [Int](Type-Int) ( buffer:[DataBuffer](Class-brl.databuffer.DataBuffer), offset:[Int](Type-Int), count:[Int](Type-Int) )</code>

Writes **count** bytes from **databuffer** to the stream, starting at address **offset** within the databuffer.

Returns the number of bytes actually written. This will be the same as **count** unless an IO error has occured.

This method may block if the underlying stream is full.

<h4 id="WriteAll"></h4>

#### <code>Method WriteAll : [Void](Return-type-Void) ( buffer:[DataBuffer](Class-brl.databuffer.DataBuffer), offset:[Int](Type-Int), count:[Int](Type-Int) )</code>

Writes **count** bytes from **databuffer** to the stream, starting at address **offset** within the databuffer.

A [StreamWriteError](Class-brl.stream.StreamWriteError) is thrown if not all bytes could be written.

<h4 id="WriteByte"></h4>

#### <code>Method WriteByte : [Void](Return-type-Void) ( value:[Int](Type-Int) )</code>

Writes an 8 bit byte to the stream.

A [StreamWriteError](Class-brl.stream.StreamWriteError) will be thrown if **value** could not be written.

<h4 id="WriteFloat"></h4>

#### <code>Method WriteFloat : [Void](Return-type-Void) ( value:[Float](Type-Float) )</code>

Writes a 32 bit float value to the stream.

A [StreamWriteError](Class-brl.stream.StreamWriteError) will be thrown if **value** could not be written.

<h4 id="WriteInt"></h4>

#### <code>Method WriteInt : [Void](Return-type-Void) ( value:[Int](Type-Int) )</code>

Writes a 32 bit int value to the stream.

A [StreamWriteError](Class-brl.stream.StreamWriteError) will be thrown if **value** could not be written.

<h4 id="WriteShort"></h4>

#### <code>Method WriteShort : [Void](Return-type-Void) ( value:[Int](Type-Int) )</code>

Write a 16 bit int value to the stream.

A [StreamWriteError](Class-brl.stream.StreamWriteError) will be thrown if **value** could not be written.

<h4 id="WriteString"></h4>

#### <code>Method WriteString : [Void](Return-type-Void) ( value:[String](Class-monkey.lang.String), encoding:[String](Class-monkey.lang.String) )</code>

Writes a string to the stream using the given **encoding**.

**encoding** should be `utf8` or `ascii`.
