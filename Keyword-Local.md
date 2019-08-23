Declares a local variable.

## Syntax

&emsp;&emsp;**Local** _Identifier_ **:** _Type_ [ **=** _Expression_ ]

&emsp;&emsp;**Local** _Identifier_ **:=** _Expression_

## Description

The Local keyword declares a temporary variable of a given type; this variable is valid only within the local scope in which it is declared.

The alternative syntax provided allows the variable's type to be deduced from the expression.

## See also

- [Const](Keyword-Const)
- [Global](Keyword-Global)
- [Field](Keyword-Field)
- [Variables](Monkey-language-reference#variables)

## Examples

```monkey
Local sausages:Int = 100
Local name:String = "Bill"
Local thing:MyObject = New MyObject
```
