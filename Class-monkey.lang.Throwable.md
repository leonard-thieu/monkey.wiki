The Throwable class must be extended by all classes that are intended to be used with [Throw](Keyword-Throw).

## Extended by

- <code>[StreamError](Class-brl.stream.StreamError)</code>
- <code>[JsonError](Class-brl.json.JsonError)</code>

## Detailed Discussion

The Throwable class must be extended by all classes that are intended to be used with [Throw](Keyword-Throw).

The Throwable class currently has no members.

Any attempt to throw an object that doesn't extend Throwable will result in a compile time error.

```monkey
Class MyThrowable Extends Throwable

    Field msg:String

    Method New( msg:String )
        Self.msg=msg
    End
End

Function Test:Void()
    Throw New MyThrowable( "Thrown!" )
End

Function Main()
    Try
        Test
    Catch t:MyThrowable
        Print "MyThrowable thrown: msg="+t.msg
    End
End
```
