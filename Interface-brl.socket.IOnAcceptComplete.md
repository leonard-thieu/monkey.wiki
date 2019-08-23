## Methods

- <code>[OnAcceptComplete](#OnAcceptComplete) : [Void](Return-type-Void) ( socket:[Socket](Class-brl.socket.Socket), source:[Socket](Class-brl.socket.Socket) )</code>

## Method Documentation

<h4 id="OnAcceptComplete"></h4>

#### <code>Method OnAcceptComplete : [Void](Return-type-Void) ( socket:[Socket](Class-brl.socket.Socket), source:[Socket](Class-brl.socket.Socket) )</code>

This method is called when an asynchronous socket accept operation completes.

**socket** contains the incoming connection.

If you want to accept another connection, you will need to call [AcceptAsync](Class-brl.socket.Socket#AcceptAsync) again.

#### See also

- [AcceptAsync](Class-brl.socket.Socket#AcceptAsync)
