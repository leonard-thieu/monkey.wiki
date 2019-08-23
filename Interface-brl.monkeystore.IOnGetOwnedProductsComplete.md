## Methods

- <code>[OnGetOwnedProductsComplete](#OnGetOwnedProductsComplete) : [Void](Return-type-Void) ( result:[Int](Type-Int), products:[Product](Class-brl.monkeystore.Product) )</code>

## Method Documentation

<h4 id="OnGetOwnedProductsComplete"></h4>

#### <code>Method OnGetOwnedProductsComplete : [Void](Return-type-Void) ( result:[Int](Type-Int), products:[Product](Class-brl.monkeystore.Product) )</code>

Called when a [GetOwnedProductsAsync](Class-brl.monkeystore.MonkeyStore#GetOwnedProductsAsync) operation completes.

**result** will be one of:

| Result | Description |
| --- | --- |
| -1 | Fatal error |
| 0 | Success |
| 1 | Cancelled by user |
