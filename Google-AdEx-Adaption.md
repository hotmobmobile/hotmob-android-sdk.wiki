In order to adapt to [Google Ad's rules and regulation on Interstitial](https://support.google.com/admob/answer/6201362), loading and showing of Interstitial are need to be changed as follows:
> The following Interstitial implementation shall not affect existing Banner reloading function.

## Preloading Launch App Interstitial
There must be a loading page before the main content of the app when launching it. The new flow is the Launch App Interstitial must be shown before switching to the main content to avoid user tabbing the ad accidentally.

Remove the following lines after `HotmobSDKApplication().onCreate()`. We need to call this function later. 
```kotlin
// val interstitial = HotmobInterstitial("ResumeInterstitial", "ad_code")
// HotmobReloadManager.instance.setResumeInterstitial(this, interstitial)
```

In the loading screen Activity, create an Interstitial without putting it in `HotmobReloadManager`:
```kotlin
// add 3rd argument "false" to stop Interstitial from showing immediately after loading
val interstitial = HotmobInterstitial("IDENTIFIER", "AD_CODE", false)

override fun onCreate(savedInstanceState: Bundle?) {
    interstitial.listener = this
    ...
}
```

Preload that Interstitial when the Activity is shown:
```kotlin
override fun onResume() {
    interstitial.loadAd(this)
    ...
}
```
> Call `interstitial.loadAd(this, false)` to not calling Google Ad from this ad call.

The following events must be listened in order to complete the preload and show steps:
```kotlin
override fun onAdEvent(adEvent: HotmobAdEvent) {
    when (adEvent) {
        HotmobAdEvent.LOADED -> {
            // Interstitial preloading finished
            // call interstitial.showAd(this) when the loading of app resources is also finished
        }
        HotmobAdEvent.NO_AD -> {
            // No ad, change to main content page when the loading of app resources is finished
        }
        HotmobAdEvent.HIDE -> {
            // Interstitial is closed, change to main content page
        }

}
```

### Deep Link Interstitial
The deep link event will emit before the hide event.
```kotlin
override fun onDeepLink(deepLink: String) {
    // save the deepLink address here
}
override fun onAdEvent(adEvent: HotmobAdEvent) {
    when (adEvent) {
        ...
        HotmobAdEvent.HIDE -> {
            // determine whether go to main content or the deep link address
        }

}
```

For detail demonstration please read [Preload Demo SplashActivity.kt](https://github.com/hotmobmobile/hotmob-android-sdk/blob/master/AndroidStudio/HotmobSDKShowcase/preloaddemo/src/main/java/com/hotmob/preloaddemo/SplashActivity.kt)

## Resume Interstitial
As the Launch App Interstitial is now done without `HotmobReloadManager`, `setResumeInterstitial()` is needed to move to the main content page Activity and be changed as follow:
```kotlin
// The 1st main content page after the loading page
class MainActivity : AppCompatActivity() {
    val interstitial = HotmobInterstitial("IDENTIFIER", "AD_CODE")
    // set "false" as the 3rd argument
    HotmobReloadManager.instance.setResumeInterstitial(this, interstitial, false)
}
```