## Methods

- <code>[OnReceiveComplete](#OnReceiveComplete) : [Void](Return-type-Void) ( data:[DataBuffer](Class-brl.databuffer.DataBuffer), offset:[Int](Type-Int), count:[Int](Type-Int), source:[Socket](Class-brl.socket.Socket) )</code>

## Method Documentation

<h4 id="OnReceiveComplete"></h4>

#### <code>Method OnReceiveComplete : [Void](Return-type-Void) ( data:[DataBuffer](Class-brl.databuffer.DataBuffer), offset:[Int](Type-Int), count:[Int](Type-Int), source:[Socket](Class-brl.socket.Socket) )</code>

This method is called when an asynchronous socket Receive or ReceiveAll operation completes.

**count** contains the number of bytes received.

#### See also

- [ReceiveAsync](Class-brl.socket.Socket#ReceiveAsync)
- [ReceiveAllAsync](Class-brl.socket.Socket#ReceiveAllAsync)
