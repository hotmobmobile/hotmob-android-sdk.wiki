# Native Video Ads Integration for Android
This document describes the detail process of integrating the Hotmob Banner and Popup Ad with Native Video Ads into your mobile application.

# Prerequisites
* Integrated Hotmob Android SDK into your application project.
* Please enable hardware acceleration for the whole application
* Please contact Hotmob to obtain corresponding Ad Code for your integration.

# Sample code
You can get the sample code from [here](https://github.com/hotmobmobile/hotmob-android-sdk/archive/master.zip).

# Basic Integration
For Banner integration, please refer to "[Integrating Banner](https://github.com/hotmobmobile/hotmob-android-sdk/wiki/Integrating-Banner)".

# Handling of disable hardware acceleration for a specified view
For Native Video Ads in Android, TextureView is used for showing Video content. According to [Android developer site](http://developer.android.com/reference/android/view/TextureView.html), hardware acceleration is required for TextureView. 

If there is any need to disable hardware acceleration, according to [Android developer site](http://developer.android.com/guide/topics/graphics/hardware-accel.html), you can control the hardware acceleration at the following levels: 
* Application
* Activity
* Window
* View

We recommended to disable hardware acceleration in View level only so that Native Video Ads can still be shown properly.

For View Level, you can disable hardware acceleration for an individual view at runtime with the following code:
```java
myView.setLayerType(View.LAYER_TYPE_SOFTWARE, null);
```

# Handling Native Video Ads auto-pause while scroll-off screen
If want to have the auto play or pause function when scroll-on or scroll-off screen can reference the following coding.

If the superview of the banner can use OnScrollListener, the banner need to have the auto play or pause function.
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

Also create a new method to notify HotmobManager for updating banner position:
```java
    private void updateBannerPosition(){
        HotmobManager.updateBannerPosition(this.getActivity());
    }
```

# Avoid audio source overlapping
Hotmob Native Video Ads can play the Video Ads with sound playing. When there is other audio source playing sound, the sounds from Native Video Ads and the audio source will be overlapped.

When Native Video Ads need to play sound or stop play sound the following callback will fired. Affiliate should pause audio streaming in your application.

Hotmob SDK provides two callback methods for handling sound overlapping

```hotmobBannerIsReadyChangeSoundSettings(boolean isSoundEnable)``` - Called when the sound settings of video banner or popup changes.

```java
@Override
public void hotmobBannerIsReadyChangeSoundSettings(boolean isSoundEnable) {
    // Add your implementation here.
}
```

```hotmobBannerIsChangeToFullscreenMode(boolean isChangeToFullscreenMode)``` - Called when the video banner or popup entered or dismiss fullscreen mode.

```java
@Override
public void hotmobBannerIsChangeToFullscreenMode(boolean isChangeToFullscreenMode) {
    // Add your implementation here.
}
```

If there is any question on this part. Please contact us.