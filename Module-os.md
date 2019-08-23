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

<h4 id="AppArgs"></h4>

#### <code>Function AppArgs : String[] ()</code>

Returns the application startup parameters.

<h4 id="AppPath"></h4>

#### <code>Function AppPath : [String](Class-monkey.lang.String) ()</code>

Returns the file system path of the currently running application.

<h4 id="ChangeDir"></h4>

#### <code>Function ChangeDir : [Int](Type-Int) ( path:[String](Class-monkey.lang.String) )</code>

Changes the current directory of the running application.

<h4 id="CopyDir"></h4>

#### <code>Function CopyDir : [Int](Type-Int) ( srcpath:[String](Class-monkey.lang.String), dstpath:[String](Class-monkey.lang.String), recursive:[Bool](Type-Bool), hidden:[Bool](Type-Bool) )</code>

Copies the directory at srcpath to dstpath, creating dstpath if necessary.

If recursive is True, then subdirectories are also copied.

If hidden is True, then hidden files - files starting with a dot - are also copied.

<h4 id="CopyFile"></h4>

#### <code>Function CopyFile : [Int](Type-Int) ( src:[String](Class-monkey.lang.String), dst:[String](Class-monkey.lang.String) )</code>

Copies a file from srcpath to dstpath.

<h4 id="CreateDir"></h4>

#### <code>Function CreateDir : [Int](Type-Int) ( path:[String](Class-monkey.lang.String) )</code>

Create a new directory at path.

<h4 id="CurrentDir"></h4>

#### <code>Function CurrentDir : [String](Class-monkey.lang.String) ()</code>

Returns the current directory of the currently running application.

<h4 id="DeleteDir"></h4>

#### <code>Function DeleteDir : [Int](Type-Int) ( path:[String](Class-monkey.lang.String) )</code>

Deletes the directory at path.

If recursive is True, then subdirectories are also deleted - use with care!

<h4 id="DeleteDir(2)"></h4>

#### <code>Function DeleteDir : [Int](Type-Int) ( path:[String](Class-monkey.lang.String), recursive:[Bool](Type-Bool) )</code>

Deletes the directory at path.

If recursive is True, then subdirectories are also deleted - use with care!

<h4 id="DeleteFile"></h4>

#### <code>Function DeleteFile : [Int](Type-Int) ( path:[String](Class-monkey.lang.String) )</code>

Deletes the specified file.

<h4 id="Execute"></h4>

#### <code>Function Execute : [Int](Type-Int) ( cmd:[String](Class-monkey.lang.String) )</code>

Executes a shell command and returns the result. This is generally 0 for success, or non-0 for failure.

<h4 id="ExitApp"></h4>

#### <code>Function ExitApp : [Int](Type-Int) ( retcode:[Int](Type-Int) )</code>

Exits the application with the given return code.

In general, ExitApp should return 0 if successful, or <0 upon failure.

<h4 id="ExtractDir"></h4>

#### <code>Function ExtractDir : [String](Class-monkey.lang.String) ( path:[String](Class-monkey.lang.String) )</code>

Extracts and returns the directory of a file system path.

<h4 id="ExtractExt"></h4>

#### <code>Function ExtractExt : [String](Class-monkey.lang.String) ( path:[String](Class-monkey.lang.String) )</code>

Extracts and returns the file type extension of a file system path.

<h4 id="FileSize"></h4>

#### <code>Function FileSize : [Int](Type-Int) ( path:[String](Class-monkey.lang.String) )</code>

Return the length of a file, in bytes.

<h4 id="FileTime"></h4>

#### <code>Function FileTime : [Int](Type-Int) ( path:[String](Class-monkey.lang.String) )</code>

Returns the time the file at path was last modified.

<h4 id="FileType"></h4>

#### <code>Function FileType : [Int](Type-Int) ( path:[String](Class-monkey.lang.String) )</code>

Returns an integer representing the type of a file, one of: 0 for no file, 1 for a normal file, 2 for a directory.

<h4 id="GetEnv"></h4>

#### <code>Function GetEnv : [String](Class-monkey.lang.String) ( name:[String](Class-monkey.lang.String) )</code>

Gets an environment variable.

<h4 id="HostOS"></h4>

#### <code>Function HostOS : [String](Class-monkey.lang.String) ()</code>

Returns a string describing the host operating system. The returned value will be one of:

| HostOS | Operating system |
| --- | --- |
| `winnt` | Windows |
| `macos` | MacOS |
| `linux` | Linux |

<h4 id="LoadDir"></h4>

#### <code>Function LoadDir : String[] ( path:[String](Class-monkey.lang.String) )</code>

Loads the file names in the directory specified by path into a string array.

If recursive is True, LoadDir will also load file names in subdirectories, but will not add subdirectories to the output string array.

If hidden is True, then hidden files - files starting with a dot - are also loaded.

<h4 id="LoadDir(2)"></h4>

#### <code>Function LoadDir : String[] ( path:[String](Class-monkey.lang.String), recursive:[Bool](Type-Bool), hidden:[Bool](Type-Bool) )</code>

Loads the file names in the directory specified by path into a string array.

If recursive is True, LoadDir will also load file names in subdirectories.

If hidden is True, then hidden files - files starting with a dot - are also loaded.

<h4 id="LoadString"></h4>

#### <code>Function LoadString : [String](Class-monkey.lang.String) ( path:[String](Class-monkey.lang.String) )</code>

Loads a string from the file at path.

<h4 id="RealPath"></h4>

#### <code>Function RealPath : [String](Class-monkey.lang.String) ( path:[String](Class-monkey.lang.String) )</code>

Returns the real, or 'absolute', file system path corresponding to the given path.

<h4 id="SaveString"></h4>

#### <code>Function SaveString : [Int](Type-Int) ( str:[String](Class-monkey.lang.String), path:[String](Class-monkey.lang.String) )</code>

Saves str to a file specified by path.

If a file already exists at path, it will be overwritten.

<h4 id="SetEnv"></h4>

#### <code>Function SetEnv : [Int](Type-Int) ( name:[String](Class-monkey.lang.String), value:[String](Class-monkey.lang.String) )</code>

Sets an environment variable.

<h4 id="StripAll"></h4>

#### <code>Function StripAll : [String](Class-monkey.lang.String) ( path:[String](Class-monkey.lang.String) )</code>

Removes both the directory and file extension from a file system path, returning just the file name.

<h4 id="StripDir"></h4>

#### <code>Function StripDir : [String](Class-monkey.lang.String) ( path:[String](Class-monkey.lang.String) )</code>

Removes the directory from a file system path, and returns the file name and extension.

<h4 id="StripExt"></h4>

#### <code>Function StripExt : [String](Class-monkey.lang.String) ( path:[String](Class-monkey.lang.String) )</code>

Extracts and returns the file extension of a file system path.
