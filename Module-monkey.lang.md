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

<h4 id="DebugLog"></h4>

#### <code>Function DebugLog : [Int](Type-Int) ( message:[String](Class-monkey.lang.String) )</code>

Writes **message** to the current debug channel.

<h4 id="DebugStop"></h4>

#### <code>Function DebugStop : [Int](Type-Int) ()</code>

Stops program execution.

<h4 id="Error"></h4>

#### <code>Function Error : [Int](Type-Int) ( message:[String](Class-monkey.lang.String) )</code>

Generates a runtime error message and ends program execution.

If **message** is an empty string, program execution will end but no runtime error message with be generated.

<h4 id="Print"></h4>

#### <code>Function Print : [Int](Type-Int) ( message:[String](Class-monkey.lang.String) )</code>

Prints **message** to the current output channel.

The behavior of Print is target dependant. In general, monkey will attempt to print to the 'stdout' output channel, but on some targets this is not always an option.
