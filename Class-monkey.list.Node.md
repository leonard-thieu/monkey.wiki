See the [List](Class-monkey.list.List˂T˃) class for a discussion of list nodes.

## Methods

- <code>[NextNode](#NextNode) : [Node](Class-monkey.list.Node) ()</code>
- <code>[PrevNode](#PrevNode) : [Node](Class-monkey.list.Node) ()</code>
- <code>[Remove](#Remove) : [Int](Type-Int) ()</code>
- <code>[Value](#Value) : T ()</code>

## Detailed Discussion

See the [List](Class-monkey.list.List˂T˃) class for a discussion of list nodes.

## Method Documentation

<h4 id="NextNode"></h4>

#### <code>Method NextNode : [Node](Class-monkey.list.Node) ()</code>

Returns the node after this node, or null if this is the last node in the list.

<h4 id="PrevNode"></h4>

#### <code>Method PrevNode : [Node](Class-monkey.list.Node) ()</code>

Returns the node before this node, or null if this is the first node in the list.

<h4 id="Remove"></h4>

#### <code>Method Remove : [Int](Type-Int) ()</code>

Removes this node from the list.

This method should only be used once - attempting to remove a node twice will result in a null object error.

<h4 id="Value"></h4>

#### <code>Method Value : T ()</code>

Returns the value stored in the node.
