The httprequest module allows you to perform http requests such as GET and POST.

## Constructors

- <code>[New](#New) ()</code>
- <code>[New](#New(2)) ( requestMethod:[String](Class-monkey.lang.String), url:[String](Class-monkey.lang.String), onComplete:[IOnHttpRequestComplete](Interface-brl.httprequest.IOnHttpRequestComplete) )</code>

## Methods

- <code>[BytesReceived](#BytesReceived) : [Int](Type-Int) ()</code>
- <code>[Open](#Open) : [Void](Return-type-Void) ( requestMethod:[String](Class-monkey.lang.String), url:[String](Class-monkey.lang.String), onComplete:[IOnHttpRequestComplete](Interface-brl.httprequest.IOnHttpRequestComplete) )</code>
- <code>[ResponseText](#ResponseText) : [String](Class-monkey.lang.String) ()</code>
- <code>[Send](#Send) : [Void](Return-type-Void) ()</code>
- <code>[Send](#Send(2)) : [Void](Return-type-Void) ( data:[String](Class-monkey.lang.String), mimeType:[String](Class-monkey.lang.String), encoding:[String](Class-monkey.lang.String) )</code>
- <code>[SetHeader](#SetHeader) : [Void](Return-type-Void) ( name:[String](Class-monkey.lang.String), value:[String](Class-monkey.lang.String) )</code>
- <code>[Status](#Status) : [Int](Type-Int) ()</code>

## Detailed Discussion

The httprequest module allows you to perform http requests such as GET and POST.

```monkey
Import mojo

Import brl.httprequest

Class MyApp Extends App Implements IOnHttpRequestComplete

    Field get_req:HttpRequest,post_req:HttpRequest

    Method OnHttpRequestComplete:Void( req:HttpRequest )

        If req=get_req
            Print "Http GET complete!"
        Else
            Print "Http POST complete!"
        Endif

        Print "Status="+req.Status()
        Print "ResponseText="+req.ResponseText()

    End

    Method OnCreate()

        get_req=New HttpRequest( "GET","http://posttestserver.com",Self )
        get_req.Send

        post_req=New HttpRequest( "POST","http://posttestserver.com/post.php",Self )
        post_req.Send "Hello World!"

        SetUpdateRate 60
    End

    Method OnUpdate()

        If KeyHit( KEY_CLOSE ) Error ""

        UpdateAsyncEvents
    End

    Method OnRender()

        Cls

        DrawText "Http GET bytes received="+get_req.BytesReceived(),0,0
        DrawText "Http POST bytes received="+post_req.BytesReceived(),0,12

    End
End

Function Main()

    New MyApp

End
```

## Constructor Documentation

<h4 id="New"></h4>

#### <code>Method New ()</code>

Creates a new HttpRequest object.

<h4 id="New(2)"></h4>

#### <code>Method New ( requestMethod:[String](Class-monkey.lang.String), url:[String](Class-monkey.lang.String), onComplete:[IOnHttpRequestComplete](Interface-brl.httprequest.IOnHttpRequestComplete) )</code>

Creates a new http request object and opens it.

The **requestMethod** parameter should be GET, HEAD, POST, PUT, DELETE or any http method recognized by the server.

#### See also

- [Open](#Open)

## Method Documentation

<h4 id="BytesReceived"></h4>

#### <code>Method BytesReceived : [Int](Type-Int) ()</code>

Returns the total number of bytes received.

<h4 id="Open"></h4>

#### <code>Method Open : [Void](Return-type-Void) ( requestMethod:[String](Class-monkey.lang.String), url:[String](Class-monkey.lang.String), onComplete:[IOnHttpRequestComplete](Interface-brl.httprequest.IOnHttpRequestComplete) )</code>

Opens an http request.

This effectively 'resets' the internal state of the http request.

The **requestMethod** parameter should be GET, HEAD, POST, PUT, DELETE or any http method recognized by the server.

<h4 id="ResponseText"></h4>

#### <code>Method ResponseText : [String](Class-monkey.lang.String) ()</code>

The response text returned by the server once the request has completed.

<h4 id="Send"></h4>

#### <code>Method Send : [Void](Return-type-Void) ()</code>

Sends an http request.

Once complete, the OnHttpRequestComplete method of the IOnHttpRequestComplete object passed to the construtor will be called.

Your application must continously call [UpdateAsyncEvents](Module-brl.asyncevent#UpdateAsyncEvents) at regular intervals (for example, once per OnUpdate) while an http request operation is in progress.

<h4 id="Send(2)"></h4>

#### <code>Method Send : [Void](Return-type-Void) ( data:[String](Class-monkey.lang.String), mimeType:[String](Class-monkey.lang.String), encoding:[String](Class-monkey.lang.String) )</code>

Sends an http request with data.

Send sets the request's Content-Length header to the encoded length of **data**.

If **mimeType** is not an empty string, Send also sets the request **Content-Type** header.

Once complete, the OnHttpRequestComplete method of the IOnHttpRequestComplete object passed to the construtor will be called.

Your application must continously call [UpdateAsyncEvents](Module-brl.asyncevent#UpdateAsyncEvents) at regular intervals (for example, once per OnUpdate) while an http request operation is in progress for it to complete.

<h4 id="SetHeader"></h4>

#### <code>Method SetHeader : [Void](Return-type-Void) ( name:[String](Class-monkey.lang.String), value:[String](Class-monkey.lang.String) )</code>

Sets an http request header option.

<h4 id="Status"></h4>

#### <code>Method Status : [Int](Type-Int) ()</code>

The status returned by the server once the request has completed.
