StringList is a convenience class for handling lists of string values.

## Extends

- <code>List\<String></code>

## Constructors

- <code>[New](#New) ()</code>

## Methods

- <code>[Compare](#Compare) : [Int](Type-Int) ( lhs:[String](Class-monkey.lang.String), rhs:[String](Class-monkey.lang.String) )</code>
- <code>[Join](#Join) : [String](Class-monkey.lang.String) ( separator:[String](Class-monkey.lang.String) )</code>

## Detailed Discussion

StringList is a convenience class for handling lists of string values.

## Constructor Documentation

<h3 id="New">

<code>Method New ()</code>
</h3>

Creates a new empty StringList.

## Method Documentation

<h3 id="Compare">

<code>Method Compare : [Int](Type-Int) ( lhs:[String](Class-monkey.lang.String), rhs:[String](Class-monkey.lang.String) )</code>
</h3>

Implements the [List.Compare](#List.Compare) method, which allows StringLists to be sorted using the [Sort](#Sort) method.

<h3 id="Join">

<code>Method Join : [String](Class-monkey.lang.String) ( separator:[String](Class-monkey.lang.String) )</code>
</h3>

Concatenates the elements of the list together, inserting the specified separator between each element.
