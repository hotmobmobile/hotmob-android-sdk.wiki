## Interstitial
### Create an Interstitial
To create an Interstitial instance for Interstitial control:
```java
// Kotlin
val interstitial = HotmobInterstitial("IDENTIFIER", "ADCODE")

// Java
HotmobInterstitial interstitial = new HotmobInterstitial("IDENTIFIER", "ADCODE");
```
It is required to set a unique identifier for all Interstitial for better control of each instance.
You can change the ad code of the interstitial anytime before calling an ad request.

### Load an Interstitial
Call `loadAd(context)` to load an Interstitial:
```java
// Kotlin
interstitial.loadAd(context);

// Java
interstitial.loadAd(context);
```
Hotmob Interstitial will show automatically after successful ad request.
The same Interstitial cannot be loaded again before it is closed by user.

> If you want to use Hotmob SDK auto-reload function for resume Interstitial, please read section [**Auto Reload**](https://github.com/hotmobmobile/hotmob-android-sdk/wiki/Ad-Reloading-v5#auto-reload).

## Banner
### Create a Banner
Add `HotmobBanner` in your view:
```xml
<com.hotmob.sdk.ad.HotmobBanner
        android:id="@+id/IDENTIFIER"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        app:adcode="AC_CODE"/>
```
Or create an Banner instance by code:
```java
// Kotlin
val banner = HotmobBanner(context)
banner.identifier = "IDENTIFIER"
banner.adCode = "ADCODE"
banner.layoutParams = ViewGroup.LayoutParams(
    ViewGroup.LayoutParams.MATCH_PARENT,    // set width here
    ViewGroup.LayoutParams.WRAP_CONTENT
)
// Add the Banner view to the Layout holding it
banner.bindToView(bannerContainer)

// Java
HotmobBanner banner = new HotmobBanner(getContext());
banner.setIdentifier("IDENTIFIER");
banner.setAdCode("ADCODE");
banner.setLayoutParams(new FrameLayout.LayoutParams(
        ViewGroup.LayoutParams.MATCH_PARENT,    // set width here
        ViewGroup.LayoutParams.WRAP_CONTENT
));
// Add the Banner view to the Layout holding it
banner.bindToView(bannerContainer);
```
It is required to set a unique identifier for all Banner for better control of each instance.
You can change the ad code of the Banner anytime before calling an ad request.

### Load a Banner
Call `loadAd()` to load a Banner:
```java
// Kotlin
banner.loadAd();

// Java
banner.loadAd();
```
Hotmob Banner will show automatically after successful ad request.

> If you want to use Hotmob SDK auto-reload function for Banner reload, please read section [**Auto Reload**](https://github.com/hotmobmobile/hotmob-android-sdk/wiki/Ad-Reloading-v5#auto-reload).

### Hide a Banner
The same Banner cannot be loaded again before it is hidden. Also, a Banner should hide
Call `hide()` to hide a Banner:
```java
banner.hide();
```

### Destroy a Banner
A Banner should be destroyed together with the view holding it. Call `destory()` to destroy a Banner:
```java
banner.destroy();
```

### Banner in Scrollable View
A Hotmob Video Banner is required to be able to pause automatically when it is scrolled out of view. If your Banner space accepts video ad, you should call `.shouldAutoPause()` in Banner.Builder
```java
videoBanner = new Banner.Builder(getContext())
                .setIdentifier("ScrollViewVideo")
                .shouldAutoPause()
                .build();
```

You can set the scrollable view holding the Banner to increase the accuracy of auto-pause feature calculation. This function can be called anytime after Banner creation.
```java
videoBanner.setScrollableHolder(recyclerView);
```

Otherwise, Hotmob SDK can only calculate Banner position relative to Android's content view.

#### ListView / RecycleView
It is recommended that the Banner should be created and call `loadAd()` outside the list adapter as a Banner should only be called once for the whole list life no matter how the views are being recycled. The adapter should only controls the binding of the AdView so that the Banner will not be refreshed when the list child is recycled.
##### Examples:
* [ListView](https://github.com/hotmobmobile/hotmob-android-sdk/tree/5.0.0-beta/AndroidStudio/HotmobAndroidSDKExample/HotmobAndroidSDKExample/src/main/java/com/hotmob/android/example/scrollableview/listview)
* [RecycleView](https://github.com/hotmobmobile/hotmob-android-sdk/tree/5.0.0-beta/AndroidStudio/HotmobAndroidSDKExample/HotmobAndroidSDKExample/src/main/java/com/hotmob/android/example/scrollableview/recycleview)

## Ad Event Listener
Both **Interstitial** and **Banner** has a bunch of events that can be listened to.

|Event               |Description|
|--------------------|-----------|
|START_LOADING       |Ad starts loading.|
|LOADED              |Ad is loaded and is ready to show.|
|LOAD_FAILED         |Ad fails to load and will not show.|
|LOAD_TIMEOUT        |Ad request has timeout and will not show.|
|NO_AD               |Ad request returns no ad and will not show.|
|SHOW                |Ad is showing on screen.|
|HIDE                |Ad is hidden or closed by user.|
|CLICK               |Ad is clicked by user.|
|VIDEO_MUTE          |The video ad has turn the volumn off.|
|VIDEO_UNMUTE        |The video ad has turn the volumn on.|
|RESIZE              |Ad view has changed its size.|
|FULL_SCREEN         |Ad is expanding to fullscreen mode.|
|CLOSE_FULL_SCREEN   |Ad is closed from fullscreen mode.|
|OPEN_IN_APP_BROWSER |Ad opens its landing page in Hotmob In App Browser.|
|CLOSE_IN_APP_BROWSER|Hotmob In App Browser is closed.|
|OPEN_VIDEO_PLAYER   |Ad opens its landing page in Hotmob Video Player.|
|CLOSE_VIDEO_PLAYER  |Hotmob Video Player is closed.|

You can listen to all ad events by the following code:
```java
banner.setListener(new Banner.Listener() {
    @Override
    public void onAdEvent(AdController.AdEvent event) {
        // YOUR CODE HERE
    }
});
```

### Deep Link Event
If your application supports deep link from Hotmob ads, you can listen to those deep link clicks by the following code:
```java
banner.setDeepLinkListener(new AdController.DeepLinkListener() {
    @Override
    public void onDeepLink(String deepLinkAddress) {
        // YOUR CODE HERE
    }
});
```
