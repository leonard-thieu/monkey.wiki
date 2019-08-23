## Methods

- <code>[OnOpenStoreComplete](#OnOpenStoreComplete) : [Void](Return-type-Void) ( result:[Int](Type-Int), interrupted:[Product](Class-brl.monkeystore.Product) )</code>

## Method Documentation

<h4 id="OnOpenStoreComplete"></h4>

#### <code>Method OnOpenStoreComplete : [Void](Return-type-Void) ( result:[Int](Type-Int), interrupted:[Product](Class-brl.monkeystore.Product) )</code>

Called when the store has finished opening.

**result** can be one of:

| Result | Description |
| --- | --- |
| -1 | Fatal error |
| 0 | Success |

**interrupted** is an array of interrupted consumable purchases.

These are consumable purchases that were successfully made the last time your app was run, but that your app was not informed of for some reason. For example, the user may have completed the purchase, but then switched to another app before your app had a chance to process the purchase.

Your app should handle the products in **interrupted** as if they had just been successfully bought, ie: the same way you would handle them in OnBuyProductComplete.
