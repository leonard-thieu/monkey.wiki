A filestream allows you to read/write data from/to a file.

## Extends

- <code>Stream</code>

## Functions

- <code>[Open](#Open) : [FileStream](Class-brl.filestream.FileStream) ( path:[String](Class-monkey.lang.String), mode:[String](Class-monkey.lang.String) )</code>

## Detailed Discussion

A filestream allows you to read/write data from/to a file.

## Function Documentation

<h4 id="Open"></h4>

#### <code>Function Open : [FileStream](Class-brl.filestream.FileStream) ( path:[String](Class-monkey.lang.String), mode:[String](Class-monkey.lang.String) )</code>

Opens a new filestream. The **mode** parameter should be one of the following:

| Mode | Description |
| --- | --- |
| "r" | Open a filestream for reading. |
| "w" | Open a filestream for writing. If the file does not already exist, it will be created. If the file already exists, it will be emptied. |
| "u" | Open a filestream for read/write updating. If the file does not already exist, it will be created. |
| "a" | Open a filestream for read/write appending. This is the same as opening a filestream for updating and seeking to the end. |

#### See also

- [Resource paths](Resource-paths-in-monkey)
