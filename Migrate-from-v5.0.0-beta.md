It is highly recommended to integrate SDK with the new integration guide to fully benefit from the new SDK API design. The followings are the simplest way to upgrade to the latest SDK v5 from v5.0.0-beta with fewest code change.

## Initiate Hotmob SDK
Put this line in your application in order to start Hotmob SDK:
```java
HotmobSDKApplication().onCreate(this)
```

## Hotmob SDK Settings
Remove the following line:
```java
SettingsManager.refreshSettings(this);
```

### Debug Mode
Change this line:
```java
SettingsManager.setDebug(true);
```
To:
```java
HotmobSettingsManager.setDebug(true);
```

## Interstitial

### Create an Interstitial
Change these lines:
```java
Interstitial interstitial = new Interstitial.Builder(this)
                .setIdentifier("IDENTIFIER")
                .build();
interstitial.setAdCode("ADCODE");
```
To:
```java
HotmobInterstitial interstitial = new HotmobInterstitial("IDENTIFIER", "ADCODE");
```

### Load an Interstitial
Change this line:
```java
interstitial.loadAd();
```
To:
```java
interstitial.loadAd(context);
```

## Banner

### Create Banner
Change these lines:
```java
Banner banner = new Banner.Builder(getContext())
                .setIdentifier("IDENTIFIER")
                .build();
banner.setAdCode("ADCODE");
banner.bindToView(bannerContainer);
```
To:
```java
HotmobBanner banner = new HotmobBanner(getContext());
banner.setIdentifier("IDENTIFIER");
banner.setAdCode("ADCODE");
banner.setLayoutParams(new FrameLayout.LayoutParams(
        ViewGroup.LayoutParams.MATCH_PARENT,    // set width here
        ViewGroup.LayoutParams.WRAP_CONTENT
));
banner.bindToView(bannerContainer);
```

### Load a Banner
No change.

### Hide a Banner
No change.

### Destroy a Banner
No change.

### Banner in Scrollable View
Banners do not need to call `shouldAutoPause()` and `setScrollableHolder(view)` now.

## Ad Event Listener
Change these lines:
```java
banner.setListener(new Banner.Listener() {
    @Override
    public void onAdEvent(AdController.AdEvent event) {
        // YOUR CODE HERE
    }
});
banner.setDeepLinkListener(new AdController.DeepLinkListener() {
    @Override
    public void onDeepLink(String deepLinkAddress) {
        // YOUR CODE HERE
    }
});
```
To:
```java
banner.setListener(new HotmobAdListener() {
    @Override
    public void onAdEvent(@NotNull HotmobAdEvent adEvent) {
        // YOUR CODE HERE
    }
});
banner.setDeepLinkListener(new HotmobAdDeepLinkListener() {
    @Override
    public void onDeepLink(@NotNull String deepLink) {
        // YOUR CODE HERE
    }
});
```

The following Ad Events are removed:
```java
LOAD_FAILED
LOAD_TIMEOUT
OPEN_IN_APP_BROWSER
CLOSE_IN_APP_BROWSER
OPEN_VIDEO_PLAYER	
CLOSE_VIDEO_PLAYER
```