## Basic Ad Reload Requirements
Hotmob requires Banner load and reload ads with the following rules to maximise inventory:
1. Load ad when ad space it available on screen.
2. Hide ad when user leaves the page (change page or leave the app).
3. Load another ad when ad space is back on screen again.

**By default, Hotmob Banners control ad loading, showing and reloading itself. There is no need to implement the reload logic. The only required thing is calling `hide()` when Banner fails to hide itself in some cases like ViewPager.**

The followings are guidelines to implement ad reloading if you required to use `HotmobReloadManager` for some reason.

## Auto Reload Manager
Hotmob SDK **HotmobReloadManager** is designed for helping application developers to do Banner and Interstitial reloading easily.

### Resume Interstitial
A Resume Interstitial is required to show on every application launch and resume from background. Besides calling the Interstitial on your own, you can pass the Interstitial to **HotmobReloadManager** in Application.

Kotlin
```kotlin
class MyApplication : Application() {
    override fun onCreate() {
        super.onCreate()
        HotmobSDKApplication().onCreate(this)

        val interstitial = HotmobInterstitial("ResumeInterstitial", "ad_code")
        HotmobReloadManager.instance.setResumeInterstitial(this, interstitial)
    }
}
```
Java
```java
class MyApplication extends Application {
    public void onCreate() {
        super.onCreate();
        new HotmobSDKApplication().onCreate(this);

        HotmobInterstitial interstitial = new HotmobInterstitial("ResumeInterstitial", "ad_code");
        HotmobReloadManager.getInstance().setResumeInterstitial(this, interstitial);
    }
}
```

If there is some situation that does not need to show Interstitial when resume app. Just pick one of the following options:

Kotlin
```kotlin
// for one resume action only
HotmobReloadManager.instance.disableResumeInterstitialOnce()

// for a period of time
HotmobReloadManager.instance.disableResumeInterstitial()
HotmobReloadManager.instance.enableResumeInterstitial()   // remember to enable back when finished
```
Java
```java
// for one resume action only
HotmobReloadManager.getInstance().disableResumeInterstitialOnce();

// for a period of time
HotmobReloadManager.getInstance().disableResumeInterstitial();
HotmobReloadManager.getInstance().enableResumeInterstitial();   // remember to enable back when finished
```

### Banner Auto Reload
It is very easy to set up Banner auto reload environment now. It is only required to match a Banner with a "Page" and update SDK the current "Page".
It is free to define a "Page" in any form: Activity, Fragment, String or any Object.

Kotlin
```kotlin
HotmobReloadManager.instance.setCurrentPage(currentActivity)  // Activity
HotmobReloadManager.instance.setCurrentPage(currentFragment)  // Fragment
HotmobReloadManager.instance.setCurrentPage("Current Page")   // any String, recommended
```
Java
```java
HotmobReloadManager.getInstance().setCurrentPage(currentActivity);  // Activity
HotmobReloadManager.getInstance().setCurrentPage(currentFragment);  // Fragment
HotmobReloadManager.getInstance().setCurrentPage("Current Page");   // any String, recommended
```

It is recommended to put `setCurrentPage()` in `onResume()` of an Activity or Fragment for simplicity, but NOT a must. `setCurrentPage()` can be called at any place indicating page changing.

Kotlin
```kotlin
override fun onCreate(savedInstanceState: Bundle) {
    super.onCreate(savedInstanceState)
    
    // Create Banner Controller Object...
    // NO NEED to call loadAd() as HotmobReloadManager will handle it

    HotmobReloadManager.instance.setAutoReload(banner, "Page")
}

override fun onResume() {
    super.onResume()
    HotmobReloadManager.instance.setCurrentPage("Page")    // Page name match with Banner
}
```
Java
```java
@Override
public void onCreate(@Nullable Bundle savedInstanceState) {
    super.onCreate(savedInstanceState);
    
    // Create Banner Controller Object...
    // NO NEED to call loadAd() as HotmobReloadManager will handle it

    HotmobReloadManager.getInstance().setAutoReload(banner, "Page");
}

@Override
public void onResume() {
    super.onResume();
    HotmobReloadManager.getInstance().setCurrentPage("Page");    // Page name match with Banner
}
```
> If there are multiple Fragments actively showing on screen, resuming app may trigger unexpected ordering of `onResume()` call of those Fragments and result in wrong Banner reloaded. In this case, `setCurrentPage()` should not be put in `onResume()`.


#### ListView / RecycleView
It is recommended to create a Banner and set it to auto reload before putting the Banner view to list adapter. Please take a look at the [suggested implementation](https://github.com/hotmobmobile/hotmob-android-sdk/tree/5.0.0-beta/AndroidStudio/HotmobAndroidSDKExample/HotmobAndroidSDKExample/src/main/java/com/hotmob/android/example/autoreload/recycleview).

#### Disable Auto Reload
You can disable SDK auto reload anytime by calling this:

Kotlin
```kotlin
HotmobReloadManager.instance.autoReloadEnabled = false
HotmobReloadManager.instance.autoReloadEnabled = true   // remember to call this to resume auto reload
```
Java
```java
HotmobReloadManager.getInstance().setAutoReloadEnabled(false);
HotmobReloadManager.getInstance().setAutoReloadEnabled(true);   // remember to call this to resume auto reload
```

### Destroy Banner in a Page
You can destroy all Banners that is assigned to a page by calling this:

Kotlin
```kotlin
HotmobReloadManager.instance.destroyPage("home")
```
Java
```java
HotmobReloadManager.getInstance().destroyPage("home");
```
It is important to destroy unused Banner, especially if you are using String for page name, which may be reused and lead to unexpected Banner reloading.