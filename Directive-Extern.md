External code directive.

## Syntax

&emsp;&emsp;**Extern** [ **Private** ]

## Description

The Extern directive is used to connect Monkey code to non-Monkey code. It lets you mix Monkey code (to be translated into the target platform language) with native target platform code.

The optional Private modifier can be used to prevent external declarations from being visible outside the current module.

For further information on Extern, please see the Extern section of the monkey language reference.

## See also

- [Public](Directive-Public)
- [Extern](Monkey-language-reference#external-declarations)

## Examples

```monkey
Extern
    ' External declarations

Public
    ' Return to public declarations
```
