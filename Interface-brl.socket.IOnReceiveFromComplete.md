## Methods

- <code>[OnReceiveFromComplete](#OnReceiveFromComplete) : [Void](Return-type-Void) ( data:[DataBuffer](Class-brl.databuffer.DataBuffer), offset:[Int](Type-Int), count:[Int](Type-Int), address:[SocketAddress](Class-brl.socket.SocketAddress), source:[Socket](Class-brl.socket.Socket) )</code>

## Method Documentation

<h4 id="OnReceiveFromComplete"></h4>

#### <code>Method OnReceiveFromComplete : [Void](Return-type-Void) ( data:[DataBuffer](Class-brl.databuffer.DataBuffer), offset:[Int](Type-Int), count:[Int](Type-Int), address:[SocketAddress](Class-brl.socket.SocketAddress), source:[Socket](Class-brl.socket.Socket) )</code>

This method is called when an asynchronous socket ReceiveFrom operation completes.

**count** contains the number of bytes received.

#### See also

- [ReceiveFromAsync](Class-brl.socket.Socket#ReceiveFromAsync)
