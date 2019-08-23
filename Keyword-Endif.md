Marks the end of a conditional block.

## Syntax

&emsp;&emsp;**If** _Expression_ [ **Then** ]<br>
&emsp;&emsp;&emsp;_Statements_...<br>
&emsp;&emsp;**Endif**

## Description

Endif marks the end of a conditional block. Optionally, the variant End If can be used instead. See [If](Keyword-If) for more information on If blocks.

## See also

- [If](Keyword-If)
- [Else](Keyword-Else)
- [Elseif](Keyword-Elseif)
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
```
