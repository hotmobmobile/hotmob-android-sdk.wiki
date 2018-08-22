Although Hotmob Android SDK v5 is backward compatible with v4, it is recommended to upgrade to integrate the brand new v5 interface. Hotmob Android SDK v5 includes a bunch of bug fixes, performance enhancements and more flexible interface for customisation on every individual application.

This article aims to provide step by step guides to upgrade from SDK v4 to v5 implementation.

## Assumption
1. The existing implementation is a normal SDK v4 integration using interface:
    1. HotmobManager
    2. HotmobHandler
2. The existing implementation provides correct reload behaviour. 

If there is any issue regrading to ad reloading, it is recommended to follow the migration guide first. It is better to debug and modify the integration using the new interface with more flexibility.

## Steps of Migration

### SDK Initialization
Old implementation:
```java
HotmobManager.start(this);
HotmobManager.setDebug(true);
```
Replacement:
```java
SettingsManager.refreshSettings(this);
SettingsManager.setDebug(true);
```

### Resume Interstitial
Old implementation:
```java
HotmobManagerListener listener = new HotmobManagerListener() {
    ...
};
HotmobManager.getPopup(this, listener, "launch_popup", "ad_code", true);
```
Replacement:
```java
Interstitial interstitial = new Interstitial.Builder(this)
        .setIdentifier("LaunchInterstitial")
        .build();
interstitial.setAdCode("ad_code");
interstitial.setListener(new AdController.Listener() {
    ...
});
// or other types of listener if necessary

ReloadManager.setResumeInterstitial(interstitial);
```

### Banners
Old implementation:
```java
HotmobManagerListener listener = new HotmobManagerListener() {
        @Override
        public void didLoadBanner(View bannerView) {
            bannerLayout.addView(bannerView);
        }
        ...
};
bannerView = HotmobManager.getBanner(this, listener, HotmobManager.getScreenWidth(activity), 
        "banner", "ad_code, false);
```
Replacement:
```java
Banner banner = new Banner.Builder(this)
        .setIdentifier("banner")
        .build();
banner.setAdCode("ad_code");
banner.setListener(new AdController.Listener() {
    ...
});
// or other types of listener if necessary

ReloadManager.setAutoReload(banner, this);
// ReloadManager.setAutoReload(banner, "page_name"); // or change "this" to name of page in String

banner.bindToView(bannerLayout);
```

### Activity Lifecycle
Old implementation:
```java
@Override
public void onBackPressed() {
    if (HotmobManager.isHotmobBannerOverlappedOnWindow(this) || HotmobHandler.getInstance(this).hotmobBackButtonPressed()) {
        HotmobHandler.getInstance(this).onBackPressed();
    } else {
        super.onBackPressed();
    }
}

@Override
protected void onStart() {
    super.onStart();
    HotmobHandler.getInstance(this).onStart();
}

@Override
protected void onStop() {
    super.onStop();
    HotmobHandler.getInstance(this).onStop();
}

@Override
protected void onResume() {
    super.onResume();
    HotmobHandler.getInstance(this).onResume();
}

@Override
protected void onPause() {
    super.onPause();
    HotmobHandler.getInstance(this).onPause();
}
```
Replacement:
```java
@Override
protected void onStart() {
    super.onStart();
    ReloadManager.activityOnStart(this);
}

@Override
protected void onStop() {
    super.onStop();
    ReloadManager.activityOnStop();
}
```

### Set Current Activity/Fragment
Old implementation:
```java
HotmobManager.setCurrentActivity(this);
HotmobManager.setCurrentFragment(this);
```
Replacement:
```java
ReloadManager.setCurrentPage(this); // for both Activity and Fragment
// ReloadManager.setCurrentPage("page_name");   // or change "this" to name of page in String
```

### Video Auto-pause
Old implementation:
```java
HotmobManager.updateBannerPosition();
```
Replacement:
```java
// No need to place on scroll listener anymore
// use the follow Banner creation
banner = new Banner.Builder(getContext())
        .setIdentifier("banner")
        .setAutoPauseMode(VideoView.getDefaultAutoPauseMode())
        .build();
```

### Manual Banner Reload
Old implementation:
```java
HotmobManager.refreshBanner(bannerView);
```
Replacement:
```java
banner.hide();
banner.loadAd();
```

### Data Collection
Old implementation:
```java
HMDataCollection.captureEvent(...);
```
Replacement:
```java
DataCollection.captureEvent(...);
```

## Post-action
After replacing all old implementation, it is recommended to destroy Banner when the page holding it is finished for better memory controlling.
If you have other difficulties of using the new interface or tackling reload issue, please contact us and we will provide you the solution.

