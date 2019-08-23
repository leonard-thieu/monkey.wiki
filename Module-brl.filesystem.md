The filesystem module allows you to inspect and modify files on the filesystem.

## Constants

- `FILETYPE_DIR : Int`
- `FILETYPE_FILE : Int`
- `FILETYPE_NONE : Int`

## Functions

- <code>[CopyDir](#CopyDir) : [Bool](Type-Bool) ( srcpath:[String](Class-monkey.lang.String), dstpath:[String](Class-monkey.lang.String), recursive:[Bool](Type-Bool), hidden:[Bool](Type-Bool) )</code>
- <code>[CopyFile](#CopyFile) : [Bool](Type-Bool) ( src:[String](Class-monkey.lang.String), dst:[String](Class-monkey.lang.String) )</code>
- <code>[CreateDir](#CreateDir) : [Bool](Type-Bool) ( path:[String](Class-monkey.lang.String) )</code>
- <code>[CreateFile](#CreateFile) : [Bool](Type-Bool) ( path:[String](Class-monkey.lang.String) )</code>
- <code>[DeleteDir](#DeleteDir) : [Bool](Type-Bool) ( path:[String](Class-monkey.lang.String), recursive:[Bool](Type-Bool) )</code>
- <code>[DeleteFile](#DeleteFile) : [Bool](Type-Bool) ( path:[String](Class-monkey.lang.String) )</code>
- <code>[FileSize](#FileSize) : [Int](Type-Int) ( path:[String](Class-monkey.lang.String) )</code>
- <code>[FileTime](#FileTime) : [Int](Type-Int) ( path:[String](Class-monkey.lang.String) )</code>
- <code>[FileType](#FileType) : [Int](Type-Int) ( path:[String](Class-monkey.lang.String) )</code>
- <code>[LoadDir](#LoadDir) : String[] ( path:[String](Class-monkey.lang.String), recursive:[Bool](Type-Bool), hidden:[Bool](Type-Bool) )</code>
- <code>[RealPath](#RealPath) : [String](Class-monkey.lang.String) ( path:[String](Class-monkey.lang.String) )</code>

## Detailed Discussion

The filesystem module allows you to inspect and modify files on the filesystem.

The filesystem module is currently only available for the android, ios, win8, glfw and stdcpp targets.

```monkey
#If TARGET<>"android" And TARGET<>"ios" And TARGET<>"winrt" And TARGET<>"glfw"
#Error "Invalid target"
#Endif

Import mojo

Import brl.FileSystem

Class MyApp Extends App

    Method OnCreate()

        DeleteDir  "monkey://internal/dir1",True
        DeleteDir  "monkey://internal/dir2",True
        DeleteDir  "monkey://internal/dir3",True

        CreateDir  "monkey://internal/dir1"
        CreateFile "monkey://internal/dir1/file1"
        CreateFile "monkey://internal/dir1/file2"
        CreateDir  "monkey://internal/dir1/dir2"
        CreateFile "monkey://internal/dir1/dir2/file5"

        CreateDir  "monkey://internal/dir2"
        CreateFile "monkey://internal/dir2/file3"
        CreateFile "monkey://internal/dir2/file4"

        CopyDir    "monkey://internal/dir1","monkey://internal/dir3",True
        DeleteFile "monkey://internal/dir1/file1"
        DeleteFile "monkey://internal/dir3/dir2/file5"

        SetUpdateRate 60
    End

    Method OnUpdate()
    End

    Method OnRender()
        Scale 2,2
        Cls
        Local y:=0
        For Local f:=Eachin LoadDir( "monkey://internal/",True )
            Local p:="monkey://internal/"+f
            Local nm:=(f+"                    ")[..20]
            Local ty:=""
            If FileType( p )=FILETYPE_FILE
                ty=FileSize( p )
            Else
                ty="(dir)"
            Endif
            DrawText nm+ty,0,y
            y+=12
        Next
    End
End

Function Main()

    New MyApp

End
```
## Function Documentation

<h4 id="CopyDir"></h4>

#### <code>Function CopyDir : [Bool](Type-Bool) ( srcpath:[String](Class-monkey.lang.String), dstpath:[String](Class-monkey.lang.String), recursive:[Bool](Type-Bool), hidden:[Bool](Type-Bool) )</code>

Copies the directory at srcpath to dstpath, creating dstpath if necessary.

If recursive is True, then subdirectories are also copied.

If hidden is True, then hidden files - files starting with a dot - are also copied.

Returns True if the directory was successfully copied.

<h4 id="CopyFile"></h4>

#### <code>Function CopyFile : [Bool](Type-Bool) ( src:[String](Class-monkey.lang.String), dst:[String](Class-monkey.lang.String) )</code>

Copies a file from srcpath to dstpath.

Returns True if the file was successfully copied.

<h4 id="CreateDir"></h4>

#### <code>Function CreateDir : [Bool](Type-Bool) ( path:[String](Class-monkey.lang.String) )</code>

Create a new directory at path.

Returns True if the directory was successfully created.

<h4 id="CreateFile"></h4>

#### <code>Function CreateFile : [Bool](Type-Bool) ( path:[String](Class-monkey.lang.String) )</code>

Creates a new file at **path**.

If the file already exists, it's contents are discarded and a new empty file is created.

Returns True if the file was successfully created.

<h4 id="DeleteDir"></h4>

#### <code>Function DeleteDir : [Bool](Type-Bool) ( path:[String](Class-monkey.lang.String), recursive:[Bool](Type-Bool) )</code>

Deletes the directory at path.

If recursive is True, then subdirectories are also deleted - use with care!

If recursive if False and the directory contains files, DeleteDir will fail.

Returns True if the directory was successfully deleted.

<h4 id="DeleteFile"></h4>

#### <code>Function DeleteFile : [Bool](Type-Bool) ( path:[String](Class-monkey.lang.String) )</code>

Deletes the specified file.

Returns True if the file was successfully deleted.

<h4 id="FileSize"></h4>

#### <code>Function FileSize : [Int](Type-Int) ( path:[String](Class-monkey.lang.String) )</code>

Return the length of a file, in bytes, or 0 if the file does not exist.

<h4 id="FileTime"></h4>

#### <code>Function FileTime : [Int](Type-Int) ( path:[String](Class-monkey.lang.String) )</code>

Return the time the file was last modified, or 0 if the file does not exist.

The returned value is the number of seconds since Jan 1 1970.

<h4 id="FileType"></h4>

#### <code>Function FileType : [Int](Type-Int) ( path:[String](Class-monkey.lang.String) )</code>

Returns an integer representing the type of a file, one of: FILETYPE_NONE for no file, FILETYPE_FILE for a normal file, FILETYPE_DIR for a directory.

<h4 id="LoadDir"></h4>

#### <code>Function LoadDir : String[] ( path:[String](Class-monkey.lang.String), recursive:[Bool](Type-Bool), hidden:[Bool](Type-Bool) )</code>

Loads the file names in the directory specified by **path** into a string array.

If **recursive** is True, LoadDir will also load file and directory names in subdirectories.

If **hidden** is True, then hidden files - files starting with a dot - are also loaded.

<h4 id="RealPath"></h4>

#### <code>Function RealPath : [String](Class-monkey.lang.String) ( path:[String](Class-monkey.lang.String) )</code>

Converts **path** to an absolute filesystem path.
