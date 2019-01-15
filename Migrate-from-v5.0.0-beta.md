It is highly recommended to integrate SDK with the new integration guide to fully benefit from the new SDK API design. The followings are the simplest way to upgrade to the latest SDK v5 from v5.0.0-beta with fewest code change.

## Initiate Hotmob SDK
Put this line in your application in order to start Hotmob SDK:
```java
HotmobSDKApplication().onCreate(this)
```

## Hotmob SDK Settings
```java
// Change
//SettingsManager.setDebug(true);
HotmobSettingsManager.setDebug(true);

// Remove the following
//SettingsManager.refreshSettings(this);
```

## Interstitial
```java
// Change
//Interstitial interstitial = new Interstitial.Builder(this)
//                .setIdentifier("IDENTIFIER")
//                .build();
//interstitial.setAdCode("ADCODE");
//interstitial.loadAd();
HotmobInterstitial interstitial = new HotmobInterstitial("IDENTIFIER", "ADCODE");
interstitial.loadAd(context);
```

## Banner
```java
//Banner banner = new Banner.Builder(getContext())
//                .setIdentifier("IDENTIFIER")
//                .build();
//banner.setAdCode("ADCODE");
//banner.bindToView(bannerContainer);
HotmobBanner banner = new HotmobBanner(getContext());
banner.setIdentifier("IDENTIFIER");
banner.setAdCode("ADCODE");
banner.setLayoutParams(new FrameLayout.LayoutParams(
        ViewGroup.LayoutParams.MATCH_PARENT,    // set width here
        ViewGroup.LayoutParams.WRAP_CONTENT
));
banner.bindToView(bannerContainer);
```

### Banner in Scrollable View
Banners do not need to call `shouldAutoPause()` and `setScrollableHolder(view)` now.

## Ad Event Listener
```java
//banner.setListener(new Banner.Listener() {
//    @Override
//    public void onAdEvent(AdController.AdEvent event) {
//        // YOUR CODE HERE
//    }
//});
banner.setListener(new HotmobAdListener() {
    @Override
    public void onAdEvent(@NotNull HotmobAdEvent adEvent) {
        // YOUR CODE HERE
    }
});

//banner.setDeepLinkListener(new AdController.DeepLinkListener() {
//    @Override
//    public void onDeepLink(String deepLinkAddress) {
//        // YOUR CODE HERE
//    }
//});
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

## Auto Reload

### Resume Interstitial
Change these lines:
```java
//ReloadManager.setResumeInterstitial(interstitial);
HotmobReloadManager.getInstance().setResumeInterstitial(context, interstitial);

//ReloadManager.disableResumeInterstitialOnce();
HotmobReloadManager.getInstance().disableResumeInterstitialOnce();
//ReloadManager.disableResumeInterstitial();
HotmobReloadManager.getInstance().disableResumeInterstitial();
//ReloadManager.enableResumeInterstitial();
HotmobReloadManager.getInstance().enableResumeInterstitial();

// Remove the following
//ReloadManager.activityOnStart(this);
//ReloadManager.activityOnStop();
```

### Banner Auto Reload
```java
//ReloadManager.setAutoReload(banner, "PAGE");
HotmobReloadManager.getInstance().setAutoReload(banner, "PAGE");

//ReloadManager.setCurrentPage("PAGE");
HotmobReloadManager.getInstance().setCurrentPage("PAGE");

//ReloadManager.pageOnDestroy("PAGE"); 
HotmobReloadManager.getInstance().destroyPage("PAGE");

//ReloadManager.disableAutoReload();
HotmobReloadManager.getInstance().setAutoReloadEnabled(false);
//ReloadManager.enableAutoReload();
HotmobReloadManager.getInstance().setAutoReloadEnabled(true);
```
