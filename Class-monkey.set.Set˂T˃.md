A set is a container style object that provides a mechanism for keeping track of a number of objects.

## Extended by

- <code>[FloatSet](Class-monkey.set.FloatSet)</code>
- <code>[IntSet](Class-monkey.set.IntSet)</code>
- <code>[StringSet](Class-monkey.set.StringSet)</code>

## Constructors

- <code>[New](#New) ( map:[Map](Class-monkey.map.Map) )</code>

## Methods

- <code>[Clear](#Clear) : [Int](Type-Int) ()</code>
- <code>[Contains](#Contains) : [Bool](Type-Bool) ( value:T )</code>
- <code>[Count](#Count) : [Int](Type-Int) ()</code>
- <code>[Insert](#Insert) : [Int](Type-Int) ( value:T )</code>
- <code>[IsEmpty](#IsEmpty) : [Bool](Type-Bool) ()</code>
- <code>[ObjectEnumerator](#ObjectEnumerator) : [Object](Class-monkey.lang.Object) ()</code>
- <code>[Remove](#Remove) : [Int](Type-Int) ( value:T )</code>

## Detailed Discussion

A set is a container style object that provides a mechanism for keeping track of a number of objects.

Each object in a set occurs exactly once - inserting the same object into a set multiple times does not result in the set containing multiple references to the same object.

Sets are implemented behind the scenes using Map objects, and are just as efficient at insertng, removing and finding objects.

Classes that extend Set\<T> must invoke Super.New with an instance of a map object.

## Constructor Documentation

<h3 id="New">

<code>Method New ( map:[Map](Class-monkey.map.Map) )</code>
</h3>

Extending classes should invoke this method with a valid map object to be used to implement the set.

## Method Documentation

<h3 id="Clear">

<code>Method Clear : [Int](Type-Int) ()</code>
</h3>

Removes all items from the set.

<h3 id="Contains">

<code>Method Contains : [Bool](Type-Bool) ( value:T )</code>
</h3>

Return True if the specified value is contained in the set, else False.

<h3 id="Count">

<code>Method Count : [Int](Type-Int) ()</code>
</h3>

Counts and returns the number of objects in the set.

Note that this method takes O(N) time - that is, it must visit each object in the set.

<h3 id="Insert">

<code>Method Insert : [Int](Type-Int) ( value:T )</code>
</h3>

Inserts value into the set.

<h3 id="IsEmpty">

<code>Method IsEmpty : [Bool](Type-Bool) ()</code>
</h3>

Returns True if the set is empty, ie: contains no items, else False.

<h3 id="ObjectEnumerator">

<code>Method ObjectEnumerator : [Object](Class-monkey.lang.Object) ()</code>
</h3>

Returns an enumerator object that allows sets to be used with For Eachin loops.

<h3 id="Remove">

<code>Method Remove : [Int](Type-Int) ( value:T )</code>
</h3>

Removes value from the set.
