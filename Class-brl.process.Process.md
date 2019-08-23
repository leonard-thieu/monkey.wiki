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

<h4 id="IsRunning"></h4>

#### <code>Method IsRunning : [Bool](Type-Bool) ()</code>

Returns true is process is currently running.

## Method Documentation

<h4 id="Kill"></h4>

#### <code>Method Kill : [Void](Return-type-Void) ( exitCode:[Int](Type-Int) )</code>

Kills process.

<h4 id="ReadStderr"></h4>

#### <code>Method ReadStderr : [Int](Type-Int) ( buffer:[DataBuffer](Class-brl.databuffer.DataBuffer), offset:[Int](Type-Int), count:[Int](Type-Int) )</code>

Reads bytes from process stderr into **buffer**.

Returns the number of bytes read.

If the process is running and no bytes are available to be read, this method will block until at least 1 byte has been read.

If the process has finished and no bytes are available to be read, this method will return 0.

<h4 id="ReadStdout"></h4>

#### <code>Method ReadStdout : [Int](Type-Int) ( buffer:[DataBuffer](Class-brl.databuffer.DataBuffer), offset:[Int](Type-Int), count:[Int](Type-Int) )</code>

Reads bytes from process stdout into **buffer**.

Returns the number of bytes read.

If the process is running and no bytes are available to be read, this method will block until at least 1 byte has been read.

If the process has finished and no bytes are available to be read, this method will return 0.

<h4 id="Start"></h4>

#### <code>Method Start : [Void](Return-type-Void) ( cmd:[String](Class-monkey.lang.String) )</code>

Starts process.

Returns true if process started successfully.

<h4 id="StderrAvail"></h4>

#### <code>Method StderrAvail : [Int](Type-Int) ()</code>

Returns the number of bytes available to be read from process stderr.

<h4 id="StdoutAvail"></h4>

#### <code>Method StdoutAvail : [Int](Type-Int) ()</code>

Returns the number of bytes available to be read from process stdout.

<h4 id="Wait"></h4>

#### <code>Method Wait : [Int](Type-Int) ()</code>

Waits for process to finish and returns process exit code.

<h4 id="WriteStdin"></h4>

#### <code>Method WriteStdin : [Int](Type-Int) ( buffer:[DataBuffer](Class-brl.databuffer.DataBuffer), offset:[Int](Type-Int), count:[Int](Type-Int) )</code>

Writes bytes from **buffer** to process stdin.

## Function Documentation

<h4 id="Execute"></h4>

#### <code>Function Execute : [String](Class-monkey.lang.String) ( cmd:[String](Class-monkey.lang.String) )</code>

Runs a process, waits for it to finish, and returns the process stdout output.
