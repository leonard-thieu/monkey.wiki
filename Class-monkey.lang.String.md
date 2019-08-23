The String type is a fundamental monkey type used to represent sequences of characters.

## Properties

- <code>[Length](#Length) : [Int](Type-Int) ()</code>

## Methods

- <code>[Compare](#Compare) : [Int](Type-Int) ( str:[String](Class-monkey.lang.String) )</code>
- <code>[Contains](#Contains) : [Bool](Type-Bool) ( str:[String](Class-monkey.lang.String) )</code>
- <code>[EndsWith](#EndsWith) : [Bool](Type-Bool) ( str:[String](Class-monkey.lang.String) )</code>
- <code>[Find](#Find) : [Int](Type-Int) ( str:[String](Class-monkey.lang.String), start:[Int](Type-Int) )</code>
- <code>[FindLast](#FindLast) : [Int](Type-Int) ( str:[String](Class-monkey.lang.String) )</code>
- <code>[FindLast](#FindLast(2)) : [Int](Type-Int) ( str:[String](Class-monkey.lang.String), start:[Int](Type-Int) )</code>
- <code>[Join](#Join) : [String](Class-monkey.lang.String) ( pieces:[String](Class-monkey.lang.String) )</code>
- <code>[Replace](#Replace) : [String](Class-monkey.lang.String) ( findStr:[String](Class-monkey.lang.String), replaceStr:[String](Class-monkey.lang.String) )</code>
- <code>[Split](#Split) : String[] ( separator:[String](Class-monkey.lang.String) )</code>
- <code>[StartsWith](#StartsWith) : [Bool](Type-Bool) ( str:[String](Class-monkey.lang.String) )</code>
- <code>[ToChars](#ToChars) : [Int](Type-Int)[] ()</code>
- <code>[ToLower](#ToLower) : [String](Class-monkey.lang.String) ()</code>
- <code>[ToUpper](#ToUpper) : [String](Class-monkey.lang.String) ()</code>
- <code>[Trim](#Trim) : [String](Class-monkey.lang.String) ()</code>

## Functions

- <code>[FromChar](#FromChar) : [String](Class-monkey.lang.String) ( charCode:[Int](Type-Int) )</code>
- <code>[FromChars](#FromChars) : [String](Class-monkey.lang.String) ( charCodes:[Int](Type-Int) )</code>

## Detailed Discussion

The String type is a fundamental monkey type used to represent sequences of characters.

Please see the Types section of the monkey language reference for more information on the string type.

## Property Documentation

<h3 id="Length">

<code>Method Length : [Int](Type-Int) ()</code>
</h3>

Returns the number of characters contained in the string.

## Method Documentation

<h3 id="Compare">

<code>Method Compare : [Int](Type-Int) ( str:[String](Class-monkey.lang.String) )</code>
</h3>

Compares two strings. Returns a value \<0 if this string is less than **str**, a value \>0 if this string is greater than **str**, or 0 if the strings are equal.

<h3 id="Contains">

<code>Method Contains : [Bool](Type-Bool) ( str:[String](Class-monkey.lang.String) )</code>
</h3>

Returns true if the string contains **str**, else false.

<h3 id="EndsWith">

<code>Method EndsWith : [Bool](Type-Bool) ( str:[String](Class-monkey.lang.String) )</code>
</h3>

Returns true if this string ends with **str**, else false.

<h3 id="Find">

<code>Method Find : [Int](Type-Int) ( str:[String](Class-monkey.lang.String), start:[Int](Type-Int) )</code>
</h3>

Returns the offset of the first occurrence of **str** within this string, starting at the specified start offset.

Returns -1 if **str** is not found.

<h3 id="FindLast">

<code>Method FindLast : [Int](Type-Int) ( str:[String](Class-monkey.lang.String) )</code>
</h3>

Returns the offset of the last occurrence of **str** within this string.

Returns -1 if **str** is not found.

<h3 id="FindLast(2)">

<code>Method FindLast : [Int](Type-Int) ( str:[String](Class-monkey.lang.String), start:[Int](Type-Int) )</code>
</h3>

Returns the offset of the last occurrence of **str** within this string, starting at the optional offset specified by **start**.

Returns -1 if **str** is not found.

<h3 id="Join">

<code>Method Join : [String](Class-monkey.lang.String) ( pieces:[String](Class-monkey.lang.String) )</code>
</h3>

Creates a single string by joining together each element of **pieces**, using the current string as a separator.

<h3 id="Replace">

<code>Method Replace : [String](Class-monkey.lang.String) ( findStr:[String](Class-monkey.lang.String), replaceStr:[String](Class-monkey.lang.String) )</code>
</h3>

Replaces all occurrences of **findStr** with **replaceStr** and returns the result.

<h3 id="Split">

<code>Method Split : String[] ( separator:[String](Class-monkey.lang.String) )</code>
</h3>

Splits this string into an array of pieces, using the **separator** string to delimit each piece.

<h3 id="StartsWith">

<code>Method StartsWith : [Bool](Type-Bool) ( str:[String](Class-monkey.lang.String) )</code>
</h3>

Returns true if the string starts with **str**, else false.

<h3 id="ToChars">

<code>Method ToChars : [Int](Type-Int)[] ()</code>
</h3>

Converts string to an array of character codes.

<h3 id="ToLower">

<code>Method ToLower : [String](Class-monkey.lang.String) ()</code>
</h3>

Converts the string to lowercase and returns the result.

#### See also

- [ToUpper](#String.ToUpper)

<h3 id="ToUpper">

<code>Method ToUpper : [String](Class-monkey.lang.String) ()</code>
</h3>

Converts the string to uppercase and returns the result.

#### See also

- [ToLower](#String.ToLower)

<h3 id="Trim">

<code>Method Trim : [String](Class-monkey.lang.String) ()</code>
</h3>

Removes any leading and trailing whitespace from the string and returns the result.

## Function Documentation

<h3 id="FromChar">

<code>Function FromChar : [String](Class-monkey.lang.String) ( charCode:[Int](Type-Int) )</code>
</h3>

Creates and returns a string of length 1 containing the character code specified by **charCode**.

<h3 id="FromChars">

<code>Function FromChars : [String](Class-monkey.lang.String) ( charCodes:[Int](Type-Int) )</code>
</h3>

Creates and returns a string containing the character codes in the specified **charCode** array.
