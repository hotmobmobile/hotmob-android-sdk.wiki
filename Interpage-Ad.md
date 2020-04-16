Add Preload Interstitial in Application:
```kotlin
class MainApplication : Application() {
    override fun onCreate() {
        super.onCreate()
        HotmobSDKApplication().onCreate(this)
        HotmobReloadManager.instance.setPreloadInterstitial("IDENTIFIER", "AD_CODE")
    }
}
```

In all change page actions that can show an Interstitial before changing page, add the following code to call for showing Preload Interstitial:
```kotlin
HotmobReloadManager.instance.showPreloadInterstitial(context, "IDENTIFIER") { event, deeplink ->
    when (event) {
        ShowPreloadedAdEvent.SHOW -> {
            // Interstitial is going to show. Normally do nothing.
        }
        ShowPreloadedAdEvent.SHOWING -> {
            // Interstitial is showing, it is for preventing extra call of showPreloadInterstitial() in a short time. Normally do nothing.
        }
        ShowPreloadedAdEvent.FAIL -> {
            // Interstitial fails to show due to some internal error. Start changing page.
        }
        ShowPreloadedAdEvent.NO_AD -> {
            // No Interstitial is going to show. Start changing page.
        }
        ShowPreloadedAdEvent.HIDE -> {
            // The Interstitial is closed. Start changing page.
        }
        ShowPreloadedAdEvent.DEEP_LINK -> {
            // Jump to the deep link here if your app support Hotmob internal ads
        }
    }
}
```

For detail demonstration please read [Preload Demo MainFragment.kt](https://github.com/hotmobmobile/hotmob-android-sdk/blob/master/AndroidStudio/HotmobSDKShowcase/preloaddemo/src/main/java/com/hotmob/preloaddemo/MainFragment.kt)

> There is a settings on Interpage Interstitial frequency per page change. Please contact us for customizing your own value.