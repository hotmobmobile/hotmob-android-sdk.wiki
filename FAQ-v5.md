## When should a Banner to be destroyed?
It is recommended to destroy a Banner when the related Activity/Fragment is destroying (`onDestroy`). 

## How to stop Banner from auto scrolling to display when in RecyclerView / ListView?
By default, Android will focus on a loaded WebView automatically and the WebView finished loading and cause the auto scrolling. To disable it, add:

Kotlin
```kotlin
banner.focusableAd = false
```
Java
```java
banner.setFocusableAd(false);
```

## How to mute Hotmob video ad programmatically?
HotmobBanner has a function `muteVideo()` to mute the video ad content.

## Can my app stop showing Interstitial when receiving app link / deep link from other app?
Call `HotmobReloadManager.instance.disableResumeInterstitialOnce()` in `onCreate()` of the Activity receiving the deep link intent.

## Can my app stop showing Interstitial when going to select photo from image gallery and go back to app?
Call `HotmobReloadManager.instance.disableResumeInterstitialOnce()` right before going to image gallery.

## java.lang.NoClassDefFoundError: Failed resolution of: Lcom/google/android/gms/ads/identifier/AdvertisingIdClient$Info;
This is caused by the missing of Google Play Service

## How to fix dependencies warning on 'com.android.support:appcompat-v7:28.0.0'?
> All com.android.support libraries must use the exact same version specification (mixing versions can lead to runtime crashes). Found versions 28.0.0, 26.1.0. Examples include com.android.support:animated-vector-drawable:28.0.0 and com.android.support:support-media-compat:26.1.0 less... (⌘F1) 
Inspection info:There are some combinations of libraries, or tools and libraries, that are incompatible, or can lead to bugs. One such incompatibility is compiling with a version of the Android support libraries that is not the latest version (or in particular, a version lower than your targetSdkVersion).

This is caused by having different Android library versions between Android AppCompat v7 and Android Play Service.

Add `'com.android.support:support-v4:28.0.0'` in the dependencies to solve the warning.

> All com.android.support libraries must use the exact same version specification (mixing versions can lead to runtime crashes). Found versions 28.0.0, 26.1.0. Examples include com.android.support:animated-vector-drawable:28.0.0 and com.android.support:customtabs:26.1.0 less... (⌘F1) 
Inspection info:There are some combinations of libraries, or tools and libraries, that are incompatible, or can lead to bugs. One such incompatibility is compiling with a version of the Android support libraries that is not the latest version (or in particular, a version lower than your targetSdkVersion).

This is caused by having different Android library versions between Android AppCompat v7 and Android Play Service on Ads.

This can be fixed by excluding `customtabs` from Play Service Ads.
```groovy
implementation('com.google.android.gms:play-services-ads:16.0.0') {
    exclude module: 'customtabs'
}
```

## How to fix "Build Failed" with "can't find referenced class com.google.android.gms.xxx"?
Add the followings in ProGuard file:
```
-keep public class com.google.android.gms.** { public *; }
-dontwarn com.google.android.gms.**
```

## How to fix "Build Failed" with "okio" and "retrofit2" warnings?
Add the followings in ProGuard file:
```
-dontwarn okio.**
-dontwarn retrofit2.Platform$Java8
```
From article: https://stackoverflow.com/questions/36010942/getting-warnings-with-proguard-with-external-libraries
Related issue on okio: https://github.com/square/okio/issues/60

## How to fix "Build Failed" with "Value "a" is not an integer value [proguard.evaluation.value.UnknownReferenceValue]"
Full exception log:

> Exception while processing task java.io.IOException: java.lang.RuntimeException: java.lang.IllegalArgumentException: Value "a" is not an integer value [proguard.evaluation.value.UnknownReferenceValue]

Add the following line to ProGuard file:
```
-optimizations !class/unboxing/enum
```
Related ProGuard issue: https://sourceforge.net/p/proguard/bugs/490/

## How to fix app crash by NullPointerException when using latest Android Studio 3.4?
The latest Android Studio 3.4 enables the new code shrinker R8. There is a known issue related to R8 when:
* minifyEnabled = true
* Release mode (when building signed APK)

With the above situation R8 will remove Hotmob SDK data model interface for GSON parser and result in null value when retrieving the value for advertising, and cause NPE.

To fix it, add the following line in your project ProGuard file:
```
# Keep all things of data model classes
-keep public class com.hotmob.sdk.model.** { *; }
```