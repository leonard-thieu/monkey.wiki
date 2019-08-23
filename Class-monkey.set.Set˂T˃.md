A set is a container style object that provides a mechanism for keeping track of a number of objects.

## Extended by

- <code>[FloatSet](Class-monkey.set.FloatSet)</code>
- <code>[IntSet](Class-monkey.set.IntSet)</code>
- <code>[StringSet](Class-monkey.set.StringSet)</code>

## Constructors

- <code>[New](#New) ( map:[Map](Class-monkey.map.Map˂K,V˃) )</code>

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

<h4 id="New"></h4>

#### <code>Method New ( map:[Map](Class-monkey.map.Map˂K,V˃) )</code>

Extending classes should invoke this method with a valid map object to be used to implement the set.

## Method Documentation

<h4 id="Clear"></h4>

#### <code>Method Clear : [Int](Type-Int) ()</code>

Removes all items from the set.

<h4 id="Contains"></h4>

#### <code>Method Contains : [Bool](Type-Bool) ( value:T )</code>

Return True if the specified value is contained in the set, else False.

<h4 id="Count"></h4>

#### <code>Method Count : [Int](Type-Int) ()</code>

Counts and returns the number of objects in the set.

Note that this method takes O(N) time - that is, it must visit each object in the set.

<h4 id="Insert"></h4>

#### <code>Method Insert : [Int](Type-Int) ( value:T )</code>

Inserts value into the set.

<h4 id="IsEmpty"></h4>

#### <code>Method IsEmpty : [Bool](Type-Bool) ()</code>

Returns True if the set is empty, ie: contains no items, else False.

<h4 id="ObjectEnumerator"></h4>

#### <code>Method ObjectEnumerator : [Object](Class-monkey.lang.Object) ()</code>

Returns an enumerator object that allows sets to be used with For Eachin loops.

<h4 id="Remove"></h4>

#### <code>Method Remove : [Int](Type-Int) ( value:T )</code>

Removes value from the set.
