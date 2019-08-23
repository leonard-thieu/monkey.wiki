Declares the end of a class, function, method or similar block-style definition, or of certain loop or conditional blocks.

## Syntax

&emsp;&emsp;_Block keyword_<br>
&emsp;&emsp;**End** [ _Block keyword_ ]

## Description

The End keyword closes off a class, function, method or similar block (eg. interfaces, future additions), but may also be used in place of block-specific keywords which close certain loops or conditional blocks (ie. those that don't need to perform testing at the end of the block).

End may also be combined with a space followed by the block opening keyword. For example, a Class block may be closed by End or End Class according to individual preference.

Some examples are listed below.

### Class-block closing options

```monkey
Class
    ' Contents...
End
```

```monkey
Class
    ' Contents...
End Class
```

### Function-block closing options

```monkey
Function
    ' Contents...
End
```

```monkey
Function
    ' Contents...
End Function
```

### If-block closing options

```monkey
If
    ' Contents...
Endif
```

```monkey
If
    ' Contents...
End
```

```monkey
If
    ' Contents...
End If
```

### Select-block closing options

```monkey
Select
    ' Contents...
End
```

```monkey
Select
    ' Contents...
End Select
```

### For-loop closing options

```monkey
For
    ' Contents...
Next
```

```monkey
For
    ' Contents...
End
```

```monkey
For
    ' Contents...
End For
```

### While-block closing options

```monkey
While
    ' Contents...
Wend
```

```monkey
While
    ' Contents...
End
```

```monkey
While
    ' Contents...
End While
```

## See also

- [Class](Keyword-Class)
- [Function](Keyword-Function)
- [Method](Keyword-Method)
- [Interface](Keyword-Interface)
- [If](Keyword-If)
- [Endif](Keyword-Endif)
- [Select](Keyword-Select)
- [For](Keyword-For)
- [Next](Keyword-Next)
- [While](Keyword-While)
- [Wend](Keyword-Wend)

## Examples

Classes, functions, etc:

```monkey
' CLASS BLOCKS:

    Class Animal
        ' Code
    End

    Class Animal
        ' Code
    End Class

' FUNCTION BLOCKS:

    Function Walk ()
        ' Code
    End

    Function Walk ()
        ' Code
    End Function
```

Loop/conditional blocks:

```monkey
' IF BLOCKS:

    If a = b
        ' Code
    Endif

    If a = b
        ' Code
    End If

    If a = b
        ' Code
    End

' FOR BLOCKS:

    For a = 1 To 10
        ' Code
    Next

    For a = 1 To 10
        ' Code
    End For

    For a = 1 To 10
        ' Code
    End

' WHILE BLOCKS:

    While a < b
        ' Code
    Wend

    While a < b
        ' Code
    End While

    While a < b
        ' Code
    End
```
