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

<h4 id="AppArgs"></h4>

#### <code>Function AppArgs : String[] ()</code>

Returns the application startup parameters.

<h4 id="AppPath"></h4>

#### <code>Function AppPath : [String](Class-monkey.lang.String) ()</code>

Returns the file system path of the currently running application.

<h4 id="ChangeDir"></h4>

#### <code>Function ChangeDir : [Int](Type-Int) ( path:[String](Class-monkey.lang.String) )</code>

Changes the current directory of the running application.

<h4 id="CurrentDir"></h4>

#### <code>Function CurrentDir : [String](Class-monkey.lang.String) ()</code>

Returns the current directory of the currently running application.

<h4 id="Execute"></h4>

#### <code>Function Execute : [Int](Type-Int) ( cmd:[String](Class-monkey.lang.String) )</code>

Executes a shell command and returns the result. This is generally 0 for success, or non-0 for failure.

<h4 id="ExitApp"></h4>

#### <code>Function ExitApp : [Int](Type-Int) ( retcode:[Int](Type-Int) )</code>

Exits the application with the given return code.

In general, ExitApp should return 0 if successful, or <0 upon failure.

<h4 id="GetEnv"></h4>

#### <code>Function GetEnv : [String](Class-monkey.lang.String) ( name:[String](Class-monkey.lang.String) )</code>

Get an environment variable.

<h4 id="SetEnv"></h4>

#### <code>Function SetEnv : [Int](Type-Int) ( name:[String](Class-monkey.lang.String), value:[String](Class-monkey.lang.String) )</code>

Set an environment variable.
