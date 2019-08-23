## Methods

- <code>[OnSendComplete](#OnSendComplete) : [Void](Return-type-Void) ( data:[DataBuffer](Class-brl.databuffer.DataBuffer), offset:[Int](Type-Int), count:[Int](Type-Int), source:[Socket](Class-brl.socket.Socket) )</code>

## Method Documentation

<h4 id="OnSendComplete"></h4>

#### <code>Method OnSendComplete : [Void](Return-type-Void) ( data:[DataBuffer](Class-brl.databuffer.DataBuffer), offset:[Int](Type-Int), count:[Int](Type-Int), source:[Socket](Class-brl.socket.Socket) )</code>

This method is called when an asynchronous socket Send operation completes.

**counts** contains the number of bytes sent, and will either be the same as the number of bytes requested by SendAsync, or 0 if not all bytes could be sent.

#### See also

- [SendAsync](Class-brl.socket.Socket#SendAsync)
