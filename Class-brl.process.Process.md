## Properties

- <code>[IsRunning](#IsRunning) : [Bool](Type-Bool) ()</code>

## Methods

- <code>[Kill](#Kill) : [Void](Return-type-Void) ( exitCode:[Int](Type-Int) )</code>
- <code>[ReadStderr](#ReadStderr) : [Int](Type-Int) ( buffer:[DataBuffer](Class-brl.databuffer.DataBuffer), offset:[Int](Type-Int), count:[Int](Type-Int) )</code>
- <code>[ReadStdout](#ReadStdout) : [Int](Type-Int) ( buffer:[DataBuffer](Class-brl.databuffer.DataBuffer), offset:[Int](Type-Int), count:[Int](Type-Int) )</code>
- <code>[Start](#Start) : [Void](Return-type-Void) ( cmd:[String](Class-monkey.lang.String) )</code>
- <code>[StderrAvail](#StderrAvail) : [Int](Type-Int) ()</code>
- <code>[StdoutAvail](#StdoutAvail) : [Int](Type-Int) ()</code>
- <code>[Wait](#Wait) : [Int](Type-Int) ()</code>
- <code>[WriteStdin](#WriteStdin) : [Int](Type-Int) ( buffer:[DataBuffer](Class-brl.databuffer.DataBuffer), offset:[Int](Type-Int), count:[Int](Type-Int) )</code>

## Functions

- <code>[Execute](#Execute) : [String](Class-monkey.lang.String) ( cmd:[String](Class-monkey.lang.String) )</code>

## Property Documentation

<h3 id="IsRunning">

<code>Method IsRunning : [Bool](Type-Bool) ()</code>
</h3>

Returns true is process is currently running.

## Method Documentation

<h3 id="Kill">

<code>Method Kill : [Void](Return-type-Void) ( exitCode:[Int](Type-Int) )</code>
</h3>

Kills process.

<h3 id="ReadStderr">

<code>Method ReadStderr : [Int](Type-Int) ( buffer:[DataBuffer](Class-brl.databuffer.DataBuffer), offset:[Int](Type-Int), count:[Int](Type-Int) )</code>
</h3>

Reads bytes from process stderr into **buffer**.

Returns the number of bytes read.

If the process is running and no bytes are available to be read, this method will block until at least 1 byte has been read.

If the process has finished and no bytes are available to be read, this method will return 0.

<h3 id="ReadStdout">

<code>Method ReadStdout : [Int](Type-Int) ( buffer:[DataBuffer](Class-brl.databuffer.DataBuffer), offset:[Int](Type-Int), count:[Int](Type-Int) )</code>
</h3>

Reads bytes from process stdout into **buffer**.

Returns the number of bytes read.

If the process is running and no bytes are available to be read, this method will block until at least 1 byte has been read.

If the process has finished and no bytes are available to be read, this method will return 0.

<h3 id="Start">

<code>Method Start : [Void](Return-type-Void) ( cmd:[String](Class-monkey.lang.String) )</code>
</h3>

Starts process.

Returns true if process started successfully.

<h3 id="StderrAvail">

<code>Method StderrAvail : [Int](Type-Int) ()</code>
</h3>

Returns the number of bytes available to be read from process stderr.

<h3 id="StdoutAvail">

<code>Method StdoutAvail : [Int](Type-Int) ()</code>
</h3>

Returns the number of bytes available to be read from process stdout.

<h3 id="Wait">

<code>Method Wait : [Int](Type-Int) ()</code>
</h3>

Waits for process to finish and returns process exit code.

<h3 id="WriteStdin">

<code>Method WriteStdin : [Int](Type-Int) ( buffer:[DataBuffer](Class-brl.databuffer.DataBuffer), offset:[Int](Type-Int), count:[Int](Type-Int) )</code>
</h3>

Writes bytes from **buffer** to process stdin.

## Function Documentation

<h3 id="Execute">

<code>Function Execute : [String](Class-monkey.lang.String) ( cmd:[String](Class-monkey.lang.String) )</code>
</h3>

Runs a process, waits for it to finish, and returns the process stdout output.
