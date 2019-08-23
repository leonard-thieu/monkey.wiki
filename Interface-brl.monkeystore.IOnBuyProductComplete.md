## Methods

- <code>[OnBuyProductComplete](#OnBuyProductComplete) : [Void](Return-type-Void) ( result:[Int](Type-Int), product:[Product](Class-brl.monkeystore.Product) )</code>

## Method Documentation

<h3 id="OnBuyProductComplete">

<code>Method OnBuyProductComplete : [Void](Return-type-Void) ( result:[Int](Type-Int), product:[Product](Class-brl.monkeystore.Product) )</code>
</h3>

Called when a [MonkeyStore.BuyProductAsync](#MonkeyStore.BuyProductAsync) operation completes.

**result** will be one of:

| Result | Description
| -1 | Fatal error
| 0 | Success
| 1 | Cancelled by user
