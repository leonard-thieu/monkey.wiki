A map is a container style object that provides a mechanism for associating *key** objects with **value* objects. This is done using special node objects that contains a reference to both a key and a value, along with information about the node's location within the map.

## Extended by

- <code>[FloatMap](Class-monkey.map.FloatMap)</code>
- <code>[IntMap](Class-monkey.map.IntMap)</code>
- <code>[StringMap](Class-monkey.map.StringMap)</code>

## Methods

- <code>[Add](#Add) : [Bool](Type-Bool) ( key:K, value:V )</code>
- <code>[Clear](#Clear) : [Int](Type-Int) ()</code>
- <code>[Compare](#Compare) : [Int](Type-Int) ( lhs:K, rhs:K )</code>
- <code>[Contains](#Contains) : [Bool](Type-Bool) ( key:K )</code>
- <code>[Count](#Count) : [Int](Type-Int) ()</code>
- <code>[FirstNode](#FirstNode) : [Node](Class-monkey.list.Node) ()</code>
- <code>[Get](#Get) : V ( key:K )</code>
- <code>[IsEmpty](#IsEmpty) : [Bool](Type-Bool) ()</code>
- <code>[Keys](#Keys) : [Object](Class-monkey.lang.Object) ()</code>
- <code>[LastNode](#LastNode) : [Node](Class-monkey.list.Node) ()</code>
- <code>[ObjectEnumerator](#ObjectEnumerator) : [Object](Class-monkey.lang.Object) ()</code>
- <code>[Remove](#Remove) : [Int](Type-Int) ( key:K )</code>
- <code>[Set](#Set) : [Bool](Type-Bool) ( key:K, value:V )</code>
- <code>[Update](#Update) : [Bool](Type-Bool) ( key:K, value:V )</code>
- <code>[Values](#Values) : [Object](Class-monkey.lang.Object) ()</code>

## Detailed Discussion

A map is a container style object that provides a mechanism for associating *key** objects with **value* objects. This is done using special node objects that contains a reference to both a key and a value, along with information about the node's location within the map.

Each key in a map occurs exactly once - a map cannot contain multiple equivalent keys.

Maps are very efficient, and can handle inserting, removing and finding keys in 'O(log2)' time. That is, the time needed to insert, remove or find a key is proportional to log2 of the number of items in the map.

Classes that extend map must implement the Compare method. This method is used by the map to compare keys, and must return -1 if the first key is less than the second, +1 if the first key is greater than the second, or 0 if the  keys are equal.

## Method Documentation

<h3 id="Add">

<code>Method Add : [Bool](Type-Bool) ( key:K, value:V )</code>
</h3>

Adds a key/value pair to the map.

The map is only modified if it does not already contain the given key, in which case a new key/value association is created and true is returned.

If the map already contains key, it is not modified and false is returned.

#### See also

- [Set](#Set)
- [Get](#Get)

<h3 id="Clear">

<code>Method Clear : [Int](Type-Int) ()</code>
</h3>

Removes all keys and values from the map.

<h3 id="Compare">

<code>Method Compare : [Int](Type-Int) ( lhs:K, rhs:K )</code>
</h3>

The compare method must return a negative value if lhs < rhs, a positive value if lhs > rhs, or 0 if lhs = rhs.

The compare method is abstract so must be implemented by all subclasses of Map.

<h3 id="Contains">

<code>Method Contains : [Bool](Type-Bool) ( key:K )</code>
</h3>

Return true if the specified key is contained in the map.

<h3 id="Count">

<code>Method Count : [Int](Type-Int) ()</code>
</h3>

Returns the number of key/value pairs in the map.

Note that this method takes O(N) time, ie: it must visit each element of the map.

<h3 id="FirstNode">

<code>Method FirstNode : [Node](Class-monkey.list.Node) ()</code>
</h3>

Returns the first node in the map. This is the node with the minimum key value.

<h3 id="Get">

<code>Method Get : V ( key:K )</code>
</h3>

Returns the value contained in the map associated with the specified key.

If the key is not contained in the map, null is returned.

#### See also

- [Add](#Add)
- [Set](#Set)

<h3 id="IsEmpty">

<code>Method IsEmpty : [Bool](Type-Bool) ()</code>
</h3>

Returns True if the map is empty, ie: contains no keys/values, else False.

<h3 id="Keys">

<code>Method Keys : [Object](Class-monkey.lang.Object) ()</code>
</h3>

Returns an object that can be used to iterate through all keys in a map with a For Eachin loop.

<h3 id="LastNode">

<code>Method LastNode : [Node](Class-monkey.list.Node) ()</code>
</h3>

Returns the last node in the map. This is the node with the maximum key value.

<h3 id="ObjectEnumerator">

<code>Method ObjectEnumerator : [Object](Class-monkey.lang.Object) ()</code>
</h3>

Returns an object that can be used to enumerate all nodes in the map with a For EachIn loop.

#### See also

- [Node](#Node)
- '# Method Insert:Bool(key:K
- value:V)
- '# Method ValueForKey:V(key:K)

<h3 id="Remove">

<code>Method Remove : [Int](Type-Int) ( key:K )</code>
</h3>

Removes the key from the map.

<h3 id="Set">

<code>Method Set : [Bool](Type-Bool) ( key:K, value:V )</code>
</h3>

Set the value in a map associated with the given key.

Returns true if key was added to the map, or false if map already contained the given key.

The map is always updated - the return value only indicates whether an existing key/value association was updated (false) or a new one created (true).

#### See also

- [Add](#Add)
- [Get](#Get)

<h3 id="Update">

<code>Method Update : [Bool](Type-Bool) ( key:K, value:V )</code>
</h3>

Updates an existing key/value pair.

If the map does not contain **key**, the map is not modified and false is returned.

Otherwise, the map is updated and true is returned.

<h3 id="Values">

<code>Method Values : [Object](Class-monkey.lang.Object) ()</code>
</h3>

Returns an object that can be used to enumerate all values in the map with a For Eachin loop.
