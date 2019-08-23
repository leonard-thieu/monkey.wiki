See the [List](#List) class for a discussion of list nodes.

## Methods

- <code>[NextNode](#NextNode) : [Node](Class-monkey.list.Node) ()</code>
- <code>[PrevNode](#PrevNode) : [Node](Class-monkey.list.Node) ()</code>
- <code>[Remove](#Remove) : [Int](Type-Int) ()</code>
- <code>[Value](#Value) : T ()</code>

## Detailed Discussion

See the [List](#List) class for a discussion of list nodes.

## Method Documentation

<h3 id="NextNode">

<code>Method NextNode : [Node](Class-monkey.list.Node) ()</code>
</h3>

Returns the node after this node, or null if this is the last node in the list.

<h3 id="PrevNode">

<code>Method PrevNode : [Node](Class-monkey.list.Node) ()</code>
</h3>

Returns the node before this node, or null if this is the first node in the list.

<h3 id="Remove">

<code>Method Remove : [Int](Type-Int) ()</code>
</h3>

Removes this node from the list.

This method should only be used once - attempting to remove a node twice will result in a null object error.

<h3 id="Value">

<code>Method Value : T ()</code>
</h3>

Returns the value stored in the node.
