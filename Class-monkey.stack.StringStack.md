A StringStack is a convenience class for dealing with stacks of strings.

## Extends

- <code>Stack\<String></code>

## Constructors

- <code>[New](#New) ()</code>

## Methods

- <code>[Compare](#Compare) : [Int](Type-Int) ( lhs:[String](Class-monkey.lang.String), rhs:[String](Class-monkey.lang.String) )</code>
- <code>[Join](#Join) : [String](Class-monkey.lang.String) ( separator:[String](Class-monkey.lang.String) )</code>

## Detailed Discussion

A StringStack is a convenience class for dealing with stacks of strings.

A StringStack may also be used to efficiently concatenate a large number of strings. Simply use [Push](#Push) to add each string to the stack, and [Join](#Join) to concatenate the strings together.

## Constructor Documentation

<h3 id="New">

<code>Method New ()</code>
</h3>

Creates a new empty StringStack.

## Method Documentation

<h3 id="Compare">

<code>Method Compare : [Int](Type-Int) ( lhs:[String](Class-monkey.lang.String), rhs:[String](Class-monkey.lang.String) )</code>
</h3>

Implements the [Stack.Compare](#Stack.Compare) method, which allows StringStacks to be sorted using the [Sort](#Sort) method.

<h3 id="Join">

<code>Method Join : [String](Class-monkey.lang.String) ( separator:[String](Class-monkey.lang.String) )</code>
</h3>

Concatenates the elements of the stack and joins them together with separator.
