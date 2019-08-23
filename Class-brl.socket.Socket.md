## Constructors

- <code>[New](#New) ( protocol:[String](Class-monkey.lang.String) )</code>

## Properties

- <code>[IsBound](#IsBound) : [Bool](Type-Bool) ()</code>
- <code>[IsConnected](#IsConnected) : [Bool](Type-Bool) ()</code>
- <code>[LocalAddress](#LocalAddress) : [SocketAddress](Class-brl.socket.SocketAddress) ()</code>
- <code>[Protocol](#Protocol) : [String](Class-monkey.lang.String) ()</code>
- <code>[RemoteAddress](#RemoteAddress) : [SocketAddress](Class-brl.socket.SocketAddress) ()</code>

## Methods

- <code>[Accept](#Accept) : [Socket](Class-brl.socket.Socket) ()</code>
- <code>[AcceptAsync](#AcceptAsync) : [Void](Return-type-Void) ( onComplete:[IOnAcceptComplete](Interface-brl.socket.IOnAcceptComplete) )</code>
- <code>[Bind](#Bind) : [Bool](Type-Bool) ( host:[String](Class-monkey.lang.String), port:[Int](Type-Int) )</code>
- <code>[BindAsync](#BindAsync) : [Void](Return-type-Void) ( host:[String](Class-monkey.lang.String), port:[Int](Type-Int), onComplete:[IOnBindComplete](Interface-brl.socket.IOnBindComplete) )</code>
- <code>[Connect](#Connect) : [Bool](Type-Bool) ( host:[String](Class-monkey.lang.String), port:[Int](Type-Int) )</code>
- <code>[ConnectAsync](#ConnectAsync) : [Void](Return-type-Void) ( host:[String](Class-monkey.lang.String), port:[Int](Type-Int), onComplete:[IOnConnectComplete](Interface-brl.socket.IOnConnectComplete) )</code>
- <code>[Receive](#Receive) : [Int](Type-Int) ( data:[DataBuffer](Class-brl.databuffer.DataBuffer), offset:[Int](Type-Int), count:[Int](Type-Int) )</code>
- <code>[ReceiveAll](#ReceiveAll) : [Int](Type-Int) ( data:[DataBuffer](Class-brl.databuffer.DataBuffer), offset:[Int](Type-Int), count:[Int](Type-Int) )</code>
- <code>[ReceiveAllAsync](#ReceiveAllAsync) : [Int](Type-Int) ( data:[DataBuffer](Class-brl.databuffer.DataBuffer), offset:[Int](Type-Int), count:[Int](Type-Int), onComplete:[IOnReceiveComplete](Interface-brl.socket.IOnReceiveComplete) )</code>
- <code>[ReceiveAsync](#ReceiveAsync) : [Int](Type-Int) ( data:[DataBuffer](Class-brl.databuffer.DataBuffer), offset:[Int](Type-Int), count:[Int](Type-Int), onComplete:[IOnReceiveComplete](Interface-brl.socket.IOnReceiveComplete) )</code>
- <code>[ReceiveFrom](#ReceiveFrom) : [Int](Type-Int) ( data:[DataBuffer](Class-brl.databuffer.DataBuffer), offset:[Int](Type-Int), count:[Int](Type-Int), address:[SocketAddress](Class-brl.socket.SocketAddress) )</code>
- <code>[ReceiveFromAsync](#ReceiveFromAsync) : [Int](Type-Int) ( data:[DataBuffer](Class-brl.databuffer.DataBuffer), offset:[Int](Type-Int), count:[Int](Type-Int), address:[SocketAddress](Class-brl.socket.SocketAddress), onComplete:[IOnReceiveFromComplete](Interface-brl.socket.IOnReceiveFromComplete) )</code>
- <code>[Send](#Send) : [Int](Type-Int) ( data:[DataBuffer](Class-brl.databuffer.DataBuffer), offset:[Int](Type-Int), count:[Int](Type-Int) )</code>
- <code>[SendAsync](#SendAsync) : [Int](Type-Int) ( data:[DataBuffer](Class-brl.databuffer.DataBuffer), offset:[Int](Type-Int), count:[Int](Type-Int), onComplete:[IOnSendComplete](Interface-brl.socket.IOnSendComplete) )</code>
- <code>[SendTo](#SendTo) : [Int](Type-Int) ( data:[DataBuffer](Class-brl.databuffer.DataBuffer), offset:[Int](Type-Int), count:[Int](Type-Int), address:[SocketAddress](Class-brl.socket.SocketAddress) )</code>
- <code>[SendToAsync](#SendToAsync) : [Int](Type-Int) ( data:[DataBuffer](Class-brl.databuffer.DataBuffer), offset:[Int](Type-Int), count:[Int](Type-Int), address:[SocketAddress](Class-brl.socket.SocketAddress), onComplete:[IOnSendToComplete](Interface-brl.socket.IOnSendToComplete) )</code>

## Constructor Documentation

<h3 id="New">

<code>Method New ( protocol:[String](Class-monkey.lang.String) )</code>
</h3>

Creates a new socket.

The supported protocols are:

| Protocol | Description |
| --- | --- |
| stream | TCP stream |
| server | TCP server |
| datagram | UDP datagram |

## Property Documentation

<h3 id="IsBound">

<code>Method IsBound : [Bool](Type-Bool) ()</code>
</h3>

Returns true if the socket is currently bound to a local address.

#### See also

- [Bind](#Bind)

<h3 id="IsConnected">

<code>Method IsConnected : [Bool](Type-Bool) ()</code>
</h3>

Return true id the socket is currently connected to a remote host.

#### See also

- [Connect](#Connect)

<h3 id="LocalAddress">

<code>Method LocalAddress : [SocketAddress](Class-brl.socket.SocketAddress) ()</code>
</h3>

Returns the local address of the socket.

<h3 id="Protocol">

<code>Method Protocol : [String](Class-monkey.lang.String) ()</code>
</h3>

Returns the socket protocol, either "stream", "server", or "datagram".

<h3 id="RemoteAddress">

<code>Method RemoteAddress : [SocketAddress](Class-brl.socket.SocketAddress) ()</code>
</h3>

Returns the remote address of the socket.

## Method Documentation

<h3 id="Accept">

<code>Method Accept : [Socket](Class-brl.socket.Socket) ()</code>
</h3>

Accepts a new connection from a remote host.

The method will block until a new connection is accepted.

The socket must be a server socket. If the socket has not been bound, it will first be bound to a system generated host address and port number.

#### See also

- [Bind](#Bind)

<h3 id="AcceptAsync">

<code>Method AcceptAsync : [Void](Return-type-Void) ( onComplete:[IOnAcceptComplete](Interface-brl.socket.IOnAcceptComplete) )</code>
</h3>

Accepts a new connection from a remote host asynchronously.

The method returns immediately. Once a new connection is accepted, the [OnAcceptComplete](#OnAcceptComplete) method of the **onComplete** object is called.

The socket must be a server socket.

In order to allow multiple incoming connections, your code should call AcceptAsync again somewhere inside OnAcceptComplete.

<h3 id="Bind">

<code>Method Bind : [Bool](Type-Bool) ( host:[String](Class-monkey.lang.String), port:[Int](Type-Int) )</code>
</h3>

Binds the socket to a local host and port.

If **host** is "", the socket will be bound to a system allocated host address, generally "localhost" or "127.0.0.1".

If **port** is 0, the socket will be bound to a system allocated port number.

Returns true if successful. This method will fail if the socket is already bound to a port, or the binding failed, for example if **port** is already in use.

In the case of server sockets, Bind will cause the server to start listening.

#### See also

- [LocalAddress](#LocalAddress)

<h3 id="BindAsync">

<code>Method BindAsync : [Void](Return-type-Void) ( host:[String](Class-monkey.lang.String), port:[Int](Type-Int), onComplete:[IOnBindComplete](Interface-brl.socket.IOnBindComplete) )</code>
</h3>

Binds the socket to a local host and port asynchronously.

The method returns immediately. Once the bind operation is complete, the [OnBindComplete](#OnBindComplete) method of the **onComplete** object is called.

<h3 id="Connect">

<code>Method Connect : [Bool](Type-Bool) ( host:[String](Class-monkey.lang.String), port:[Int](Type-Int) )</code>
</h3>

Connects the socket to a remote host.

The method will block until the connection completes.

Returns true if the connection was successful.

The socket must be a stream or datagram socket.

#### See also

- [RemoteAddress](#RemoteAddress)

<h3 id="ConnectAsync">

<code>Method ConnectAsync : [Void](Return-type-Void) ( host:[String](Class-monkey.lang.String), port:[Int](Type-Int), onComplete:[IOnConnectComplete](Interface-brl.socket.IOnConnectComplete) )</code>
</h3>

Connects a socket to a remote host asynchronously.

The method returns immediately. Once the connection is complete, the [OnConnectComplete](#OnConnectComplete) method of the **onComplete** object is called.

The socket must be a stream or datagram socket.

<h3 id="Receive">

<code>Method Receive : [Int](Type-Int) ( data:[DataBuffer](Class-brl.databuffer.DataBuffer), offset:[Int](Type-Int), count:[Int](Type-Int) )</code>
</h3>

Receives data from a remote host and returns the number of bytes received.

The method blocks until either at least 1 byte of data has been received or the socket is closed.

The socket must be a connected stream or connected datagram socket.

#### See also

- [Send](#Send)

<h3 id="ReceiveAll">

<code>Method ReceiveAll : [Int](Type-Int) ( data:[DataBuffer](Class-brl.databuffer.DataBuffer), offset:[Int](Type-Int), count:[Int](Type-Int) )</code>
</h3>

Receives data from a remote host and returns the number of bytes received.

The method blocks until either **count** bytes of data have been received or the socket is closed.

The socket must be a connected stream or connected datagram socket.

#### See also

- [Send](#Send)

<h3 id="ReceiveAllAsync">

<code>Method ReceiveAllAsync : [Int](Type-Int) ( data:[DataBuffer](Class-brl.databuffer.DataBuffer), offset:[Int](Type-Int), count:[Int](Type-Int), onComplete:[IOnReceiveComplete](Interface-brl.socket.IOnReceiveComplete) )</code>
</h3>

Receives data from a remote host asynchronously.

The method returns immediately. Once either **count** bytes of data have been received or the socket is closed, the [OnReceiveComplete](#OnReceiveComplete) method of the **onComplete** object is called.

The socket must be a connected stream or connected datagram socket.

Note: Be careful not to modify **data** or **address** while the operation is in progress.

<h3 id="ReceiveAsync">

<code>Method ReceiveAsync : [Int](Type-Int) ( data:[DataBuffer](Class-brl.databuffer.DataBuffer), offset:[Int](Type-Int), count:[Int](Type-Int), onComplete:[IOnReceiveComplete](Interface-brl.socket.IOnReceiveComplete) )</code>
</h3>

Receives data from a remote host asynchronously.

The method returns immediately. Once at least 1 byte of data has been received or the socket is closed, the [OnReceiveComplete](#OnReceiveComplete) method of the **onComplete** object is called.

The socket must be a connected stream or connected datagram socket.

Note: Be careful not to modify **data** or **address** while the operation is in progress.

<h3 id="ReceiveFrom">

<code>Method ReceiveFrom : [Int](Type-Int) ( data:[DataBuffer](Class-brl.databuffer.DataBuffer), offset:[Int](Type-Int), count:[Int](Type-Int), address:[SocketAddress](Class-brl.socket.SocketAddress) )</code>
</h3>

Receives data from a remote host and returns the number of bytes received.

The method blocks until at least 1 byte of data is available or the socket is closed.

The address of the remote host that the data was sent from is written to **address**.

The socket must be an unconnected datagram socket.

<h3 id="ReceiveFromAsync">

<code>Method ReceiveFromAsync : [Int](Type-Int) ( data:[DataBuffer](Class-brl.databuffer.DataBuffer), offset:[Int](Type-Int), count:[Int](Type-Int), address:[SocketAddress](Class-brl.socket.SocketAddress), onComplete:[IOnReceiveFromComplete](Interface-brl.socket.IOnReceiveFromComplete) )</code>
</h3>

Receives data from a remote host asynchronously.

The method returns immediately. Once at least 1 byte of data has been received or the socket is closed, the [OnReceiveFromComplete](#OnReceiveFromComplete) method of the **onComplete** object is called.

The address of the remote host that the data was sent from is written to **address**.

The socket must be an unconnected datagram socket.

Note: Be careful not to modify **data** or **address** while the operation is in progress.

<h3 id="Send">

<code>Method Send : [Int](Type-Int) ( data:[DataBuffer](Class-brl.databuffer.DataBuffer), offset:[Int](Type-Int), count:[Int](Type-Int) )</code>
</h3>

Sends data to a remote host and returns the number of bytes sent.

The method blocks until either all bytes of data have been sent or the socket is closed.

The socket must be a connected stream or connected datagram socket.

#### See also

- [Receive](#Receive)

<h3 id="SendAsync">

<code>Method SendAsync : [Int](Type-Int) ( data:[DataBuffer](Class-brl.databuffer.DataBuffer), offset:[Int](Type-Int), count:[Int](Type-Int), onComplete:[IOnSendComplete](Interface-brl.socket.IOnSendComplete) )</code>
</h3>

Sends data to a remote host asynchronously.

The method returns immediately. Once all bytes of data have bben been sent or the socket is closed, the [OnSendComplete](#OnSendComplete) method of the **onComplete** object is called.

The socket must be a connected stream or connected datagram socket.

Note: Be careful not to modify **data** while the operation is in progress.

<h3 id="SendTo">

<code>Method SendTo : [Int](Type-Int) ( data:[DataBuffer](Class-brl.databuffer.DataBuffer), offset:[Int](Type-Int), count:[Int](Type-Int), address:[SocketAddress](Class-brl.socket.SocketAddress) )</code>
</h3>

Sends data to the remote host specified by **address** and returns the number of bytes sent.

The method blocks until either all bytes have been sent or the socket is closed.

The **address** parameter must contain a valid socket address.

The socket must be an unconnected datagram socket.

#### See also

- [ReceiveFrom](#ReceiveFrom)

<h3 id="SendToAsync">

<code>Method SendToAsync : [Int](Type-Int) ( data:[DataBuffer](Class-brl.databuffer.DataBuffer), offset:[Int](Type-Int), count:[Int](Type-Int), address:[SocketAddress](Class-brl.socket.SocketAddress), onComplete:[IOnSendToComplete](Interface-brl.socket.IOnSendToComplete) )</code>
</h3>

Sends data to the remote host specified by **address** asynchronously.

The method returns immediately. Once all bytes of data have been sent or the socket is closed, the [OnSendToComplete](#OnSendToComplete) method of the **onComplete** object is called.

The **address** parameter must contain a valid socket address.

The socket must be an unconnected datagram socket.

Note: Be careful not to modify **data** or **address** while the operation is in progress.
