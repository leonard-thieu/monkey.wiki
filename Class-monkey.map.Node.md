Node objects are responsible for mainting the association between keys and values in a map.

## Properties

- <code>[Key](#Key) : K ()</code>
- <code>[Value](#Value) : V ()</code>

## Methods

- <code>[NextNode](#NextNode) : [Node](Class-monkey.map.Node) ()</code>
- <code>[PrevNode](#PrevNode) : [Node](Class-monkey.map.Node) ()</code>

## Detailed Discussion

Node objects are responsible for mainting the association between keys and values in a map.

## Property Documentation

<h4 id="Key"></h4>

#### <code>Method Key : K ()</code>

Returns the key contained in the map node.

<h4 id="Value"></h4>

#### <code>Method Value : V ()</code>

Returns the value contained in the map node.

## Method Documentation

<h4 id="NextNode"></h4>

#### <code>Method NextNode : [Node](Class-monkey.map.Node) ()</code>

Returns the next node in the map, or Null if this is the last node.

Nodes are sorted by key, so the next node's key will always have a greater value than this node.

<h4 id="PrevNode"></h4>

#### <code>Method PrevNode : [Node](Class-monkey.map.Node) ()</code>

Returns the previous node in the map, or Null if this is the first node.

Nodes are sorted by key, so the previous node's key will always have a lesser value than this node.
