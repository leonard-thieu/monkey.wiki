## Methods

- <code>[OnBuyProductComplete](#OnBuyProductComplete) : [Void](Return-type-Void) ( result:[Int](Type-Int), product:[Product](Class-brl.monkeystore.Product) )</code>

## Method Documentation

<h4 id="OnBuyProductComplete"></h4>

#### <code>Method OnBuyProductComplete : [Void](Return-type-Void) ( result:[Int](Type-Int), product:[Product](Class-brl.monkeystore.Product) )</code>

Called when a [BuyProductAsync](Class-brl.monkeystore.MonkeyStore#BuyProductAsync) operation completes.

**result** will be one of:

| Result | Description |
| --- | --- |
| -1 | Fatal error |
| 0 | Success |
| 1 | Cancelled by user |
