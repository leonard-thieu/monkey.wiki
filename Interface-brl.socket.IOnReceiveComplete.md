## Methods

- <code>[OnReceiveComplete](#OnReceiveComplete) : [Void](Return-type-Void) ( data:[DataBuffer](Class-brl.databuffer.DataBuffer), offset:[Int](Type-Int), count:[Int](Type-Int), source:[Socket](Class-brl.socket.Socket) )</code>

## Method Documentation

<h3 id="OnReceiveComplete">

<code>Method OnReceiveComplete : [Void](Return-type-Void) ( data:[DataBuffer](Class-brl.databuffer.DataBuffer), offset:[Int](Type-Int), count:[Int](Type-Int), source:[Socket](Class-brl.socket.Socket) )</code>
</h3>

This method is called when an asynchronous socket Receive or ReceiveAll operation completes.

**count** contains the number of bytes received.

#### See also

- [Socket.ReceiveAsync](#Socket.ReceiveAsync)
- [Socket.ReceiveAllAsync](#Socket.ReceiveAllAsync)
