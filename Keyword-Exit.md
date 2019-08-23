Allows program flow to 'jump out' of loops, continuing execution after the relevant closing keyword.

## Syntax

&emsp;&emsp;**Exit**

## Description

The Exit keyword allows program flow to 'jump out' of Repeat and While loops, continuing execution after the relevant closing keyword.

## See also

- [Repeat](Keyword-Repeat)
- [While](Keyword-While)

## Examples

```monkey
x = 1

Repeat
    x = x + 1
    If x = 3 Then Exit
Forever

' Program flow will continue here after Exit

Print "Exited loop!"
```

```monkey
x = 1

' Inner loop example

Repeat

    Repeat
        x = x + 1
        If x = 3 Then Exit
    Forever

    ' Program flow will continue here after Exit

    Print "Exited inner loop!"

Forever
```
