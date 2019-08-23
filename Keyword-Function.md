Declares the beginning of a function.

## Syntax

&emsp;&emsp;**Function** _Identifier_ **:** _ReturnType_ **(** _Parameters_ **)**<br>
&emsp;&emsp;&emsp;_Statements_...<br>
&emsp;&emsp;**End** [ **Function** ]

## Description

The Function keyword begins the declaration of a function.

Please see the Functions section of the monkey language reference for more information on functions.

## See also

- [End](Keyword-End)
- [Functions](Monkey-language-reference#functions)
- [Strict mode](Monkey-language-reference#strict-mode)

## Examples

The Main function, required by all monkey programs.

```monkey
Function Main ()
    Print "Hello"
End
```

The closing keyword End may be replaced with End Function if preferred:

```monkey
Function Main ()
    Print "Hello"
End Function
```

The Main function in Strict mode; requires Int return type and Return statement.

```monkey
Strict

Function Main:Int ()
    Print "Hello"
    Return 0
End
```

A function that returns the result of adding two floating-point values.

```monkey
Function AddFloats:Float (value1:Float, value2:Float)
    Return value1 + value2
End

Print AddFloats (1, 2)
```

For functions that don't return a value in Strict mode, the Void return type must be specified in the function declaration.

```monkey
Strict

Function PrintMessage:Void (message:String)
    Print message
End
```
