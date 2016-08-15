# Popup Integration for Android
This document describes the detail process of integrating the Hotmob Popup Ad into your mobile application.

# Prerequisites
* Integrated Hotmob Android SDK into your application project.
* Please contact Hotmob to obtain corresponding Ad Code for your integration.


# Sample Code
You can get the sample code from [here](https://github.com/hotmobmobile/hotmob-android-sdk/archive/master.zip).

# Basic Integration

1.) Create the HotmobManagerListener for the callback method in ```onCreate()``` of the first activity.
```java
HotmobManagerListener listener = new HotmobManagerListener() {
     @Override
     public void didLoadBanner(View bannerView) {
         mBannerLayout.addView(bannerView);
     }
};
```

2.) Request the HotmobBanner in ```onCreate()``` of the first activity after the HotmobManagerListener was created.
```java
HotmobManager.getPopup(getActivity(), listener, identifier, adCode, true);
```
You can set any String value into identifier.
For adCode, please contact Hotmob to obtain suitable ad code.