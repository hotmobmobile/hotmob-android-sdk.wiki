It is highly recommended to integrate SDK with the new integration guide to fully benefit from the new SDK API design. The followings are the simplest way to upgrade to the latest SDK v5 from v4 with fewest code change.

## Assumption
1. The existing implementation is a normal SDK v4 integration using interface:
    1. HotmobManager
    2. HotmobHandler
2. The existing implementation provides correct reload behaviour. 

If there is any issue regarding to ad reloading, it is recommended to integrate SDK with the new integration guide.

## Steps of Migration

### SDK Initialization
Put this line in your application in order to start Hotmob SDK:
```java
HotmobSDKApplication().onCreate(this)
HotmobSettingsManager.setDebug(true);    // Optional for debug
```

In Activity:
```java
// Remove the following
//HotmobManager.start(this);
//HotmobManager.setDebug(true);
```

### Resume Interstitial
```java
//HotmobManagerListener listener = new HotmobManagerListener() {
//    ...
//};
//HotmobManager.getPopup(this, listener, "launch_popup", "ad_code", true);

// Can be put in Application too
HotmobInterstitial interstitial = new HotmobInterstitial("LaunchInterstitial", "ad_code");
interstitial.setListener(new HotmobAdListener() {
    @Override
    public void onAdEvent(@NotNull HotmobAdEvent adEvent) {
        ...
    }
});

HotmobReloadManager.getInstance().setResumeInterstitial(this, interstitial)
```

### Banners
```java
//HotmobManagerListener listener = new HotmobManagerListener() {
//        @Override
//        public void didLoadBanner(View bannerView) {
//            bannerLayout.addView(bannerView);
//        }
//        ...
//};
//bannerView = HotmobManager.getBanner(this, listener, HotmobManager.getScreenWidth(activity), 
//        "banner", "ad_code", false);

HotmobBanner banner = new HotmobBanner(getContext());
banner.setIdentifier("banner");
banner.setAdCode("ad_code");
banner.setLayoutParams(new FrameLayout.LayoutParams(
        ViewGroup.LayoutParams.MATCH_PARENT,    // set width here
        ViewGroup.LayoutParams.WRAP_CONTENT
));
banner.bindToView(bannerLayout);

HotmobReloadManager.getInstance().setAutoReload(banner, "PAGE");
```

### Activity Lifecycle
```java
// Remove all of the following
//@Override
//public void onBackPressed() {
//    if (HotmobManager.isHotmobBannerOverlappedOnWindow(this) || //HotmobHandler.getInstance(this).hotmobBackButtonPressed()) {
//        HotmobHandler.getInstance(this).onBackPressed();
//    } else {
//        super.onBackPressed();
//    }
//}

//@Override
//protected void onStart() {
//    super.onStart();
//    HotmobHandler.getInstance(this).onStart();
//}

//@Override
//protected void onStop() {
//    super.onStop();
//    HotmobHandler.getInstance(this).onStop();
//}

//@Override
//protected void onResume() {
//    super.onResume();
//    HotmobHandler.getInstance(this).onResume();
//}

//@Override
//protected void onPause() {
//    super.onPause();
//    HotmobHandler.getInstance(this).onPause();
//}
```

### Set Current Activity/Fragment
```java
//HotmobManager.setCurrentActivity(this);
//HotmobManager.setCurrentFragment(this);

HotmobReloadManager.getInstance().setCurrentPage(this); // for both Activity and Fragment
HotmobReloadManager.getInstance().setCurrentPage("PAGE");   // or change "this" to name of page in String
```

### Video Auto-pause
```java
// Remove this line
//HotmobManager.updateBannerPosition();
```

### Manual Banner Reload
```java
//HotmobManager.refreshBanner(bannerView);
banner.hide();
banner.loadAd();
```

### Data Collection
```java
//HMDataCollection.captureEvent(...);
HotmobDataCollection.captureEvent(...);
```

## Post-action
After replacing all old implementation, it is recommended to destroy Banner when the page holding it is finished for better memory controlling.
If you have other difficulties of using the new interface or tackling reload issue, please contact us and we will provide you the solution.

