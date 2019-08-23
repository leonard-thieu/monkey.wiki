The os module provides miscellaneous operating system functionality, such as file, directory and environment variable access.

## Constants

- `FILETYPE_DIR : Int`
- `FILETYPE_FILE : Int`
- `FILETYPE_NONE : Int`

## Functions

- <code>[AppArgs](#AppArgs) : String[] ()</code>
- <code>[AppPath](#AppPath) : [String](Class-monkey.lang.String) ()</code>
- <code>[ChangeDir](#ChangeDir) : [Int](Type-Int) ( path:[String](Class-monkey.lang.String) )</code>
- <code>[CopyDir](#CopyDir) : [Int](Type-Int) ( srcpath:[String](Class-monkey.lang.String), dstpath:[String](Class-monkey.lang.String), recursive:[Bool](Type-Bool), hidden:[Bool](Type-Bool) )</code>
- <code>[CopyFile](#CopyFile) : [Int](Type-Int) ( src:[String](Class-monkey.lang.String), dst:[String](Class-monkey.lang.String) )</code>
- <code>[CreateDir](#CreateDir) : [Int](Type-Int) ( path:[String](Class-monkey.lang.String) )</code>
- <code>[CurrentDir](#CurrentDir) : [String](Class-monkey.lang.String) ()</code>
- <code>[DeleteDir](#DeleteDir) : [Int](Type-Int) ( path:[String](Class-monkey.lang.String) )</code>
- <code>[DeleteDir](#DeleteDir(2)) : [Int](Type-Int) ( path:[String](Class-monkey.lang.String), recursive:[Bool](Type-Bool) )</code>
- <code>[DeleteFile](#DeleteFile) : [Int](Type-Int) ( path:[String](Class-monkey.lang.String) )</code>
- <code>[Execute](#Execute) : [Int](Type-Int) ( cmd:[String](Class-monkey.lang.String) )</code>
- <code>[ExitApp](#ExitApp) : [Int](Type-Int) ( retcode:[Int](Type-Int) )</code>
- <code>[ExtractDir](#ExtractDir) : [String](Class-monkey.lang.String) ( path:[String](Class-monkey.lang.String) )</code>
- <code>[ExtractExt](#ExtractExt) : [String](Class-monkey.lang.String) ( path:[String](Class-monkey.lang.String) )</code>
- <code>[FileSize](#FileSize) : [Int](Type-Int) ( path:[String](Class-monkey.lang.String) )</code>
- <code>[FileTime](#FileTime) : [Int](Type-Int) ( path:[String](Class-monkey.lang.String) )</code>
- <code>[FileType](#FileType) : [Int](Type-Int) ( path:[String](Class-monkey.lang.String) )</code>
- <code>[GetEnv](#GetEnv) : [String](Class-monkey.lang.String) ( name:[String](Class-monkey.lang.String) )</code>
- <code>[HostOS](#HostOS) : [String](Class-monkey.lang.String) ()</code>
- <code>[LoadDir](#LoadDir) : String[] ( path:[String](Class-monkey.lang.String) )</code>
- <code>[LoadDir](#LoadDir(2)) : String[] ( path:[String](Class-monkey.lang.String), recursive:[Bool](Type-Bool), hidden:[Bool](Type-Bool) )</code>
- <code>[LoadString](#LoadString) : [String](Class-monkey.lang.String) ( path:[String](Class-monkey.lang.String) )</code>
- <code>[RealPath](#RealPath) : [String](Class-monkey.lang.String) ( path:[String](Class-monkey.lang.String) )</code>
- <code>[SaveString](#SaveString) : [Int](Type-Int) ( str:[String](Class-monkey.lang.String), path:[String](Class-monkey.lang.String) )</code>
- <code>[SetEnv](#SetEnv) : [Int](Type-Int) ( name:[String](Class-monkey.lang.String), value:[String](Class-monkey.lang.String) )</code>
- <code>[StripAll](#StripAll) : [String](Class-monkey.lang.String) ( path:[String](Class-monkey.lang.String) )</code>
- <code>[StripDir](#StripDir) : [String](Class-monkey.lang.String) ( path:[String](Class-monkey.lang.String) )</code>
- <code>[StripExt](#StripExt) : [String](Class-monkey.lang.String) ( path:[String](Class-monkey.lang.String) )</code>

## Detailed Discussion

The os module provides miscellaneous operating system functionality, such as file, directory and environment variable access.

The os module also includes several string processing functions for extracting various components from file system paths such as directory and file extension.

IMPORTANT: The os module is currently only available for the glfw and stdcpp targets.

## Function Documentation

<h3 id="AppArgs">

<code>Function AppArgs : String[] ()</code>
</h3>

Returns the application startup parameters.

<h3 id="AppPath">

<code>Function AppPath : [String](Class-monkey.lang.String) ()</code>
</h3>

Returns the file system path of the currently running application.

<h3 id="ChangeDir">

<code>Function ChangeDir : [Int](Type-Int) ( path:[String](Class-monkey.lang.String) )</code>
</h3>

Changes the current directory of the running application.

<h3 id="CopyDir">

<code>Function CopyDir : [Int](Type-Int) ( srcpath:[String](Class-monkey.lang.String), dstpath:[String](Class-monkey.lang.String), recursive:[Bool](Type-Bool), hidden:[Bool](Type-Bool) )</code>
</h3>

Copies the directory at srcpath to dstpath, creating dstpath if necessary.

If recursive is True, then subdirectories are also copied.

If hidden is True, then hidden files - files starting with a dot - are also copied.

<h3 id="CopyFile">

<code>Function CopyFile : [Int](Type-Int) ( src:[String](Class-monkey.lang.String), dst:[String](Class-monkey.lang.String) )</code>
</h3>

Copies a file from srcpath to dstpath.

<h3 id="CreateDir">

<code>Function CreateDir : [Int](Type-Int) ( path:[String](Class-monkey.lang.String) )</code>
</h3>

Create a new directory at path.

<h3 id="CurrentDir">

<code>Function CurrentDir : [String](Class-monkey.lang.String) ()</code>
</h3>

Returns the current directory of the currently running application.

<h3 id="DeleteDir">

<code>Function DeleteDir : [Int](Type-Int) ( path:[String](Class-monkey.lang.String) )</code>
</h3>

Deletes the directory at path.

If recursive is True, then subdirectories are also deleted - use with care!

<h3 id="DeleteDir(2)">

<code>Function DeleteDir : [Int](Type-Int) ( path:[String](Class-monkey.lang.String), recursive:[Bool](Type-Bool) )</code>
</h3>

Deletes the directory at path.

If recursive is True, then subdirectories are also deleted - use with care!

<h3 id="DeleteFile">

<code>Function DeleteFile : [Int](Type-Int) ( path:[String](Class-monkey.lang.String) )</code>
</h3>

Deletes the specified file.

<h3 id="Execute">

<code>Function Execute : [Int](Type-Int) ( cmd:[String](Class-monkey.lang.String) )</code>
</h3>

Executes a shell command and returns the result. This is generally 0 for success, or non-0 for failure.

<h3 id="ExitApp">

<code>Function ExitApp : [Int](Type-Int) ( retcode:[Int](Type-Int) )</code>
</h3>

Exits the application with the given return code.

In general, ExitApp should return 0 if successful, or <0 upon failure.

<h3 id="ExtractDir">

<code>Function ExtractDir : [String](Class-monkey.lang.String) ( path:[String](Class-monkey.lang.String) )</code>
</h3>

Extracts and returns the directory of a file system path.

<h3 id="ExtractExt">

<code>Function ExtractExt : [String](Class-monkey.lang.String) ( path:[String](Class-monkey.lang.String) )</code>
</h3>

Extracts and returns the file type extension of a file system path.

<h3 id="FileSize">

<code>Function FileSize : [Int](Type-Int) ( path:[String](Class-monkey.lang.String) )</code>
</h3>

Return the length of a file, in bytes.

<h3 id="FileTime">

<code>Function FileTime : [Int](Type-Int) ( path:[String](Class-monkey.lang.String) )</code>
</h3>

Returns the time the file at path was last modified.

<h3 id="FileType">

<code>Function FileType : [Int](Type-Int) ( path:[String](Class-monkey.lang.String) )</code>
</h3>

Returns an integer representing the type of a file, one of: 0 for no file, 1 for a normal file, 2 for a directory.

<h3 id="GetEnv">

<code>Function GetEnv : [String](Class-monkey.lang.String) ( name:[String](Class-monkey.lang.String) )</code>
</h3>

Gets an environment variable.

<h3 id="HostOS">

<code>Function HostOS : [String](Class-monkey.lang.String) ()</code>
</h3>

Returns a string describing the host operating system. The returned value will be one of:

| HostOS | Operating system
| `winnt` | Windows
| `macos` | MacOS
| `linux` | Linux

<h3 id="LoadDir">

<code>Function LoadDir : String[] ( path:[String](Class-monkey.lang.String) )</code>
</h3>

Loads the file names in the directory specified by path into a string array.

If recursive is True, LoadDir will also load file names in subdirectories, but will not add subdirectories to the output string array.

If hidden is True, then hidden files - files starting with a dot - are also loaded.

<h3 id="LoadDir(2)">

<code>Function LoadDir : String[] ( path:[String](Class-monkey.lang.String), recursive:[Bool](Type-Bool), hidden:[Bool](Type-Bool) )</code>
</h3>

Loads the file names in the directory specified by path into a string array.

If recursive is True, LoadDir will also load file names in subdirectories.

If hidden is True, then hidden files - files starting with a dot - are also loaded.

<h3 id="LoadString">

<code>Function LoadString : [String](Class-monkey.lang.String) ( path:[String](Class-monkey.lang.String) )</code>
</h3>

Loads a string from the file at path.

<h3 id="RealPath">

<code>Function RealPath : [String](Class-monkey.lang.String) ( path:[String](Class-monkey.lang.String) )</code>
</h3>

Returns the real, or 'absolute', file system path corresponding to the given path.

<h3 id="SaveString">

<code>Function SaveString : [Int](Type-Int) ( str:[String](Class-monkey.lang.String), path:[String](Class-monkey.lang.String) )</code>
</h3>

Saves str to a file specified by path.

If a file already exists at path, it will be overwritten.

<h3 id="SetEnv">

<code>Function SetEnv : [Int](Type-Int) ( name:[String](Class-monkey.lang.String), value:[String](Class-monkey.lang.String) )</code>
</h3>

Sets an environment variable.

<h3 id="StripAll">

<code>Function StripAll : [String](Class-monkey.lang.String) ( path:[String](Class-monkey.lang.String) )</code>
</h3>

Removes both the directory and file extension from a file system path, returning just the file name.

<h3 id="StripDir">

<code>Function StripDir : [String](Class-monkey.lang.String) ( path:[String](Class-monkey.lang.String) )</code>
</h3>

Removes the directory from a file system path, and returns the file name and extension.

<h3 id="StripExt">

<code>Function StripExt : [String](Class-monkey.lang.String) ( path:[String](Class-monkey.lang.String) )</code>
</h3>

Extracts and returns the file extension of a file system path.
