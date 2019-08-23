Creates and initialises object of given class.

## Syntax

&emsp;&emsp;**Local** _Identifier_ **:** _Class_ [ **=** **New** _Class_ ]

&emsp;&emsp;**Local** _Identifier_ **:=** **New** _Class_

## Description

The New operator creates a new object of the given class and assigns it to an identifier of that class.

The alternative syntax provided allows the identifier's class to be deduced from the expression.

See the Classes section of the monkey language reference for more details on the New operator.

## See also

- [Classes](Monkey-language-reference#classes)

## Examples

```monkey
Class MyObject
  Field whatever:Int = 1
End

Local thing:MyObject = New MyObject

' thing is now an object of type MyObject...

Print thing.whatever
```
