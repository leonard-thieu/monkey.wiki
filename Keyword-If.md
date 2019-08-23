Marks the start of a conditional If block.

## Syntax

&emsp;&emsp;**If** _Expression_ [ **Then** ]<br>
&emsp;&emsp;&emsp;_Statements_...<br>
&emsp;&emsp;**Endif**

&emsp;&emsp;**If** _Expression_ [ **Then** ]<br>
&emsp;&emsp;&emsp;_Statements_...<br>
&emsp;&emsp;**End** **If**

&emsp;&emsp;**If** _Expression_ [ **Then** ]<br>
&emsp;&emsp;&emsp;_Statements_...<br>
&emsp;&emsp;**End**

&emsp;&emsp;**If** _Expression_ [ **Then** ] _Statement_

## Description

If marks the start of a conditional block, whereby the statements within will be executed if _Expression_ is True. The keyword [Then](Keyword-Then) after the expression is optional.

An If block is closed by the [Endif](Keyword-Endif) keyword, or, optionally, End If, or simply End.

There is also a single-line variant available, which does not use an Endif closing statement; the expression to be tested is followed by an optional Then keyword, then the statement(s) to be executed.

Program flow can be modified within an If block using [Else](Keyword-Else) and [Elseif](Keyword-Elseif).

## See also

- [Else](Keyword-Else)
- [Elseif](Keyword-Elseif)
- [Endif](Keyword-Endif)
- [End](Keyword-End)
- [Statements](Monkey-language-reference#statements)

## Examples

```monkey
' Simple variable check:

If a = 1
    Print "a equals one"
Endif

' Same, using End If instead of Endif:

If a = 1
    Print "a equals one"
End If

' Same again, but using End:

If a = 1
    Print "a equals one"
End

' Single-line example, using Then:

If a = 1 Then Print "a equals one"

' The 'Then' separator is optional:

If a = 1 Print "a equals one"
```
