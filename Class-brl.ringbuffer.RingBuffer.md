A ringbuffer is a circular FIFO buffer that wraps a [DataBuffer](Class-brl.databuffer.DataBuffer).

## Constructors

- <code>[New](#New) ( capacity:[Int](Type-Int), dynamic:[Bool](Type-Bool) )</code>

## Methods

- <code>[CanGet](#CanGet) : [Int](Type-Int) ()</code>
- <code>[CanPut](#CanPut) : [Int](Type-Int) ()</code>
- <code>[Capacity](#Capacity) : [Int](Type-Int) ()</code>
- <code>[Clear](#Clear) : [Void](Return-type-Void) ()</code>
- <code>[Get](#Get) : [Int](Type-Int) ( data:[DataBuffer](Class-brl.databuffer.DataBuffer), offset:[Int](Type-Int), count:[Int](Type-Int) )</code>
- <code>[IsEmpty](#IsEmpty) : [Bool](Type-Bool) ()</code>
- <code>[IsFull](#IsFull) : [Bool](Type-Bool) ()</code>
- <code>[Put](#Put) : [Int](Type-Int) ( data:[DataBuffer](Class-brl.databuffer.DataBuffer), offset:[Int](Type-Int), count:[Int](Type-Int) )</code>

## Detailed Discussion

A ringbuffer is a circular FIFO buffer that wraps a [DataBuffer](Class-brl.databuffer.DataBuffer).

Data can be added to the end of the buffer using [Put](#Put), and removed from the start of the buffer using [Get](#Get).

A ringbuffer can also dynamically resize itself as necessary so that [Put](#Put) always succeeds.

## Constructor Documentation

<h4 id="New"></h4>

#### <code>Method New ( capacity:[Int](Type-Int), dynamic:[Bool](Type-Bool) )</code>

Creates a new ringbuffer with the given capacity. This is the number of bytes the buffer can store.

If **dynamic** is true, the ringbuffer will grow as necessary so that [Put](#Put) always succeeds.

## Method Documentation

<h4 id="CanGet"></h4>

#### <code>Method CanGet : [Int](Type-Int) ()</code>

Returns the number of bytes that can be read from the buffer using [Get](#Get).

<h4 id="CanPut"></h4>

#### <code>Method CanPut : [Int](Type-Int) ()</code>

Returns the number of bytes that can be written to the buffer using [Put](#Put).

<h4 id="Capacity"></h4>

#### <code>Method Capacity : [Int](Type-Int) ()</code>

Returns the size of the buffer in bytes, ie: [CanGet](#CanGet)+[CanPut](#CanPut).

<h4 id="Clear"></h4>

#### <code>Method Clear : [Void](Return-type-Void) ()</code>

Empties the buffer.

<h4 id="Get"></h4>

#### <code>Method Get : [Int](Type-Int) ( data:[DataBuffer](Class-brl.databuffer.DataBuffer), offset:[Int](Type-Int), count:[Int](Type-Int) )</code>

Removes **count** bytes from the start of the ringbuffer and copies them to **data**/**offset**.

Returns the number of bytes actually transferred.

<h4 id="IsEmpty"></h4>

#### <code>Method IsEmpty : [Bool](Type-Bool) ()</code>

Returns true if the buffer is empty, ie: [CanGet](#CanGet)=0.

<h4 id="IsFull"></h4>

#### <code>Method IsFull : [Bool](Type-Bool) ()</code>

Return true if the buffer is full, ie: [CanPut](#CanPut)=0.

<h4 id="Put"></h4>

#### <code>Method Put : [Int](Type-Int) ( data:[DataBuffer](Class-brl.databuffer.DataBuffer), offset:[Int](Type-Int), count:[Int](Type-Int) )</code>

Copies **count** bytes from **data**/**offset** and adds them to the end of the ringbuffer.

Returns the number of bytes actually transferred.

If the buffer is dynamic, this method will reallocate the internal databuffer as necessary so that all **count** bytes are always added.
