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

<h4 id="New"></h4>

#### <code>Method New ()</code>

Creates a new empty deque.

<h4 id="New(2)"></h4>

#### <code>Method New ( data:T )</code>

Creates a new deque containing the elements of **data**.

## Property Documentation

<h4 id="IsEmpty"></h4>

#### <code>Method IsEmpty : [Bool](Type-Bool) ()</code>

Returns true if the deque is empty.

<h4 id="Length"></h4>

#### <code>Method Length : [Int](Type-Int) ()</code>

Returns the number of items in the deque.

## Method Documentation

<h4 id="Clear"></h4>

#### <code>Method Clear : [Void](Return-type-Void) ()</code>

Removes all items from the deque.

<h4 id="Get"></h4>

#### <code>Method Get : T ( index:[Int](Type-Int) )</code>

Returns an item at the given index from the deque.

The first item in the deck is at index 0, the last is at index Length-1.

If the deque is empty, a runtime error occurs.

<h4 id="ObjectEnumerator"></h4>

#### <code>Method ObjectEnumerator : [Object](Class-monkey.lang.Object) ()</code>

Returns an object enumerator for use with For Eachin loops.

<h4 id="PopFirst"></h4>

#### <code>Method PopFirst : T ()</code>

Removes an item from the beginning of the deque.

If the deque is empty, a runtime error occurs.

<h4 id="PopLast"></h4>

#### <code>Method PopLast : T ()</code>

Removes an item from the end of the deque.

If the deque is empty, a runtime error occurs.

<h4 id="PushFirst"></h4>

#### <code>Method PushFirst : [Void](Return-type-Void) ( value:T )</code>

Adds an item to the beginning of the deque.

<h4 id="PushLast"></h4>

#### <code>Method PushLast : [Void](Return-type-Void) ( value:T )</code>

Adds an item to the end of the deque.

<h4 id="Set"></h4>

#### <code>Method Set : [Void](Return-type-Void) ( index:[Int](Type-Int), value:T )</code>

Sets an item at the given index.

The first item in the deck is at index 0, the last is at index Length-1.

If the deque is empty, a runtime error occurs.

<h4 id="ToArray"></h4>

#### <code>Method ToArray : T[] ()</code>

Converts the deque to an array.
