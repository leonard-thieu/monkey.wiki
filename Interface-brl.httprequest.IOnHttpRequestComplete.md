## Methods

- <code>[OnHttpRequestComplete](#OnHttpRequestComplete) : [Void](Return-type-Void) ( request:[HttpRequest](Class-brl.httprequest.HttpRequest) )</code>

## Method Documentation

<h4 id="OnHttpRequestComplete"></h4>

#### <code>Method OnHttpRequestComplete : [Void](Return-type-Void) ( request:[HttpRequest](Class-brl.httprequest.HttpRequest) )</code>

Called when an http request completes.

If a network error occured, the request status will be -1.

Otherwise, the request status will contain the status code returned by the server.
