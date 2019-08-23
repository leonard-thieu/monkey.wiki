Declares the beginning of a class method.

## Syntax

&emsp;&emsp;**Method** _Identifier_ **:** _ReturnType_ **(** _Parameters_ **)** [ **Property** ] [ **Abstract** ] [ **Final** ]<br>
&emsp;&emsp;&emsp;_Statements_...<br>
&emsp;&emsp;**End** [ **Method** ]

## Description

The Method keyword begins the declaration of a class method.

Please see the Methods section of the monkey language reference for more information on methods.

## See also

- [End](Keyword-End)
- [Class](Keyword-Class)
- [Property](Keyword-Property)
- [Abstract](Keyword-Abstract)
- [Final](Keyword-Final)
- [Classes](Monkey-language-reference#classes)
- [Methods](Monkey-language-reference#methods)

## Examples

An example of methods as statements.

```monkey
Class GameObject

    Field x:Float
    Field y:Float

    Method PrintX ()
        Print x
    End

    Method PrintY ()
        Print y
    End

End

Local g:GameObject = New GameObject

p.x = 100
p.y = 200

' Accessing method...

p.PrintX
p.PrintY
```

Strict mode version of above GameObject class. (Note use of Void return type.)

```monkey
Class GameObject

    Field x:Float
    Field y:Float

    Method PrintX:Void ()
        Print x
    End

    Method PrintY:Void ()
        Print y
    End

End
```

Method returning value of Float type.

```monkey
Class GameObject

    Method AddFloats:Float (value1:Float, value2:Float)
        Return value1 + value2
    End

End

Local g:GameObject = New GameObject

' Accessing method...

Print g.AddFloats (1.5, 2.0)
```
