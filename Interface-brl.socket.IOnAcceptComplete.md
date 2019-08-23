## Methods

- <code>[OnAcceptComplete](#OnAcceptComplete) : [Void](Return-type-Void) ( socket:[Socket](Class-brl.socket.Socket), source:[Socket](Class-brl.socket.Socket) )</code>

## Method Documentation

<h3 id="OnAcceptComplete">

<code>Method OnAcceptComplete : [Void](Return-type-Void) ( socket:[Socket](Class-brl.socket.Socket), source:[Socket](Class-brl.socket.Socket) )</code>
</h3>

This method is called when an asynchronous socket accept operation completes.

**socket** contains the incoming connection.

If you want to accept another connection, you will need to call [Socket.AcceptAsync](#Socket.AcceptAsync) again.

#### See also

- [Socket.AcceptAsync](#Socket.AcceptAsync)
