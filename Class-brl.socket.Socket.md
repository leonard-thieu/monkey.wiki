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

<h4 id="New"></h4>

#### <code>Method New ( protocol:[String](Class-monkey.lang.String) )</code>

Creates a new socket.

The supported protocols are:

| Protocol | Description |
| --- | --- |
| stream | TCP stream |
| server | TCP server |
| datagram | UDP datagram |

## Property Documentation

<h4 id="IsBound"></h4>

#### <code>Method IsBound : [Bool](Type-Bool) ()</code>

Returns true if the socket is currently bound to a local address.

#### See also

- [Bind](#Bind)

<h4 id="IsConnected"></h4>

#### <code>Method IsConnected : [Bool](Type-Bool) ()</code>

Return true id the socket is currently connected to a remote host.

#### See also

- [Connect](#Connect)

<h4 id="LocalAddress"></h4>

#### <code>Method LocalAddress : [SocketAddress](Class-brl.socket.SocketAddress) ()</code>

Returns the local address of the socket.

<h4 id="Protocol"></h4>

#### <code>Method Protocol : [String](Class-monkey.lang.String) ()</code>

Returns the socket protocol, either "stream", "server", or "datagram".

<h4 id="RemoteAddress"></h4>

#### <code>Method RemoteAddress : [SocketAddress](Class-brl.socket.SocketAddress) ()</code>

Returns the remote address of the socket.

## Method Documentation

<h4 id="Accept"></h4>

#### <code>Method Accept : [Socket](Class-brl.socket.Socket) ()</code>

Accepts a new connection from a remote host.

The method will block until a new connection is accepted.

The socket must be a server socket. If the socket has not been bound, it will first be bound to a system generated host address and port number.

#### See also

- [Bind](#Bind)

<h4 id="AcceptAsync"></h4>

#### <code>Method AcceptAsync : [Void](Return-type-Void) ( onComplete:[IOnAcceptComplete](Interface-brl.socket.IOnAcceptComplete) )</code>

Accepts a new connection from a remote host asynchronously.

The method returns immediately. Once a new connection is accepted, the [OnAcceptComplete](Interface-brl.socket.IOnAcceptComplete#OnAcceptComplete) method of the **onComplete** object is called.

The socket must be a server socket.

In order to allow multiple incoming connections, your code should call AcceptAsync again somewhere inside OnAcceptComplete.

<h4 id="Bind"></h4>

#### <code>Method Bind : [Bool](Type-Bool) ( host:[String](Class-monkey.lang.String), port:[Int](Type-Int) )</code>

Binds the socket to a local host and port.

If **host** is "", the socket will be bound to a system allocated host address, generally "localhost" or "127.0.0.1".

If **port** is 0, the socket will be bound to a system allocated port number.

Returns true if successful. This method will fail if the socket is already bound to a port, or the binding failed, for example if **port** is already in use.

In the case of server sockets, Bind will cause the server to start listening.

#### See also

- [LocalAddress](#LocalAddress)

<h4 id="BindAsync"></h4>

#### <code>Method BindAsync : [Void](Return-type-Void) ( host:[String](Class-monkey.lang.String), port:[Int](Type-Int), onComplete:[IOnBindComplete](Interface-brl.socket.IOnBindComplete) )</code>

Binds the socket to a local host and port asynchronously.

The method returns immediately. Once the bind operation is complete, the [OnBindComplete](Interface-brl.socket.IOnBindComplete#OnBindComplete) method of the **onComplete** object is called.

<h4 id="Connect"></h4>

#### <code>Method Connect : [Bool](Type-Bool) ( host:[String](Class-monkey.lang.String), port:[Int](Type-Int) )</code>

Connects the socket to a remote host.

The method will block until the connection completes.

Returns true if the connection was successful.

The socket must be a stream or datagram socket.

#### See also

- [RemoteAddress](#RemoteAddress)

<h4 id="ConnectAsync"></h4>

#### <code>Method ConnectAsync : [Void](Return-type-Void) ( host:[String](Class-monkey.lang.String), port:[Int](Type-Int), onComplete:[IOnConnectComplete](Interface-brl.socket.IOnConnectComplete) )</code>

Connects a socket to a remote host asynchronously.

The method returns immediately. Once the connection is complete, the [OnConnectComplete](Interface-brl.socket.IOnConnectComplete#OnConnectComplete) method of the **onComplete** object is called.

The socket must be a stream or datagram socket.

<h4 id="Receive"></h4>

#### <code>Method Receive : [Int](Type-Int) ( data:[DataBuffer](Class-brl.databuffer.DataBuffer), offset:[Int](Type-Int), count:[Int](Type-Int) )</code>

Receives data from a remote host and returns the number of bytes received.

The method blocks until either at least 1 byte of data has been received or the socket is closed.

The socket must be a connected stream or connected datagram socket.

#### See also

- [Send](#Send)

<h4 id="ReceiveAll"></h4>

#### <code>Method ReceiveAll : [Int](Type-Int) ( data:[DataBuffer](Class-brl.databuffer.DataBuffer), offset:[Int](Type-Int), count:[Int](Type-Int) )</code>

Receives data from a remote host and returns the number of bytes received.

The method blocks until either **count** bytes of data have been received or the socket is closed.

The socket must be a connected stream or connected datagram socket.

#### See also

- [Send](#Send)

<h4 id="ReceiveAllAsync"></h4>

#### <code>Method ReceiveAllAsync : [Int](Type-Int) ( data:[DataBuffer](Class-brl.databuffer.DataBuffer), offset:[Int](Type-Int), count:[Int](Type-Int), onComplete:[IOnReceiveComplete](Interface-brl.socket.IOnReceiveComplete) )</code>

Receives data from a remote host asynchronously.

The method returns immediately. Once either **count** bytes of data have been received or the socket is closed, the [OnReceiveComplete](Interface-brl.socket.IOnReceiveComplete#OnReceiveComplete) method of the **onComplete** object is called.

The socket must be a connected stream or connected datagram socket.

Note: Be careful not to modify **data** or **address** while the operation is in progress.

<h4 id="ReceiveAsync"></h4>

#### <code>Method ReceiveAsync : [Int](Type-Int) ( data:[DataBuffer](Class-brl.databuffer.DataBuffer), offset:[Int](Type-Int), count:[Int](Type-Int), onComplete:[IOnReceiveComplete](Interface-brl.socket.IOnReceiveComplete) )</code>

Receives data from a remote host asynchronously.

The method returns immediately. Once at least 1 byte of data has been received or the socket is closed, the [OnReceiveComplete](Interface-brl.socket.IOnReceiveComplete#OnReceiveComplete) method of the **onComplete** object is called.

The socket must be a connected stream or connected datagram socket.

Note: Be careful not to modify **data** or **address** while the operation is in progress.

<h4 id="ReceiveFrom"></h4>

#### <code>Method ReceiveFrom : [Int](Type-Int) ( data:[DataBuffer](Class-brl.databuffer.DataBuffer), offset:[Int](Type-Int), count:[Int](Type-Int), address:[SocketAddress](Class-brl.socket.SocketAddress) )</code>

Receives data from a remote host and returns the number of bytes received.

The method blocks until at least 1 byte of data is available or the socket is closed.

The address of the remote host that the data was sent from is written to **address**.

The socket must be an unconnected datagram socket.

<h4 id="ReceiveFromAsync"></h4>

#### <code>Method ReceiveFromAsync : [Int](Type-Int) ( data:[DataBuffer](Class-brl.databuffer.DataBuffer), offset:[Int](Type-Int), count:[Int](Type-Int), address:[SocketAddress](Class-brl.socket.SocketAddress), onComplete:[IOnReceiveFromComplete](Interface-brl.socket.IOnReceiveFromComplete) )</code>

Receives data from a remote host asynchronously.

The method returns immediately. Once at least 1 byte of data has been received or the socket is closed, the [OnReceiveFromComplete](Interface-brl.socket.IOnReceiveFromComplete#OnReceiveFromComplete) method of the **onComplete** object is called.

The address of the remote host that the data was sent from is written to **address**.

The socket must be an unconnected datagram socket.

Note: Be careful not to modify **data** or **address** while the operation is in progress.

<h4 id="Send"></h4>

#### <code>Method Send : [Int](Type-Int) ( data:[DataBuffer](Class-brl.databuffer.DataBuffer), offset:[Int](Type-Int), count:[Int](Type-Int) )</code>

Sends data to a remote host and returns the number of bytes sent.

The method blocks until either all bytes of data have been sent or the socket is closed.

The socket must be a connected stream or connected datagram socket.

#### See also

- [Receive](#Receive)

<h4 id="SendAsync"></h4>

#### <code>Method SendAsync : [Int](Type-Int) ( data:[DataBuffer](Class-brl.databuffer.DataBuffer), offset:[Int](Type-Int), count:[Int](Type-Int), onComplete:[IOnSendComplete](Interface-brl.socket.IOnSendComplete) )</code>

Sends data to a remote host asynchronously.

The method returns immediately. Once all bytes of data have bben been sent or the socket is closed, the [OnSendComplete](Interface-brl.socket.IOnSendComplete#OnSendComplete) method of the **onComplete** object is called.

The socket must be a connected stream or connected datagram socket.

Note: Be careful not to modify **data** while the operation is in progress.

<h4 id="SendTo"></h4>

#### <code>Method SendTo : [Int](Type-Int) ( data:[DataBuffer](Class-brl.databuffer.DataBuffer), offset:[Int](Type-Int), count:[Int](Type-Int), address:[SocketAddress](Class-brl.socket.SocketAddress) )</code>

Sends data to the remote host specified by **address** and returns the number of bytes sent.

The method blocks until either all bytes have been sent or the socket is closed.

The **address** parameter must contain a valid socket address.

The socket must be an unconnected datagram socket.

#### See also

- [ReceiveFrom](#ReceiveFrom)

<h4 id="SendToAsync"></h4>

#### <code>Method SendToAsync : [Int](Type-Int) ( data:[DataBuffer](Class-brl.databuffer.DataBuffer), offset:[Int](Type-Int), count:[Int](Type-Int), address:[SocketAddress](Class-brl.socket.SocketAddress), onComplete:[IOnSendToComplete](Interface-brl.socket.IOnSendToComplete) )</code>

Sends data to the remote host specified by **address** asynchronously.

The method returns immediately. Once all bytes of data have been sent or the socket is closed, the [OnSendToComplete](Interface-brl.socket.IOnSendToComplete#OnSendToComplete) method of the **onComplete** object is called.

The **address** parameter must contain a valid socket address.

The socket must be an unconnected datagram socket.

Note: Be careful not to modify **data** or **address** while the operation is in progress.
