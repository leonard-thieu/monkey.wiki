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

<h4 id="Length"></h4>

#### <code>Method Length : [Int](Type-Int) ()</code>

Returns the number of characters contained in the string.

## Method Documentation

<h4 id="Compare"></h4>

#### <code>Method Compare : [Int](Type-Int) ( str:[String](Class-monkey.lang.String) )</code>

Compares two strings. Returns a value \<0 if this string is less than **str**, a value \>0 if this string is greater than **str**, or 0 if the strings are equal.

<h4 id="Contains"></h4>

#### <code>Method Contains : [Bool](Type-Bool) ( str:[String](Class-monkey.lang.String) )</code>

Returns true if the string contains **str**, else false.

<h4 id="EndsWith"></h4>

#### <code>Method EndsWith : [Bool](Type-Bool) ( str:[String](Class-monkey.lang.String) )</code>

Returns true if this string ends with **str**, else false.

<h4 id="Find"></h4>

#### <code>Method Find : [Int](Type-Int) ( str:[String](Class-monkey.lang.String), start:[Int](Type-Int) )</code>

Returns the offset of the first occurrence of **str** within this string, starting at the specified start offset.

Returns -1 if **str** is not found.

<h4 id="FindLast"></h4>

#### <code>Method FindLast : [Int](Type-Int) ( str:[String](Class-monkey.lang.String) )</code>

Returns the offset of the last occurrence of **str** within this string.

Returns -1 if **str** is not found.

<h4 id="FindLast(2)"></h4>

#### <code>Method FindLast : [Int](Type-Int) ( str:[String](Class-monkey.lang.String), start:[Int](Type-Int) )</code>

Returns the offset of the last occurrence of **str** within this string, starting at the optional offset specified by **start**.

Returns -1 if **str** is not found.

<h4 id="Join"></h4>

#### <code>Method Join : [String](Class-monkey.lang.String) ( pieces:[String](Class-monkey.lang.String) )</code>

Creates a single string by joining together each element of **pieces**, using the current string as a separator.

<h4 id="Replace"></h4>

#### <code>Method Replace : [String](Class-monkey.lang.String) ( findStr:[String](Class-monkey.lang.String), replaceStr:[String](Class-monkey.lang.String) )</code>

Replaces all occurrences of **findStr** with **replaceStr** and returns the result.

<h4 id="Split"></h4>

#### <code>Method Split : String[] ( separator:[String](Class-monkey.lang.String) )</code>

Splits this string into an array of pieces, using the **separator** string to delimit each piece.

<h4 id="StartsWith"></h4>

#### <code>Method StartsWith : [Bool](Type-Bool) ( str:[String](Class-monkey.lang.String) )</code>

Returns true if the string starts with **str**, else false.

<h4 id="ToChars"></h4>

#### <code>Method ToChars : [Int](Type-Int)[] ()</code>

Converts string to an array of character codes.

<h4 id="ToLower"></h4>

#### <code>Method ToLower : [String](Class-monkey.lang.String) ()</code>

Converts the string to lowercase and returns the result.

#### See also

- [ToUpper](#ToUpper)

<h4 id="ToUpper"></h4>

#### <code>Method ToUpper : [String](Class-monkey.lang.String) ()</code>

Converts the string to uppercase and returns the result.

#### See also

- [ToLower](#ToLower)

<h4 id="Trim"></h4>

#### <code>Method Trim : [String](Class-monkey.lang.String) ()</code>

Removes any leading and trailing whitespace from the string and returns the result.

## Function Documentation

<h4 id="FromChar"></h4>

#### <code>Function FromChar : [String](Class-monkey.lang.String) ( charCode:[Int](Type-Int) )</code>

Creates and returns a string of length 1 containing the character code specified by **charCode**.

<h4 id="FromChars"></h4>

#### <code>Function FromChars : [String](Class-monkey.lang.String) ( charCodes:[Int](Type-Int) )</code>

Creates and returns a string containing the character codes in the specified **charCode** array.
