## Required Permission
Hotmob SDK requires the following permissions:
```xml
<uses-permission android:name="android.permission.INTERNET" />
<uses-permission android:name="android.permission.ACCESS_NETWORK_STATE" />
<uses-permission android:name="android.permission.ACCESS_WIFI_STATE" />
```

## Hotmob SDK Settings
You need to refresh Hotmob SDK settings every time when you app launches. It is recommended to do it in onCreate() of your launch Activity.
```java
public class MainActivity extends AppCompatActivity {
    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        
        // refresh Hotmob SDK settings when launch app
        SettingsManager.refreshSettings(this);
    }
}
```
Hotmob SDK settings is important as it can facilitate Hotmob developers to trace error or logic flow so that you can get more support from Hotmob when you encounter problems when using the SDK.

### Debug Mode
Hotmob SDK debugging is set to false by default. If you need to trace Hotmob SDK debug logging you need to call this.
```java
SettingsManager.setDebug(true);
```

## Interstitial
### Create an Interstitial
To create an Interstitial intance for Interstitial control:
```java
Interstitial interstitial = new Interstitial.Builder(this)
                .setIdentifier("IDENTIFIER")
                .build();
interstitial.setAdCode("ADCODE");
```
It is required to set a unique identifier for all Interstitial for better control of each instance.
You can call `setAdCode()` to change the ad code of the interstitial anytime before calling an ad request.

### Load an Interstitial
Call `loadAd()` to load an Interstitial:
```java
interstitial.loadAd();
```
Hotmob Interstitial will show automatically after successful ad request.
The same Interstitial cannot be loaded again before it is closed by user.

> If you want to use Hotmob SDK auto-reload function for resume Interstitial, please read section [**Auto Reload**](https://github.com/hotmobmobile/hotmob-android-sdk/wiki/Ad-Reloading-v5#auto-reload).

## Banner
### Create a Banner
To create an Banner intance for Banner control:
```java
Banner banner = new Banner.Builder(getContext())
                .setIdentifier("IDENTIFIER")
                .build();
banner.setAdCode("ADCODE");
// Add the Banner view to the Layout holding it
banner.bindToView(bannerContainer);
```
It is required to set a unique identifier for all Banner for better control of each instance.
You can call `setAdCode()` to change the ad code of the Banner anytime before calling an ad request.

#### Banner Width
By default a Banner is equals to the device's screen width. If you need to specify a value for Banner width, call `setWidth()` in Banner.Builder.

### Load a Banner
Call `loadAd()` to load a Banner:
```java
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
A Hotmob Video Banner is required to be able to pause automatically when it is scrolled out of view. If your Banner space accepts video ad, you should call `.setAutoPauseMode()` in Banner.Builder
```java
videoBanner = new Banner.Builder(getContext())
                .setIdentifier("ScrollViewVideo")
                .setAutoPauseMode(VideoView.getDefaultAutoPauseMode())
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
