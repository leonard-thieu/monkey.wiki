A linked list is a container style data structure that provides efficient support for the addition, removal and sequential traversal of objects.

## Extended by

- <code>[FloatList](Class-monkey.list.FloatList)</code>
- <code>[IntList](Class-monkey.list.IntList)</code>
- <code>[StringList](Class-monkey.list.StringList)</code>

## Constructors

- <code>[New](#New) ()</code>
- <code>[New](#New(2)) ( data:T )</code>

## Methods

- <code>[AddFirst](#AddFirst) : [Node](Class-monkey.list.Node) ( data:T )</code>
- <code>[AddLast](#AddLast) : [Node](Class-monkey.list.Node) ( data:T )</code>
- <code>[Backwards](#Backwards) : [Object](Class-monkey.lang.Object) ()</code>
- <code>[Clear](#Clear) : [Int](Type-Int) ()</code>
- <code>[Compare](#Compare) : [Int](Type-Int) ( lhs:T, rhs:T )</code>
- <code>[Contains](#Contains) : [Bool](Type-Bool) ( value:T )</code>
- <code>[Count](#Count) : [Int](Type-Int) ()</code>
- <code>[Equals](#Equals) : [Bool](Type-Bool) ( lhs:T, rhs:T )</code>
- <code>[Find](#Find) : [Node](Class-monkey.list.Node) ( value:T )</code>
- <code>[FindLast](#FindLast) : [Node](Class-monkey.list.Node) ( value:T )</code>
- <code>[First](#First) : T ()</code>
- <code>[FirstNode](#FirstNode) : [Node](Class-monkey.list.Node) ()</code>
- <code>[InsertAfter](#InsertAfter) : [Node](Class-monkey.list.Node) ( where:T, data:T )</code>
- <code>[InsertAfterEach](#InsertAfterEach) : [Void](Return-type-Void) ( where:T, data:T )</code>
- <code>[InsertBefore](#InsertBefore) : [Node](Class-monkey.list.Node) ( where:T, data:T )</code>
- <code>[InsertBeforeEach](#InsertBeforeEach) : [Void](Return-type-Void) ( where:T, data:T )</code>
- <code>[IsEmpty](#IsEmpty) : [Bool](Type-Bool) ()</code>
- <code>[Last](#Last) : T ()</code>
- <code>[LastNode](#LastNode) : [Node](Class-monkey.list.Node) ()</code>
- <code>[ObjectEnumerator](#ObjectEnumerator) : [Object](Class-monkey.lang.Object) ()</code>
- <code>[RemoveEach](#RemoveEach) : [Int](Type-Int) ( value:T )</code>
- <code>[RemoveFirst](#RemoveFirst) : T ()</code>
- <code>[RemoveFirst](#RemoveFirst(2)) : [Void](Return-type-Void) ( value:T )</code>
- <code>[RemoveLast](#RemoveLast) : T ()</code>
- <code>[RemoveLast](#RemoveLast(2)) : [Void](Return-type-Void) ( value:T )</code>
- <code>[Sort](#Sort) : [Int](Type-Int) ( ascending:[Int](Type-Int) )</code>
- <code>[ToArray](#ToArray) : T[] ()</code>

## Detailed Discussion

A linked list is a container style data structure that provides efficient support for the addition, removal and sequential traversal of objects.

A linked list works by connecting elements together with 'next' and 'previous' references, making it very efficient to get from one element to the next, but not so efficient for accessing arbitrary elements.

This connection between elements is achieved using separate Node objects (there is one per element) which contain references to the next and previous nodes in the list, as well as the actual object managed by the node.

## Constructor Documentation

<h3 id="New">

<code>Method New ()</code>
</h3>

Creates a new, initially empty list object.

<h3 id="New(2)">

<code>Method New ( data:T )</code>
</h3>

Creates a new list object initialized with an array of values.

## Method Documentation

<h3 id="AddFirst">

<code>Method AddFirst : [Node](Class-monkey.list.Node) ( data:T )</code>
</h3>

Adds a value at the start of the list.

<h3 id="AddLast">

<code>Method AddLast : [Node](Class-monkey.list.Node) ( data:T )</code>
</h3>

Adds a value at the end of the list.

<h3 id="Backwards">

<code>Method Backwards : [Object](Class-monkey.lang.Object) ()</code>
</h3>

Returns an object that may be used to iterate backwards through the list with a For EachIn loop.

Note that this doesn't not actually reverse or modify the list in any way.

```monkey
Function Main()

    Local list:=New StringList

    list.AddLast "Hello"
    list.AddLast "there"
    list.AddLast "this"
    list.AddLast "is"
    list.AddLast "a"
    list.AddLast "test"

    Print "Fowards:"
    For Local t$=EachIn list
        Print t
    Next

    Print ""

    Print "Backwards:"
    For Local t$=Eachin list.Backwards()
        Print t
    Next

End
```

<h3 id="Clear">

<code>Method Clear : [Int](Type-Int) ()</code>
</h3>

Removes all the elements from the list.

<h3 id="Compare">

<code>Method Compare : [Int](Type-Int) ( lhs:T, rhs:T )</code>
</h3>

This method is used by the [Sort](#Sort) method to compare elements.

This method must return a negative value if **lhs** \< **rhs**, a positive value if **lhs** \> **rhs**, or 0 if **lhs** = **rhs**.

By default, this method simply generates a runtime error. Extending classes should implement this method if they want to support [Sort](#Sort).

<h3 id="Contains">

<code>Method Contains : [Bool](Type-Bool) ( value:T )</code>
</h3>

Returns true if list contains **value**.

#### See also

- [Equals](#Equals)

<h3 id="Count">

<code>Method Count : [Int](Type-Int) ()</code>
</h3>

Returns the number of elements in the list.

Note that this method takes time proportional to the number of elements in the list.

<h3 id="Equals">

<code>Method Equals : [Bool](Type-Bool) ( lhs:T, rhs:T )</code>
</h3>

This method is used by the [Contains](#Contains), [RemoveFirst](#RemoveFirst(2)), [RemoveLast](#RemoveLast(2)) and [RemoveEach](#RemoveEach) methods to determine element equality.

By default, this method compares **lhs** and **rhs** using the '=' operator. Extending classes may override this method to provide their own equality test.

<h3 id="Find">

<code>Method Find : [Node](Class-monkey.list.Node) ( value:T )</code>
</h3>

Finds the node containing the first element in the list equal to **value**.

If no matching node is found, Null is returned.

<h3 id="FindLast">

<code>Method FindLast : [Node](Class-monkey.list.Node) ( value:T )</code>
</h3>

Finds the node containing the last element in the list equal to **value**.

If no matching node is found, Null is returned.

<h3 id="First">

<code>Method First : T ()</code>
</h3>

Returns the first element in the list.

Using this method on an empty list will cause a runtime error in debug mode, and undefined behavior in release mode.

<h3 id="FirstNode">

<code>Method FirstNode : [Node](Class-monkey.list.Node) ()</code>
</h3>

Return the first node in the list, or Null if the list is empty.

<h3 id="InsertAfter">

<code>Method InsertAfter : [Node](Class-monkey.list.Node) ( where:T, data:T )</code>
</h3>

Inserts **data** after the first element in the list equal to **where**.

<h3 id="InsertAfterEach">

<code>Method InsertAfterEach : [Void](Return-type-Void) ( where:T, data:T )</code>
</h3>

Inserts **data** after each element in the list equal to **where**.

<h3 id="InsertBefore">

<code>Method InsertBefore : [Node](Class-monkey.list.Node) ( where:T, data:T )</code>
</h3>

Inserts **data** before the first element in the list equal to **where**.

<h3 id="InsertBeforeEach">

<code>Method InsertBeforeEach : [Void](Return-type-Void) ( where:T, data:T )</code>
</h3>

Inserts **data** before each element in the list equal to **where**.

<h3 id="IsEmpty">

<code>Method IsEmpty : [Bool](Type-Bool) ()</code>
</h3>

Return True if the list is empty, else False.

<h3 id="Last">

<code>Method Last : T ()</code>
</h3>

Returns the last element in the list.

Using this method on an empty list will cause a runtime error in debug mode, and undefined behavior in release mode.

<h3 id="LastNode">

<code>Method LastNode : [Node](Class-monkey.list.Node) ()</code>
</h3>

Returns the last node in the last, or Null if the list is empty.

<h3 id="ObjectEnumerator">

<code>Method ObjectEnumerator : [Object](Class-monkey.lang.Object) ()</code>
</h3>

Returns an object enumerator for use with For Eachin loops.

<h3 id="RemoveEach">

<code>Method RemoveEach : [Int](Type-Int) ( value:T )</code>
</h3>

Finds and removes each element in the list equal to **value**.

#### See also

- [Equals](#Equals)

<h3 id="RemoveFirst">

<code>Method RemoveFirst : T ()</code>
</h3>

Removes the first value in the list and returns it.

Using this method on an empty list will cause a runtime error in debug mode, and undefined behavior in release mode.

<h3 id="RemoveFirst(2)">

<code>Method RemoveFirst : [Void](Return-type-Void) ( value:T )</code>
</h3>

Finds and removes the first element in the list equal to **value**.

#### See also

- [Equals](#Equals)

<h3 id="RemoveLast">

<code>Method RemoveLast : T ()</code>
</h3>

Removes the last value in the list and returns it.

Using this method on an empty list will cause a runtime error in debug mode, and undefined behavior in release mode.

<h3 id="RemoveLast(2)">

<code>Method RemoveLast : [Void](Return-type-Void) ( value:T )</code>
</h3>

Finds and removes the last element in the list equal to **value**.

#### See also

- [Equals](#Equals)

<h3 id="Sort">

<code>Method Sort : [Int](Type-Int) ( ascending:[Int](Type-Int) )</code>
</h3>

Sorts the list into ascending or descending order.

The list must implement the Compare method.

<h3 id="ToArray">

<code>Method ToArray : T[] ()</code>
</h3>

Converts the list to an array of values.
