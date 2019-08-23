A deque is a 'double ended queue'.

## Extended by

- <code>[FloatDeque](Class-monkey.deque.FloatDeque)</code>
- <code>[IntDeque](Class-monkey.deque.IntDeque)</code>
- <code>[StringDeque](Class-monkey.deque.StringDeque)</code>

## Constructors

- <code>[New](#New) ()</code>
- <code>[New](#New(2)) ( data:T )</code>

## Properties

- <code>[IsEmpty](#IsEmpty) : [Bool](Type-Bool) ()</code>
- <code>[Length](#Length) : [Int](Type-Int) ()</code>

## Methods

- <code>[Clear](#Clear) : [Void](Return-type-Void) ()</code>
- <code>[Get](#Get) : T ( index:[Int](Type-Int) )</code>
- <code>[ObjectEnumerator](#ObjectEnumerator) : [Object](Class-monkey.lang.Object) ()</code>
- <code>[PopFirst](#PopFirst) : T ()</code>
- <code>[PopLast](#PopLast) : T ()</code>
- <code>[PushFirst](#PushFirst) : [Void](Return-type-Void) ( value:T )</code>
- <code>[PushLast](#PushLast) : [Void](Return-type-Void) ( value:T )</code>
- <code>[Set](#Set) : [Void](Return-type-Void) ( index:[Int](Type-Int), value:T )</code>
- <code>[ToArray](#ToArray) : T[] ()</code>

## Detailed Discussion

A deque is a 'double ended queue'.

It is similar to a stack, only items can be pushed and popped to and from either end of the stack.

This means it can be used as either a FIFO or LIFO/FILO queue.

## Constructor Documentation

<h3 id="New">

<code>Method New ()</code>
</h3>

Creates a new empty deque.

<h3 id="New(2)">

<code>Method New ( data:T )</code>
</h3>

Creates a new deque containing the elements of **data**.

## Property Documentation

<h3 id="IsEmpty">

<code>Method IsEmpty : [Bool](Type-Bool) ()</code>
</h3>

Returns true if the deque is empty.

<h3 id="Length">

<code>Method Length : [Int](Type-Int) ()</code>
</h3>

Returns the number of items in the deque.

## Method Documentation

<h3 id="Clear">

<code>Method Clear : [Void](Return-type-Void) ()</code>
</h3>

Removes all items from the deque.

<h3 id="Get">

<code>Method Get : T ( index:[Int](Type-Int) )</code>
</h3>

Returns an item at the given index from the deque.

The first item in the deck is at index 0, the last is at index Length-1.

If the deque is empty, a runtime error occurs.

<h3 id="ObjectEnumerator">

<code>Method ObjectEnumerator : [Object](Class-monkey.lang.Object) ()</code>
</h3>

Returns an object enumerator for use with For Eachin loops.

<h3 id="PopFirst">

<code>Method PopFirst : T ()</code>
</h3>

Removes an item from the beginning of the deque.

If the deque is empty, a runtime error occurs.

<h3 id="PopLast">

<code>Method PopLast : T ()</code>
</h3>

Removes an item from the end of the deque.

If the deque is empty, a runtime error occurs.

<h3 id="PushFirst">

<code>Method PushFirst : [Void](Return-type-Void) ( value:T )</code>
</h3>

Adds an item to the beginning of the deque.

<h3 id="PushLast">

<code>Method PushLast : [Void](Return-type-Void) ( value:T )</code>
</h3>

Adds an item to the end of the deque.

<h3 id="Set">

<code>Method Set : [Void](Return-type-Void) ( index:[Int](Type-Int), value:T )</code>
</h3>

Sets an item at the given index.

The first item in the deck is at index 0, the last is at index Length-1.

If the deque is empty, a runtime error occurs.

<h3 id="ToArray">

<code>Method ToArray : T[] ()</code>
</h3>

Converts the deque to an array.
