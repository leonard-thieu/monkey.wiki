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

A StringStack may also be used to efficiently concatenate a large number of strings. Simply use [Push](Class-monkey.stack.Stack˂T˃#Push) to add each string to the stack, and [Join](#Join) to concatenate the strings together.

## Constructor Documentation

<h4 id="New"></h4>

#### <code>Method New ()</code>

Creates a new empty StringStack.

## Method Documentation

<h4 id="Compare"></h4>

#### <code>Method Compare : [Int](Type-Int) ( lhs:[String](Class-monkey.lang.String), rhs:[String](Class-monkey.lang.String) )</code>

Implements the [Compare](Class-monkey.stack.Stack˂T˃#Compare) method, which allows StringStacks to be sorted using the [Sort](Class-monkey.stack.Stack˂T˃#Sort) method.

<h4 id="Join"></h4>

#### <code>Method Join : [String](Class-monkey.lang.String) ( separator:[String](Class-monkey.lang.String) )</code>

Concatenates the elements of the stack and joins them together with separator.
