Optional For/Next loop modifier specifying size of iteration step. See [For](Keyword-For) for details and examples.

## Syntax

&emsp;&emsp;**For** **Local** _IndexVariable_ **:=** _FirstValue_ **To** _LastValue_ **Step** _StepValue_ <br>
&emsp;&emsp;&emsp;_Statements_...<br>
&emsp;&emsp;**Next**

## Description

The optional Step keyword, followed by a constant value, allows control over the size of the iteration step in a For/Next loop.

## See also

- [For](Keyword-For)
- [Next](Keyword-Next)
- [To](Keyword-To)
- [Until](Keyword-Until)

## Examples

```monkey
For k=1 To 1000 Step 100
    Print k
Next
```
