Declares a global variable.

## Syntax

&emsp;&emsp;**Global** _Identifier_ **:** _Type_ [ **=** _Expression_ ]

&emsp;&emsp;**Global** _Identifier_ **:=** _Expression_

## Description

The Global keyword declares a permanent variable of a given type; this variable is accessible throughout the entire module scope. Global variables may be declared at module scope, or within a class declaration.

The alternative syntax provided allows the variable's type to be deduced from the expression.

## See also

- [Const](Keyword-Const)
- [Local](Keyword-Local)
- [Field](Keyword-Field)
- [Variables](Monkey-language-reference#variables)

## Examples

```monkey
Global Gravity:Float = 0.9
Global GameName:String = "Gravity Dog"
Global Player:MyObject = New MyObject
```
