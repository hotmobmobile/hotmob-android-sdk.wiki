Add Preload Interstitial in Application:
```kotlin
class MainApplication : Application() {
    override fun onCreate() {
        super.onCreate()
        HotmobSDKApplication().onCreate(this)
        HotmobReloadManager.instance.setPreloadInterstitial(this, "IDENTIFIER", "AD_CODE")
    }
}
```

In all change page actions that can show an Interstitial before changing page, add the following code to call for showing Preload Interstitial:
```kotlin
HotmobReloadManager.instance.showPreloadInterstitial(context, "KEY") { event ->
    when (event) {
        ShowPreloadedAdEvent.SHOW -> {
            
        }
        ShowPreloadedAdEvent.SHOWING -> {
            
        }
        ShowPreloadedAdEvent.FAIL -> {
            
        }
        ShowPreloadedAdEvent.NO_AD -> {
            
        }
        ShowPreloadedAdEvent.HIDE -> {
            
        }
    }
}
```