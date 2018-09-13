## Basic Ad Reload Requirements
It is recommended to use Hotmob SDK [Auto Reload](#auto-reload) for both Interstitial and Banner reload.
The followings are guidelines to implement ad reloading manually if you cannot use SDK Auto Reload for some reason.

### Resume Interstitial
If the app has a resume Interstitial, it is required to call `loadAd()` on every app resume from background.

### Banner Reload
All Banners need to show when the page containing it is showing and need to hide when user is leaving that page. It is recommended to call `loadAd()` and `hide()` as follow:
```java
@Override
public void onResume() {
    super.onResume();
    banner.loadAd();
}
@Override
public void onPause() {
    super.onPause();
    banner.hide();
}
```
This is only a gerenal suggestion for normal case. Please find the best places for these lines for your own case if it is not suitable.

## Auto Reload
Hotmob SDK **ReloadManager** is designed for helping application developers to do Banner and Interstitial reloading easily.

### Resume Interstitial
A Resume Interstitial is required to show on every application launch and resume from background. Besides calling the Interstitial on your own, you can pass the Interstitial to **ReloadManager**.
```java
@Override
protected void onCreate(Bundle savedInstanceState) {
    super.onCreate(savedInstanceState);

    Interstitial interstitial = new Interstitial.Builder(this)
            .setIdentifier("IDENTIFIER")
            .build();
    interstitial.setAdCode("ADCODE");

    ReloadManager.setResumeInterstitial(interstitial);
}
```
Then in all Activities in your application, add the following lines:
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
`ReloadManager.activityOnStart(this)` and `ReloadManager.activityOnStop()` are for Hotmob SDK to calculate when the application falls to background and when it is resume back. Missing these calls in some Activities may lead to unexpected reload of Resume Interstitial.

If there is some situation that does not need to show Interstitial when resume app. Just pick one of the following options:
```java
// for one resume action only
ReloadManager.disableResumeInterstitialOnce();

// for a period of time
ReloadManager.disableResumeInterstitial();
ReloadManager.enableResumeInterstitial();   // remember to enable back when finished
```

### Banner Auto Reload
It is very easy to set up Banner auto reload environment now. It is only required to match a Banner with a "Page" and update SDK the current "Page".
It is free to define a "Page" in any form: Activity, Fragment, String or any Object.
```java
ReloadManager.setCurrentPage(currentActivity);  // Activity
ReloadManager.setCurrentPage(currentFragment);  // Fragment
ReloadManager.setCurrentPage("Current Page");   // any String, recommended
```

It is recommended to put `ReloadManager.setCurrentPage()` in `onResume()` of an Activity or Fragment for simplicity, but NOT a must. `ReloadManager.setCurrentPage()` can be called at any place indicating page changing.

```java
@Override
public void onCreate(@Nullable Bundle savedInstanceState) {
    super.onCreate(savedInstanceState);
    
    // Create Banner Controller Object...
    // NO NEED to call loadAd() as ReloadManager will handle it

    ReloadManager.setAutoReload(banner, "PAGE");  // or ReloadManager.setAutoReload(banner, this);
}

@Override
public void onResume() {
    super.onResume();
    ReloadManager.setCurrentPage("PAGE"); // or ReloadManager.setCurrentPage(this);
}
```
> If there are multiple Fragments actively showing on screen, resuming app may trigger unexpected ordering of `onResume()` call of those Fragments and result in wrong Banner reloaded. In this case, `ReloadManager.setCurrentPage()` should not be put in `onResume()`.


#### ListView / RecycleView
There is no difference between implementing auto-reloading in ListView / RecycleView and normal view. Please take a look at the [suggested implementation](https://github.com/hotmobmobile/hotmob-android-sdk/tree/5.0.0-beta/AndroidStudio/HotmobAndroidSDKExample/HotmobAndroidSDKExample/src/main/java/com/hotmob/android/example/autoreload/recycleview).

#### Disable Auto Reload
You can disable SDK auto reload anytime by calling this:
```java
ReloadManager.disableAutoReload();
ReloadManager.enableAutoReload();   // remember to call this to resume auto reload
```

### Destroy Banner in a Page
You can destroy all Banners that is assigned to a page by calling this:
```java
ReloadManager.pageOnDestroy("PAGE");  // or ReloadManager.pageOnDestroy(this);
```
It is important to destroy unused Banner, especially if you are using String for page name, which may be reused and lead to unexpected Banner reloading.