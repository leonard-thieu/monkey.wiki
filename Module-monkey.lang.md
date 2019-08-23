The lang module contains classes and functions built-in to the monkey language.

## Classes

- <code>[Array](Class-monkey.lang.Array)</code>
- <code>[Object](Class-monkey.lang.Object)</code>
- <code>[String](Class-monkey.lang.String)</code>
- <code>[Throwable](Class-monkey.lang.Throwable)</code>

## Functions

- <code>[DebugLog](#DebugLog) : [Int](Type-Int) ( message:[String](Class-monkey.lang.String) )</code>
- <code>[DebugStop](#DebugStop) : [Int](Type-Int) ()</code>
- <code>[Error](#Error) : [Int](Type-Int) ( message:[String](Class-monkey.lang.String) )</code>
- <code>[Print](#Print) : [Int](Type-Int) ( message:[String](Class-monkey.lang.String) )</code>

## Detailed Discussion

The lang module contains classes and functions built-in to the monkey language.

## Function Documentation

<h3 id="DebugLog">

<code>Function DebugLog : [Int](Type-Int) ( message:[String](Class-monkey.lang.String) )</code>
</h3>

Writes **message** to the current debug channel.

<h3 id="DebugStop">

<code>Function DebugStop : [Int](Type-Int) ()</code>
</h3>

Stops program execution.

<h3 id="Error">

<code>Function Error : [Int](Type-Int) ( message:[String](Class-monkey.lang.String) )</code>
</h3>

Generates a runtime error message and ends program execution.

If **message** is an empty string, program execution will end but no runtime error message with be generated.

<h3 id="Print">

<code>Function Print : [Int](Type-Int) ( message:[String](Class-monkey.lang.String) )</code>
</h3>

Prints **message** to the current output channel.

The behavior of Print is target dependant. In general, monkey will attempt to print to the 'stdout' output channel, but on some targets this is not always an option.
