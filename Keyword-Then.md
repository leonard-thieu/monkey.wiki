Optional separator used for readability in If blocks.

## Syntax

&emsp;&emsp;**If** _Expression_ [ **Then** ]<br>
&emsp;&emsp;&emsp;_Statements_...<br>
&emsp;&emsp;**EndIf**

&emsp;&emsp;**If** _Expression_ **Then** _Statement_

## Description

The keyword Then allows separation of expression and statement(s); however, its only function is to aid readability according to programmer preference and it can be safely left out.

## See also

- [If](Keyword-If)

## Examples

```monkey
' Simple variable check:

If a = 1 Then
    Print "a equals one"
Endif

' Single-line example, using Then:

If a = 1 Then Print "a equals one"

' The 'Then' separator is optional:

If a = 1 Print "a equals one"
```
