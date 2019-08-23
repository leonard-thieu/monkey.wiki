The MonkeyStore and [Product](Class-brl.monkeystore.Product) classes allow apps to perform 'in app purchases' (IAP) on the ios, android and winrt(windows8.1) targets.

## Methods

- <code>[AddProducts](#AddProducts) : [Void](Return-type-Void) ( ids:[String](Class-monkey.lang.String), type:[Int](Type-Int) )</code>
- <code>[BuyProductAsync](#BuyProductAsync) : [Void](Return-type-Void) ( product:[Product](Class-brl.monkeystore.Product), onComplete:[IOnBuyProductComplete](Interface-brl.monkeystore.IOnBuyProductComplete) )</code>
- <code>[GetOwnedProductsAsync](#GetOwnedProductsAsync) : [Void](Return-type-Void) ( onComplete:[IOnGetOwnedProductsComplete](Interface-brl.monkeystore.IOnGetOwnedProductsComplete) )</code>
- <code>[GetProduct](#GetProduct) : [Product](Class-brl.monkeystore.Product) ( id:[String](Class-monkey.lang.String) )</code>
- <code>[GetProducts](#GetProducts) : Product[] ()</code>
- <code>[GetProducts](#GetProducts(2)) : Product[] ( type:[Int](Type-Int) )</code>
- <code>[OpenStoreAsync](#OpenStoreAsync) : [Void](Return-type-Void) ( onComplete:[IOnOpenStoreComplete](Interface-brl.monkeystore.IOnOpenStoreComplete) )</code>

## Detailed Discussion

The MonkeyStore and [Product](Class-brl.monkeystore.Product) classes allow apps to perform 'in app purchases' (IAP) on the ios, android and winrt(windows8.1) targets.

MonkeyStore only currently supports consumable and non-consumables products. Subscriptions and downloadable content are not supported.

The general process for using MonkeyStore in your apps is:

- Create a new MonkeyStore object inside your App's OnCreate method.
- Add products to the store using [AddProducts](#AddProducts).
- Open the store using [OpenStoreAsync](#OpenStoreAsync).
- Once the store is sucessfully open, buy products using [BuyProductAsync](#BuyProductAsync).
- You can also enquire about products once the store is open using [GetProduct](#GetProduct) or [GetProducts](#GetProducts).

Notes:

- It is up to your app to keep track of purchased products, for example, in a file stored in monkey://internal/.
- If your app uses non-consumables, it can use [GetOwnedProductsAsync](#GetOwnedProductsAsync) to retreive a list of previously purchased non-consumables. This is for situations where the user may have reinstalled the app, or installed it on a different device. Note that on iOS, [GetOwnedProductsAsync](#GetOwnedProductsAsync) will cause an app store 'login' dialog to appear so it should only be used in response to a user interaction (eg: via clicking on a 'Restore Purchases' button).
- iOS apps that use non-consumables must provide a 'Restore Purchases' button or equivalent that restores previously purchased non-consumables, or they will fail app store requirements.

For more information on setting up your app for IAP, see [The Android target](The-Android-target), [The iOS target](The-iOS-target) and [The WinRT target](The-WinRT-target) pages in the target SDKS reference.

There's a bananas/mak/iaptest demo in the release, but it wont work 'as-is' - you'll need to add a keystore file for android; change the BundleID for ios; change the Product ID for winrt, and change the CONSUMABLES and NON_CONSUMABLES arrays to match your product ids.

## Method Documentation

<h4 id="AddProducts"></h4>

#### <code>Method AddProducts : [Void](Return-type-Void) ( ids:[String](Class-monkey.lang.String), type:[Int](Type-Int) )</code>

Adds multiple new products to the store.

Each element of **ids** is the Android or iOS 'product id' of the product to add.

**type** is the product type - consumable or non-consumable.

On iOS, you must ensure that **type** matches the product type selected in iTunes Connect, otherwise the results will be unpredictable!

On Android, the product type selected in the GooglePlay Developer Console must be 'managed' (MonkeyStore emulates consumable products on Android).

This method may only be called before [OpenStoreAsync](#OpenStoreAsync).

**type** must be one of:

| Type | Description |
| --- | --- |
| 1 | Consumable product |
| 2 | Non-consumable product |

<h4 id="BuyProductAsync"></h4>

#### <code>Method BuyProductAsync : [Void](Return-type-Void) ( product:[Product](Class-brl.monkeystore.Product), onComplete:[IOnBuyProductComplete](Interface-brl.monkeystore.IOnBuyProductComplete) )</code>

Starts an async operation to buy a product.

When the operation completes, the OnBuyProductComplete method of the **onComplete** object is called.

Note that it is possible to buy the same non-consumable product multiple times, although the user will only be charged for the first purchase. It is up to your app to keep track of purchases and ensure the user is not presented with the option of repurchasing a non-consumable product.

This method may only be called after [OpenStoreAsync](#OpenStoreAsync) successfully completes.

<h4 id="GetOwnedProductsAsync"></h4>

#### <code>Method GetOwnedProductsAsync : [Void](Return-type-Void) ( onComplete:[IOnGetOwnedProductsComplete](Interface-brl.monkeystore.IOnGetOwnedProductsComplete) )</code>

Starts an async operation to get an array of all non-consumable products owned by the user.

When the operation completes, the OnGetOwnedProductsComplete method of the **onComplete** object is called.

This method may only be called after [OpenStoreAsync](#OpenStoreAsync) successfully completes.

On iOS, this method may cause an app store 'login' dialog to appear.

<h4 id="GetProduct"></h4>

#### <code>Method GetProduct : [Product](Class-brl.monkeystore.Product) ( id:[String](Class-monkey.lang.String) )</code>

Gets the product corresponding to **id**, the iTunes connect or GooglePlay product identifier.

This method may only be called after [OpenStoreAsync](#OpenStoreAsync) successfully completes.

<h4 id="GetProducts"></h4>

#### <code>Method GetProducts : Product[] ()</code>

Gets all products.

This method may only be called after [OpenStoreAsync](#OpenStoreAsync) successfully completes.

<h4 id="GetProducts(2)"></h4>

#### <code>Method GetProducts : Product[] ( type:[Int](Type-Int) )</code>

Gets all products of the given type.

This method may only be called after [OpenStoreAsync](#OpenStoreAsync) successfully completes.

**type** must be one of:

| Type | Description |
| --- | --- |
| 1 | Consumable product |
| 2 | Non-consumable product |

<h4 id="OpenStoreAsync"></h4>

#### <code>Method OpenStoreAsync : [Void](Return-type-Void) ( onComplete:[IOnOpenStoreComplete](Interface-brl.monkeystore.IOnOpenStoreComplete) )</code>

Starts an async operation to open the store.

When the operation completes, the OnOpenStoreComplete method of the **onComplete** object is called.
