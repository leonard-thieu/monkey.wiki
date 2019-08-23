## Imports

- <code>[brl.databuffer](Module-brl.databuffer)</code>

## Classes

- <code>[Process](Class-brl.process.Process)</code>

## Functions

- <code>[AppArgs](#AppArgs) : String[] ()</code>
- <code>[AppPath](#AppPath) : [String](Class-monkey.lang.String) ()</code>
- <code>[ChangeDir](#ChangeDir) : [Int](Type-Int) ( path:[String](Class-monkey.lang.String) )</code>
- <code>[CurrentDir](#CurrentDir) : [String](Class-monkey.lang.String) ()</code>
- <code>[Execute](#Execute) : [Int](Type-Int) ( cmd:[String](Class-monkey.lang.String) )</code>
- <code>[ExitApp](#ExitApp) : [Int](Type-Int) ( retcode:[Int](Type-Int) )</code>
- <code>[GetEnv](#GetEnv) : [String](Class-monkey.lang.String) ( name:[String](Class-monkey.lang.String) )</code>
- <code>[SetEnv](#SetEnv) : [Int](Type-Int) ( name:[String](Class-monkey.lang.String), value:[String](Class-monkey.lang.String) )</code>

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

<h3 id="CurrentDir">

<code>Function CurrentDir : [String](Class-monkey.lang.String) ()</code>
</h3>

Returns the current directory of the currently running application.

<h3 id="Execute">

<code>Function Execute : [Int](Type-Int) ( cmd:[String](Class-monkey.lang.String) )</code>
</h3>

Executes a shell command and returns the result. This is generally 0 for success, or non-0 for failure.

<h3 id="ExitApp">

<code>Function ExitApp : [Int](Type-Int) ( retcode:[Int](Type-Int) )</code>
</h3>

Exits the application with the given return code.

In general, ExitApp should return 0 if successful, or <0 upon failure.

<h3 id="GetEnv">

<code>Function GetEnv : [String](Class-monkey.lang.String) ( name:[String](Class-monkey.lang.String) )</code>
</h3>

Get an environment variable.

<h3 id="SetEnv">

<code>Function SetEnv : [Int](Type-Int) ( name:[String](Class-monkey.lang.String), value:[String](Class-monkey.lang.String) )</code>
</h3>

Set an environment variable.
