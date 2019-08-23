Node objects are responsible for mainting the association between keys and values in a map.

## Properties

- <code>[Key](#Key) : K ()</code>
- <code>[Value](#Value) : V ()</code>

## Methods

- <code>[NextNode](#NextNode) : [Node](Class-monkey.list.Node) ()</code>
- <code>[PrevNode](#PrevNode) : [Node](Class-monkey.list.Node) ()</code>

## Detailed Discussion

Node objects are responsible for mainting the association between keys and values in a map.

## Property Documentation

<h3 id="Key">

<code>Method Key : K ()</code>
</h3>

Returns the key contained in the map node.

<h3 id="Value">

<code>Method Value : V ()</code>
</h3>

Returns the value contained in the map node.

## Method Documentation

<h3 id="NextNode">

<code>Method NextNode : [Node](Class-monkey.list.Node) ()</code>
</h3>

Returns the next node in the map, or Null if this is the last node.

Nodes are sorted by key, so the next node's key will always have a greater value than this node.

<h3 id="PrevNode">

<code>Method PrevNode : [Node](Class-monkey.list.Node) ()</code>
</h3>

Returns the previous node in the map, or Null if this is the first node.

Nodes are sorted by key, so the previous node's key will always have a lesser value than this node.
