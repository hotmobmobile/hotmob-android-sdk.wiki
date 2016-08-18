# Popup Integration for Android
This document describes the detail process of integrating the Hotmob Popup Ad into your mobile application.

# Prerequisites
* Integrated Hotmob Android SDK into your application project.
* Please make sure you have integrated Activity-Based & Fragment-based (if any) handling. (Including the Activities / Fragments does not contain banner.) You can refer to [Getting Started](https://github.com/hotmobmobile/hotmob-android-sdk/wiki/Getting-Started#integrate-hotmob-android-sdk-in-activity-based-application) for the integration steps.
* Please contact Hotmob to obtain corresponding Ad Code for your integration.

# Sample Code
You can get the sample code from [here](https://github.com/hotmobmobile/hotmob-android-sdk/archive/master.zip).

# Basic Integration

1.) Please make sure you have integrated Activity-based & Fragment-based (if any) handling in the whole application. (Including the Activities / Fragments does not contain banner.)

2.) Create the HotmobManagerListener for the callback method.
```java
HotmobManagerListener listener = new HotmobManagerListener() {
     @Override
     public void didLoadBanner(View bannerView) {
         // Add your implementation if need.
     }
};
```

3.) Request the HotmobBanner 
```java
HotmobManager.getPopup(getActivity(), listener, identifier, adCode, true);
```

**Note:**  
i. For ```identifier```, you can set any String value into identifier. It is recommended to use use a different identifier value for each banner.  
ii. For ```adCode```, please contact Hotmob to obtain suitable ad code.  
iii. For the ```true``` value in the fifth input parameters, Hotmob suggests to keep it in ```true``` if the application has only one popup.