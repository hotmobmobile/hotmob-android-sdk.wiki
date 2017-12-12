# Banner Integration for Android
This document describes the detail process of integrating the Hotmob banner into your mobile application.

# Prerequisites
* Integrated Hotmob Android SDK into your application project.
* Please make sure you have integrated Activity-Based & Fragment-based (if any) handling. (Including the Activities / Fragments does not contain banner.) You can refer to [Getting Started](https://github.com/hotmobmobile/hotmob-android-sdk/wiki/Getting-Started#integrate-hotmob-android-sdk-in-activity-based-application) for the integration steps.
* Please contact Hotmob to obtain corresponding Ad Code for your integration.

# Sample Code
You can get the sample code from [here](https://github.com/hotmobmobile/hotmob-android-sdk/archive/master.zip).


# Basic Integration

1.) Create the ```HotmobManagerListener``` object for the callback method.
```java
HotmobManagerListener listener = new HotmobManagerListener() {
     @Override
     public void didLoadBanner(View bannerView) {
         mBannerLayout.addView(bannerView);
     }
};
```

2.) Request the HotmobBanner  
For adding a banner into an Activity:  
```java
View bottomBannerView = HotmobManager.getBanner(activity, listener, width, identifier, adCode);
```

For adding a banner into a Fragment:  
```java
View bottomBannerView = HotmobManager.getBanner(fragment, listener, width, identifier, adCode);
```

**Note:**  
i. For ```identifier```, you can set any String value into identifier. It is recommended to use use a different identifier value for each banner.  
ii. For ```adCode```, please contact Hotmob to obtain suitable ad code.  
iii. For ```width```, it is recommended to use ```HotmobManager.getScreenWidth(activity)``` or ```HotmobManager.getScreenWidth(fragment.getActivity())``` if the banner width is equal to screen width. Otherwise, you should input a value in pixel.

3.) Integrate callback method `didLoadBanner()`: This function will be called when the HotmobBanner is ready. Add the banner into the current view as a subview.
```java
@Override
public void didLoadBanner(View bannerView) {
     mBannerLayout.addView(bannerView);
}
```

4.) Integrate callback method `didHideBanner()`: This function will be called when the HotmobBanner was closed. You should modify your app layout to no HotmobBaner situation.
```java
@Override
public void didHideBanner(View bannerView) {
    // Add your implementation here.
}
```

5.) Integrate callback method `openNoAdCallback()`: This function will be called when there is no banner ad returns.
```java
@Override
public void openNoAdCallback(View bannerView) {
    // Add your implementation here.
}
```

6.) Integrate callback method `onResizeBanner()`: This method will be called when the size of HotmobBanner was changed. You should modify your app layout to fulfil the new banner size.
```java
@Override
public void onResizeBanner(View bannerView) {
    // Add your implementation here.
}
```

# Banner in ListView
To create the Hotmob Banner in ListView, please refer to the steps in "[Basic Integration](#basic-integration)", and add the following additional steps:

1.) Set OnScrollListener for the ListView, override `onScroll()` method.
```java
listView.setOnScrollListener(new AbsListView.OnScrollListener() {
    @Override
    public void onScrollStateChanged(AbsListView view, int scrollState) {

    }

    @Override
    public void onScroll(AbsListView view, int firstVisibleItem, int visibleItemCount, int totalItemCount) {
        updateBannerPosition();
    }
});
```

Please refer to the exmaple app for more details on the implementation of Banner inside a [ListView](https://github.com/hotmob-kenwong/hotmob-android-sdk/tree/master/AndroidStudio/Example/HotmobAndroidSDK4.0Example/HotmobAndroidSDKExample/src/main/java/com/hotmob/android/example/listview), [RecycleView](https://github.com/hotmob-kenwong/hotmob-android-sdk/tree/master/AndroidStudio/Example/HotmobAndroidSDK4.0Example/HotmobAndroidSDKExample/src/main/java/com/hotmob/android/example/recycleview) and [ScrollView](https://github.com/hotmob-kenwong/hotmob-android-sdk/tree/master/AndroidStudio/Example/HotmobAndroidSDK4.0Example/HotmobAndroidSDKExample/src/main/java/com/hotmob/android/example/srcollview).

2.) Also create a new method to notify HotmobManager for updating banner position:
```java
private void updateBannerPosition(){
    HotmobManager.updateBannerPosition(this.getActivity());
}
```

# Ads Reloading
Hotmob SDK handles banner reload for the following situation:
* Resuming the application
* After Closing Hotmob Popup
* After Closing Hotmob In-app Browser

For refreshing the banner outside the above situation, you should add the following codes at the place you wish to reload banner.
```java
HotmobManager.refreshBanner(bannerView);
```

Once the function is called, the banner will reload immediately.

Hotmob suggests reload the banner in the following situation:
* Refresh the content of the page
* Changing between tabs
* Changing categories by pressing button.

# Best Practice
Every app developers should ensure that the Hotmob Banner must match the following requirements:

1. A correct ad code should be used in every Hotmob Banner / Popup.
2. Banner should be reloaded for the following situations:
  * Changing Tabs
  * Changing page
  * Refresh the page in any ways
  * When Hotmob in-app browser was closed
  * When the app was resumed from background or sleep mode.
3. Avoiding calling the same banner or popup ad code repeatly in a very short time range.
4. When changing page or tabs, the old banner must be removed / destroyed completely after page transition animation is finished.