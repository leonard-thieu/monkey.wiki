## Methods

- <code>[OnSendToComplete](#OnSendToComplete) : [Void](Return-type-Void) ( data:[DataBuffer](Class-brl.databuffer.DataBuffer), offset:[Int](Type-Int), count:[Int](Type-Int), address:[SocketAddress](Class-brl.socket.SocketAddress), source:[Socket](Class-brl.socket.Socket) )</code>

## Method Documentation

<h4 id="OnSendToComplete"></h4>

#### <code>Method OnSendToComplete : [Void](Return-type-Void) ( data:[DataBuffer](Class-brl.databuffer.DataBuffer), offset:[Int](Type-Int), count:[Int](Type-Int), address:[SocketAddress](Class-brl.socket.SocketAddress), source:[Socket](Class-brl.socket.Socket) )</code>

This method is called when an asynchronous socket SendTo operation completes.

**counts** contains the number of bytes sent.

#### See also

- [SendToAsync](Class-brl.socket.Socket#SendToAsync)
