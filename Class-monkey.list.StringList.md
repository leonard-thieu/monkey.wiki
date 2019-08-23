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

<h4 id="New"></h4>

#### <code>Method New ()</code>

Creates a new empty StringList.

## Method Documentation

<h4 id="Compare"></h4>

#### <code>Method Compare : [Int](Type-Int) ( lhs:[String](Class-monkey.lang.String), rhs:[String](Class-monkey.lang.String) )</code>

Implements the [Compare](Class-monkey.list.List˂T˃#Compare) method, which allows StringLists to be sorted using the [Sort](Class-monkey.list.List˂T˃#Sort) method.

<h4 id="Join"></h4>

#### <code>Method Join : [String](Class-monkey.lang.String) ( separator:[String](Class-monkey.lang.String) )</code>

Concatenates the elements of the list together, inserting the specified separator between each element.
