A tcp stream represents a synchronous tcp connection to a host on the internet.

## Extends

- <code>Stream</code>

## Constructors

- <code>[New](#New) ()</code>
- <code>[New](#New(2)) ( socket:[Socket](Class-brl.socket.Socket) )</code>

## Methods

- <code>[Connect](#Connect) : [Bool](Type-Bool) ( host:[String](Class-monkey.lang.String), port:[Int](Type-Int) )</code>

## Detailed Discussion

A tcp stream represents a synchronous tcp connection to a host on the internet.

*IMPORTANT! Performing synchronous tcp I/O may cause your app to be rejected by some publishers, as it may result in your app 'blocking' during execution as it waits for incoming data. To prevent this, use a plain [Socket](Class-brl.socket.Socket) to perform asynchronous I/O instead. It is strongly recommended that synchronous tcp streams are only used with the stdcpp target.*

After creating a tcp stream, you should use the [Connect](#Connect) method to make a connection to a remote host.

Once connected, you can read and write the stream using any of the [Stream](Class-brl.stream.Stream) methods.

Tcp streams are only currently supported on the android, ios, win8, glfw and stdcpp targets.

```monkey
#If TARGET<>"glfw" And TARGET<>"android" And TARGET<>"ios" And TARGET<>"stdcpp"
#Error "Invalid target!"
#Endif

Import brl.tcpstream

Function Main()

    Local stream:=New TcpStream

    If Not stream.Connect( "www.monkeycoder.co.nz",80 )
        Print "Failed to connect!"
        Return
    Endif

    Print "Connected!"

    stream.WriteLine "GET / HTTP/1.0"
    stream.WriteLine "Host: www.monkeycoder.co.nz"
    stream.WriteLine ""

    While Not stream.Eof()
        Local line:=stream.ReadLine()
        Print line
    Wend

    stream.Close

    Print "BYE!!!!"

End
```
## Constructor Documentation

<h4 id="New"></h4>

#### <code>Method New ()</code>

Creates a new unconnected tcp stream.

<h4 id="New(2)"></h4>

#### <code>Method New ( socket:[Socket](Class-brl.socket.Socket) )</code>

Creates a new tcp stream from an existing socket. The socket must be a stream type socket.

## Method Documentation

<h4 id="Connect"></h4>

#### <code>Method Connect : [Bool](Type-Bool) ( host:[String](Class-monkey.lang.String), port:[Int](Type-Int) )</code>

Attempts to connect to the specified host and returns true if successful.

Once connected, you can use stream read/write commands to communicate with the host.
