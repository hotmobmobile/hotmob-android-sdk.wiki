SDK Life-Cycle
===
###For Activity-based Application###
![](http://download.hot-mob.com/android_lifecycle_flow_activity.png?_=6789)  

###For Fragment-based Application###
![](http://download.hot-mob.com/android_lifecycle_flow_fragment.png?_=1234)

###Hotmob SDK Lifecycle###
![](http://download.hot-mob.com/Hotmob%20SDK%20Life%20Cycle.png?_=4568)

Functions Usage
===
```java
public static void start(Activity context)
```
Start the HotmobSDK service 

```java
public static void setDebug(boolean isDebug)
```
Enable debug mode

```java
public static View getBanner(Activity rootActivity, HotmobManagerListener listener, int bannerWidth, String identifier, String adCode)
```
Get the HotmobBanner object, and disable auto refresh as default.

```java
public static View getBanner(Activity rootActivity, HotmobManagerListener listener, int bannerWidth, String identifier, String adCode, boolean shouldAutoRefresh)
```
Get the HotmobBanner object.

```java
public static void getPopup(Activity rootActivity, HotmobManagerListener listener, String identifier, String adCode, boolean showWhenResume)
```
Get the HotmobPopup object.

```java
public static void getPopup(Activity rootActivity, HotmobManagerListener listener, String identifier, String adCode, boolean showWhenResume, boolean shouldAutoRefresh)
```
Get the HotmobPopup object.

Callback method
===

```java
public void didLoadBanner(View bannerView) {}
```
Calls if there is an advertisement return.

```java
public void willShowBanner(View bannerView) {}
```
Calls before the advertisement content shown on the banner.

```java
public void didShowBanner(View bannerView) {}
```
Calls after the advertisement content shown on the banner.

```java
public void willHideBanner(View bannerView) {}
```
Calls when the advertisement is ready to hide.

```java
public void didHideBanner(View bannerView) {}
```
Calls when the advertisement is hidden

```java
public void openNoAdCallback(View bannerView) {}
```
Calls if there is no advertisement return, or the advertisement content cannot be loaded.

```java
public void didClick(View bannerView) {}
```
Calls if user tap on the advertisement.

```java
public void didLoadFailed(View bannerView) {}
```
Calls if the advertisement content cannot load successfully.

```java
public void openInternalCallback(View bannerView, String url) {}
```
Calls if "Click to Interal" action detected.

```java
public void willShowInAppBrowser(View bannerView) {}
```
Calls if In-App browser will be shown.

```java
public void didShowInAppBrowser(View bannerView) {}
```
Calls if In-App browser was shown.

```java
public void wilLCloseInAppBrowser(View bannerView) {}
```
Calls if In-App browser ready to close.


```java
public void didCloseInAppBrowser(View bannerView) {}
```
Calls if In-App browser was closed.

```java
public void hotmobBannerIsReadyChangeSoundSettings(boolean isSoundEnable) {}
```
Calls if Hotmob SDK need to change sound settings.

```java
public void onResizeBanner(View bannerView){}
```
Calls if HotmobBanner is ready to resize. That may affect the affiliate layout.

Deprecated method
===

```java
public void hotmobBannerIsChangeToFullscreenMode(boolean isChangeToFullscreenMode) {}
```
Calls if Hotmob Instant Video Popup or Native Video Banner requires fullscreen mode.
