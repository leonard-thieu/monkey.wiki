The Mojo async loaders module provides functions and interfaces for loading images and sounds asynchronously.

## Imports

- <code>[brl.asyncevent](Module-brl.asyncevent)</code>

## Interfaces

- <code>[IOnLoadImageComplete](Interface-mojo.asyncloaders.IOnLoadImageComplete)</code>
- <code>[IOnLoadSoundComplete](Interface-mojo.asyncloaders.IOnLoadSoundComplete)</code>

## Functions

- <code>[LoadImageAsync](#LoadImageAsync) : [Void](Return-type-Void) ( path:[String](Class-monkey.lang.String), frames:[Int](Type-Int), flags:[Int](Type-Int), onComplete:[IOnLoadImageComplete](Interface-mojo.asyncloaders.IOnLoadImageComplete) )</code>
- <code>[LoadSoundAsync](#LoadSoundAsync) : [Void](Return-type-Void) ( path:[String](Class-monkey.lang.String), onComplete:[IOnLoadSoundComplete](Interface-mojo.asyncloaders.IOnLoadSoundComplete) )</code>

## Detailed Discussion

The Mojo async loaders module provides functions and interfaces for loading images and sounds asynchronously.

## Function Documentation

<h4 id="LoadImageAsync"></h4>

#### <code>Function LoadImageAsync : [Void](Return-type-Void) ( path:[String](Class-monkey.lang.String), frames:[Int](Type-Int), flags:[Int](Type-Int), onComplete:[IOnLoadImageComplete](Interface-mojo.asyncloaders.IOnLoadImageComplete) )</code>

Begins loading an image asynchronously.

Once the image has loaded, the [OnLoadImageComplete](Interface-mojo.asyncloaders.IOnLoadImageComplete#OnLoadImageComplete) method of the specified **onComplete** object will be invoked.

Note: When using asynchronous features, your app must continually call the [UpdateAsyncEvents](Module-brl.asyncevent#UpdateAsyncEvents) function to process async events. This can be done be calling UpdateAsyncEvents once per OnUpdate.

<h4 id="LoadSoundAsync"></h4>

#### <code>Function LoadSoundAsync : [Void](Return-type-Void) ( path:[String](Class-monkey.lang.String), onComplete:[IOnLoadSoundComplete](Interface-mojo.asyncloaders.IOnLoadSoundComplete) )</code>

Begins loading a sound asynchronously.

Once the sound has loaded, the [OnLoadSoundComplete](Interface-mojo.asyncloaders.IOnLoadSoundComplete#OnLoadSoundComplete) method of the **onComplete** object will be invoked.

Note: When using asynchronous features, your app must continually call the [UpdateAsyncEvents](Module-brl.asyncevent#UpdateAsyncEvents) function to process async events. This can be done be calling UpdateAsyncEvents once per OnUpdate.
