Stacks provide 2 basic operations - push and pop. Pushing an item on a stack adds the item to the top of the stack, while popping an item removes the item from the top of the stack and returns it.

## Extended by

- <code>[FloatStack](Class-monkey.stack.FloatStack)</code>
- <code>[IntStack](Class-monkey.stack.IntStack)</code>
- <code>[StringStack](Class-monkey.stack.StringStack)</code>

## Constructors

- <code>[New](#New) ()</code>
- <code>[New](#New(2)) ( data:T )</code>

## Properties

- <code>[IsEmpty](#IsEmpty) : [Bool](Type-Bool) ()</code>
- <code>[Length](#Length) : [Int](Type-Int) ()</code>
- <code>[Length](#Length(2)) : [Void](Return-type-Void) ( length:[Int](Type-Int) )</code>

## Methods

- <code>[Backwards](#Backwards) : [Object](Class-monkey.lang.Object) ()</code>
- <code>[Clear](#Clear) : [Void](Return-type-Void) ()</code>
- <code>[Compare](#Compare) : [Int](Type-Int) ( lhs:T, rhs:T )</code>
- <code>[Contains](#Contains) : [Bool](Type-Bool) ( value:T )</code>
- <code>[Data](#Data) : T[] ()</code>
- <code>[Equals](#Equals) : [Bool](Type-Bool) ( lhs:T, rhs:T )</code>
- <code>[Find](#Find) : [Int](Type-Int) ( value:T, start:[Int](Type-Int) )</code>
- <code>[FindLast](#FindLast) : [Int](Type-Int) ( value:T )</code>
- <code>[FindLast](#FindLast(2)) : [Int](Type-Int) ( value:T, start:[Int](Type-Int) )</code>
- <code>[Get](#Get) : T ( index:[Int](Type-Int) )</code>
- <code>[Insert](#Insert) : [Void](Return-type-Void) ( index:[Int](Type-Int), value:T )</code>
- <code>[ObjectEnumerator](#ObjectEnumerator) : [Object](Class-monkey.lang.Object) ()</code>
- <code>[Pop](#Pop) : T ()</code>
- <code>[Push](#Push) : [Void](Return-type-Void) ( value:T )</code>
- <code>[Push](#Push(2)) : [Void](Return-type-Void) ( values:T )</code>
- <code>[Remove](#Remove) : [Void](Return-type-Void) ( index:[Int](Type-Int) )</code>
- <code>[RemoveEach](#RemoveEach) : [Void](Return-type-Void) ( value:T )</code>
- <code>[RemoveFirst](#RemoveFirst) : [Void](Return-type-Void) ( value:T )</code>
- <code>[RemoveLast](#RemoveLast) : [Void](Return-type-Void) ( value:T )</code>
- <code>[Set](#Set) : [Void](Return-type-Void) ( index:[Int](Type-Int), value:T )</code>
- <code>[Sort](#Sort) : [Int](Type-Int) ( ascending:[Int](Type-Int) )</code>
- <code>[ToArray](#ToArray) : T[] ()</code>
- <code>[Top](#Top) : T ()</code>

## Detailed Discussion

Stacks provide 2 basic operations - push and pop. Pushing an item on a stack adds the item to the top of the stack, while popping an item removes the item from the top of the stack and returns it.

Stacks may also be efficiently indexed using an integer index, and elements may be inserted and removed. This allows stacks to also be used as a dynamic array (an array where the length can change), much like a C++ vector.

## Constructor Documentation

<h4 id="New"></h4>

#### <code>Method New ()</code>

Creates a new empty Stack object.

<h4 id="New(2)"></h4>

#### <code>Method New ( data:T )</code>

Creates a new Stack object initialized with an array of values.

## Property Documentation

<h4 id="IsEmpty"></h4>

#### <code>Method IsEmpty : [Bool](Type-Bool) ()</code>

Return True if the stack is empty, ie: it contains no items, else False.

<h4 id="Length"></h4>

#### <code>Method Length : [Int](Type-Int) ()</code>

Returns the number of items in the stack.

<h4 id="Length(2)"></h4>

#### <code>Method Length : [Void](Return-type-Void) ( length:[Int](Type-Int) )</code>

Sets the number of items in the stack.

## Method Documentation

<h4 id="Backwards"></h4>

#### <code>Method Backwards : [Object](Class-monkey.lang.Object) ()</code>

Returns an object that may be used to iterate backwards through the stack with a For EachIn loop.

Note that this does not actually reverse or modify the stack in any way.

```monkey
Function Main()

    Local stk:=New StringStack

    stk.Push "Hello"
    stk.Push "there"
    stk.Push "this"
    stk.Push "is"
    stk.Push "a"
    stk.Push "test"

    Print "Fowards:"
    For Local t$=EachIn stk
        Print t
    Next

    Print ""

    Print "Backwards:"
    For Local t$=Eachin stk.Backwards()
        Print t
    Next

End
```

<h4 id="Clear"></h4>

#### <code>Method Clear : [Void](Return-type-Void) ()</code>

Removes all items from the stack.

<h4 id="Compare"></h4>

#### <code>Method Compare : [Int](Type-Int) ( lhs:T, rhs:T )</code>

This method is used by the [Sort](#Sort) method to compare elements.

By default, this methods simply generates a runtime error. Extending classes should implement this method if they want to support [Sort](#Sort).

<h4 id="Contains"></h4>

#### <code>Method Contains : [Bool](Type-Bool) ( value:T )</code>

Returns true if **value** is contained in the stack.

<h4 id="Data"></h4>

#### <code>Method Data : T[] ()</code>

Provides access to the underlying array used to store stack data.

Note: The length of this array may be greater than the actual length of the stack.

<h4 id="Equals"></h4>

#### <code>Method Equals : [Bool](Type-Bool) ( lhs:T, rhs:T )</code>

This method is used by the [Contains](#Contains) and [RemoveEach](#RemoveEach) methods to determine element equality.

By default, this method compares **lhs** and **rhs** using the '=' operator. Extending classes may override this method to provide their own equality test.

<h4 id="Find"></h4>

#### <code>Method Find : [Int](Type-Int) ( value:T, start:[Int](Type-Int) )</code>

Finds the index of the first element in the statch equal to **value**. The stack is searched starting at index **start**.

If not matching element is found, -1 is returned.

<h4 id="FindLast"></h4>

#### <code>Method FindLast : [Int](Type-Int) ( value:T )</code>

Finds the index of the last element in the statch equal to **value**.

If not matching element is found, -1 is returned.

<h4 id="FindLast(2)"></h4>

#### <code>Method FindLast : [Int](Type-Int) ( value:T, start:[Int](Type-Int) )</code>

Finds the index of the last element in the statch equal to **value**. The stack is searched starting at index **start**.

If not matching element is found, -1 is returned.

<h4 id="Get"></h4>

#### <code>Method Get : T ( index:[Int](Type-Int) )</code>

Returns the element at the specified index.

An index of 0 represents the bottom of the stack, and an index of Length-1 represents the top.

#### See also

- [Set](#Set)

<h4 id="Insert"></h4>

#### <code>Method Insert : [Void](Return-type-Void) ( index:[Int](Type-Int), value:T )</code>

Inserts value into the stack, shifting existing elements up if necessary.

This will increase the length of the stack by 1.

An index of 0 represents the bottom of the stack, and an index of length-1 represents the top.

<h4 id="ObjectEnumerator"></h4>

#### <code>Method ObjectEnumerator : [Object](Class-monkey.lang.Object) ()</code>

Returns an enumerator object suitable for use with For EachIn loops.

<h4 id="Pop"></h4>

#### <code>Method Pop : T ()</code>

Removes the item at the top of the stack and returns it.

This will decrease the length of the stack by 1.

If the stack is empty, the behaviour of Pop is undefined.

<h4 id="Push"></h4>

#### <code>Method Push : [Void](Return-type-Void) ( value:T )</code>

Pushes a value on the top of the stack.

This will increase the length of the stack by 1.

<h4 id="Push(2)"></h4>

#### <code>Method Push : [Void](Return-type-Void) ( values:T )</code>

Pushes an array of values on the top of the stack starting with element 0.

This will increase the length of the stack by the length of the array.

<h4 id="Remove"></h4>

#### <code>Method Remove : [Void](Return-type-Void) ( index:[Int](Type-Int) )</code>

Removes the value at the specified index from the stack, shifting existing elements down if necessary.

This will decrease the length of the stack by 1.

An index of 0 represents the bottom of the stack, and an index of length-1 represents the top.

<h4 id="RemoveEach"></h4>

#### <code>Method RemoveEach : [Void](Return-type-Void) ( value:T )</code>

Finds and removes all elements in the stack equal to value, shifting existing elements down if necessary.

This will decrease the length of the stack by the number of occurances of value in the stack.

<h4 id="RemoveFirst"></h4>

#### <code>Method RemoveFirst : [Void](Return-type-Void) ( value:T )</code>

Finds and removes the first element in the stack equal to **value**.

<h4 id="RemoveLast"></h4>

#### <code>Method RemoveLast : [Void](Return-type-Void) ( value:T )</code>

Finds and removes the last element in the stack equal to **value**.

<h4 id="Set"></h4>

#### <code>Method Set : [Void](Return-type-Void) ( index:[Int](Type-Int), value:T )</code>

Overwrites the existing value at index with value.

An index of 0 represents the bottom of the stack, and an index of stack length-1 represents the top.

<h4 id="Sort"></h4>

#### <code>Method Sort : [Int](Type-Int) ( ascending:[Int](Type-Int) )</code>

Sorts the stack into ascending or descending order.

The stack must implement the Compare method.

<h4 id="ToArray"></h4>

#### <code>Method ToArray : T[] ()</code>

Converts the stack to an array of values.

<h4 id="Top"></h4>

#### <code>Method Top : T ()</code>

Returns the item at the top of the stack.

If the stack is empty, the behaviour of Top is undefined.
