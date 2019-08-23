## Methods

- <code>[OnGetOwnedProductsComplete](#OnGetOwnedProductsComplete) : [Void](Return-type-Void) ( result:[Int](Type-Int), products:[Product](Class-brl.monkeystore.Product) )</code>

## Method Documentation

<h3 id="OnGetOwnedProductsComplete">

<code>Method OnGetOwnedProductsComplete : [Void](Return-type-Void) ( result:[Int](Type-Int), products:[Product](Class-brl.monkeystore.Product) )</code>
</h3>

Called when a [MonkeyStore.GetOwnedProductsAsync](#MonkeyStore.GetOwnedProductsAsync) operation completes.

**result** will be one of:

| Result | Description
| -1 | Fatal error
| 0 | Success
| 1 | Cancelled by user
