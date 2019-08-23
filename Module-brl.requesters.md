The requesters module allows you to use simple modal requesters with the glfw3 target on Mac and Windows only!

## Functions

- <code>[Confirm](#Confirm) : [Bool](Type-Bool) ( title:[String](Class-monkey.lang.String), text:[String](Class-monkey.lang.String), serious:[Bool](Type-Bool) )</code>
- <code>[Notify](#Notify) : [Void](Return-type-Void) ( title:[String](Class-monkey.lang.String), text:[String](Class-monkey.lang.String), serious:[Bool](Type-Bool) )</code>
- <code>[Proceed](#Proceed) : [Bool](Type-Bool) ( title:[String](Class-monkey.lang.String), text:[String](Class-monkey.lang.String), serious:[Bool](Type-Bool) )</code>
- <code>[RequestDir](#RequestDir) : [String](Class-monkey.lang.String) ( title:[String](Class-monkey.lang.String), dir:[String](Class-monkey.lang.String) )</code>
- <code>[RequestFile](#RequestFile) : [String](Class-monkey.lang.String) ( title:[String](Class-monkey.lang.String), filters:[String](Class-monkey.lang.String), save:[Bool](Type-Bool), file:[String](Class-monkey.lang.String) )</code>

## Detailed Discussion

The requesters module allows you to use simple modal requesters with the glfw3 target on Mac and Windows only!

## Function Documentation

<h4 id="Confirm"></h4>

#### <code>Function Confirm : [Bool](Type-Bool) ( title:[String](Class-monkey.lang.String), text:[String](Class-monkey.lang.String), serious:[Bool](Type-Bool) )</code>

Confirm activates a simple modal dialog requesting the user to select between YES and NO options. If the user selects YES, then Confirm returns true. Otherwise, false is returned.

<h4 id="Notify"></h4>

#### <code>Function Notify : [Void](Return-type-Void) ( title:[String](Class-monkey.lang.String), text:[String](Class-monkey.lang.String), serious:[Bool](Type-Bool) )</code>

Notify activates a simple modal dialog informing the user of an event. The optional **serious** flag can be used to indicate a 'critical' event.

<h4 id="Proceed"></h4>

#### <code>Function Proceed : [Bool](Type-Bool) ( title:[String](Class-monkey.lang.String), text:[String](Class-monkey.lang.String), serious:[Bool](Type-Bool) )</code>

Proceed activates a simple modal dialog requesting the user to select between YES, NO and CANCEL options. If the user selects YES, then Proceed return 1. If the user selects NO, then Proceed returns 0. Otherwise, Proceed returns -1.

<h4 id="RequestDir"></h4>

#### <code>Function RequestDir : [String](Class-monkey.lang.String) ( title:[String](Class-monkey.lang.String), dir:[String](Class-monkey.lang.String) )</code>

RequestDir activates a modal directory requester dialog.

<h4 id="RequestFile"></h4>

#### <code>Function RequestFile : [String](Class-monkey.lang.String) ( title:[String](Class-monkey.lang.String), filters:[String](Class-monkey.lang.String), save:[Bool](Type-Bool), file:[String](Class-monkey.lang.String) )</code>

RequestFile activates a modal file requester dialog.

The optional **filters** string can either be a comma separated list of file extensions or, as in the following example, groups of extensions that begin with a "group:" and are separated by a semicolon.

The **save** parameter can be true to create a save-style requester, or false to create a load-style requester.

```monkey
Import mojo

Import brl.requesters

Class MyApp Extends App

    Method OnCreate()
        Local filter:="Image Files:png,jpg,bmp;Text Files:txt;All Files:*"
        Local file:=RequestFile( "Select graphic file to open",filter )
        If file Notify "Image file selected",file
    End

End

Function Main()

    New MyApp

End
```
