The asyncevent module provides core functionality for handling asynchronous (async) events.

## Interfaces

- <code>[IAsyncEventSource](Interface-brl.asyncevent.IAsyncEventSource)</code>

## Functions

- <code>[AddAsyncEventSource](#AddAsyncEventSource) : [Void](Return-type-Void) ( source:[IAsyncEventSource](Interface-brl.asyncevent.IAsyncEventSource) )</code>
- <code>[RemoveAsyncEventSource](#RemoveAsyncEventSource) : [Void](Return-type-Void) ( source:[IAsyncEventSource](Interface-brl.asyncevent.IAsyncEventSource) )</code>
- <code>[UpdateAsyncEvents](#UpdateAsyncEvents) : [Void](Return-type-Void) ()</code>

## Detailed Discussion

The asyncevent module provides core functionality for handling asynchronous (async) events.

An async event occurs when an async operation completes or changes state. Async operations are operations that execute 'in the background' while your app is running, typically on another thread, and include network data transfers and network connections.

When an async event occurs, your program is notified by means of a method call to an event handler object you  provided when the async operation was started. Such event handler objects must implement the correct interface method for the operation being performed. For example, when you start an async socket receive [ReceiveAsync](#Modules/brl.socket/Socket#ReceiveAsync) operation, you must provide an object with a method that implements the [IOnReceiveComplete](#IOnReceiveComplete) interface method. This is the method that will be called when the async receive completes.

In order for async events to occur, the global [UpdateAsyncEvents](#UpdateAsyncEvents) function must be called at regular intervals - once per OnUpdate is generally enough. This is when your event handler methods will actually be called.

Internally, the [UpdateAsyncEvents](#UpdateAsyncEvents) function simply calls the UpdateAsyncEvents interface method for each object contained in a global queue. You can add and remove your own objects to and from this queue with the [AddAsyncEventSource](#AddAsyncEventSource) and [RemoveAsyncEventSource](#RemoveAsyncEventSource) functions. Objects in this queue must implement the [IAsyncEventSource](#IAsyncEventSource) interface.

## Function Documentation

<h3 id="AddAsyncEventSource">

<code>Function AddAsyncEventSource : [Void](Return-type-Void) ( source:[IAsyncEventSource](Interface-brl.asyncevent.IAsyncEventSource) )</code>
</h3>

Adds **source** to the global list of event sources to be processed by [UpdateAsyncEvents](#UpdateAsyncEvents).

<h3 id="RemoveAsyncEventSource">

<code>Function RemoveAsyncEventSource : [Void](Return-type-Void) ( source:[IAsyncEventSource](Interface-brl.asyncevent.IAsyncEventSource) )</code>
</h3>

Removes **source** from the global list of event sources to be processed by [UpdateAsyncEvents](#UpdateAsyncEvents).

<h3 id="UpdateAsyncEvents">

<code>Function UpdateAsyncEvents : [Void](Return-type-Void) ()</code>
</h3>

Calls the [UpdateAsyncEvents](#IAsyncEventSource.UpdateAsyncEvents) method for each event source contained in the global list of event sources.

You must call this function repeatedly (for example, at the start of OnUpdate) for the various OnComplete handlers to continue to execute.
