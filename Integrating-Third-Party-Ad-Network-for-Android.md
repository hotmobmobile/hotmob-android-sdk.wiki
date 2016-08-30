# Integrating Third Party Ad Network for Android
This document describes the detail process of integrating the Third Party Ad Network with Hotmob Banner and/or Popup support.

We currently only support Google DFP (DoubleClick For Publisher) Mediation at the current release.

# Prerequisites
* Integrated Hotmob Android SDK into your application project.  
* Please contact Hotmob to obtain corresponding Ad Code for your integration.

# Sample Code
You can get the sample code from [here](https://github.com/hotmobmobile/hotmob-android-sdk/archive/master.zip).

# Google DFP Mediation Banner Integration
1. Integrate [Google DFP banner](https://developers.google.com/mobile-ads-sdk/docs/dfp/android) into your project.
2. [Add Hotmob Android SDK](https://github.com/hotmobmobile/hotmob-android-sdk/wiki/Getting-Started) into your project.
3. Go to Google DFP control panel, go to “Inventory” and create Ad Unit on DFP  
  * Choose “Smart Banner” for “Size”  
  * After created ad unit, get the ad unit id from “Generate Tag”.  
4. Go to “Orders”, and create a new order.  
  * Use the ad unit created in step 1  
  * The inventory size should set to 320 x 50.  
5. Go to the order you have just created, and create a new line item.  
  * The inventory size should set to 320 x 50.  
  * Add the ad unit created in step 1 into targeting.  
6. Go to the line item you have just created, and create a new creative.  
  * Choose “SDK Mediation” at the first page.  
7. At the next page, fill in the following information:  
  * Name: [Any name you decided]  
  * Location data: Inactive  
  * Network timeout: [You can set any network timeout in milliseconds.]  
  * Ad networks:
    * Select network: Custom Event
    * Parameter: adCode=[adCode provided by Hotmob]
    * Label: [Leave blank]
    * Class Name: com.hotmob.mediation.HotmobCustomEventBanner
  * Orientation: Any
  * Custom fields: [Leave it empty]  
  ![](http://download.hot-mob.com/Screen%20Shot%202016-08-04%20at%203.17.20%20PM.png)
8. Once the creative was created and and activated, the order will become in ready state. You need to wait for around 24 hours until the order was changed to delivering state.  
After the order was changed to delivering state, you can see the result of mediation.

# Google DFP Mediation Popup Integration
1. Integrate [Google DFP Popup](https://developers.google.com/mobile-ads-sdk/docs/dfp/android/interstitial) into your project.
2. Integrate Hotmob Android SDK into your project.
3. In DFP control panel, go to “Inventory” and create Ad Unit on DFP  
  * Choose “Smart Banner” for “Size”  
  * After created ad unit, get the ad unit id from “Generate Tag”.  
4. Go to “Orders”, and create a new order.  
  * Use the ad unit created in step 1  
  * The inventory size should set to 320 x 480.  
5. Go to the order you have just created, and create a new line item.  
  * The inventory size should set to 320 x 480.  
  * Add the ad unit created in step 1 into targeting.  
6. Go to the line item you have just created, and create a new creative.  
  * Choose “SDK Mediation” at the first page.  
7. At the next page, fill in the following information:  
  * Name: [Any name you decided]  
  * Location data: Inactive  
  * Network timeout: [You can set any network timeout in milliseconds.]  
  * Ad networks:
    * Select network: Custom Event
    * Parameter: adCode=[adCode provided by Hotmob]
    * Label: [Leave blank]
    * Class Name: com.hotmob.mediation.HotmobCustomEventInterstitial
  * Orientation: Any
  * Custom fields: [Leave it empty]  
  ![](http://download.hot-mob.com/Screen%20Shot%202016-08-04%20at%203.11.59%20PM.png)
8. Once the creative was created and and activated, the order will become in ready state. You need to wait for around 24 hours until the order was changed to delivering state.  
After the order was changed to delivering state, you can see the result of mediation.

# Handling on fixed size banner
If there is at least one banner requires fixed width, you must add the following line before calling Google Ads:
```java
HotmobCustomEventBanner.bannerWidth = width;
```
where `width` represents the banner width in float value.

If the banner need to display with screen width, you should set the width value to 0:
```java
HotmobCustomEventBanner.bannerWidth = 0;
```

Code Fragment:  
```java
    // Set fixed width banner
    DisplayMetrics displayMetrics = this.getActivity().getResources().getDisplayMetrics();
    HotmobCustomEventBanner.bannerWidth = 320.0f * displayMetrics.density;

    AdListener mAdListener = new AdListener() {
        ...
    };
    mAdView.setAdListener(mAdListener);

    PublisherAdRequest adRequest = new PublisherAdRequest.Builder().build();
    mAdView.loadAd(adRequest);
```

# Handling on Native Video Banner & Instant Video Popup
## Handling of disable hardware acceleration for a specified view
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

## Handling Native Video Ads auto-pause while scroll-off screen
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

Also create a new method to send broadcast message to Hotmob SDK for updating banner position:
```java
    private void updateBannerPosition(){
        Intent intent = new Intent(HotmobManager.HotmobVideoPlayerBannerPositionNotification);
        LocalBroadcastManager.getInstance(this.getActivity().getApplicationContext()).sendBroadcast(intent);
    }
```

## Avoid audio source overlapping
Hotmob Native Video Ads can play the Video Ads with sound playing. When there is other audio source playing sound, the sounds from Native Video Ads and the audio source will be overlapped.

When Native Video Ads need to play sound or stop play sound the following callback will fired. Affiliate should pause audio streaming in your application.

Here is the guideline for adding sound handling into your application:

1.) Create ```createLocalBroadcastReceiver()``` method to create a local broadcast receiver.
```java
    private void createLocalBroadcastReceiver() {
        IntentFilter filter = new IntentFilter(HotmobManager.HotmobVideoPlayerExpandFullscreenNotification);
        filter.addAction(HotmobManager.HotmobVideoPlayerCollapseFullscreenNotification);

        if (mBroadcastReceiver == null) {
            mBroadcastReceiver = new BroadcastReceiver() {
                @Override
                public void onReceive(Context context, Intent intent) {
                    String actionName = intent.getAction();
                    if (actionName.equals(HotmobManager.HotmobVideoPlayerExpandFullscreenNotification)) {
                        // Add implementation to pause your video
                    } else if (actionName.equals(HotmobManager.HotmobVideoPlayerCollapseFullscreenNotification)) {
                        // Add implementation to resume playing your video
                    }
                }
            };
        }

        LocalBroadcastManager.getInstance(this.getActivity().getApplicationContext()).registerReceiver(mBroadcastReceiver, filter);

    }
```

2.) At ```onResume()```, call ```createLocalBroadcastReceiver()```.

3.) Create ```destroyLocalBroadcastManager()``` to destroy the local broadcast receiver
```java
    private void destroyLocalBroadcastManager() {
        LocalBroadcastManager.getInstance(this.getActivity().getApplicationContext()).unregisterReceiver(mBroadcastReceiver);
        mBroadcastReceiver = null;
    }
```

4.) At ```onPause()```, call ```destroyLocalBroadcastManager()```

# Best Practice
Every app developers should ensure that the Hotmob Banner and Popup must match the following requirements:

1. A correct ad code should be used in every Hotmob Banner / Popup.
2. Banner should be reloaded for the following situations:
  * Changing Tabs
  * Changing page
  * Refresh the page in any ways
  * When Hotmob in-app browser was closed
  * When the app was resumed from background or sleep mode.
3. Avoiding calling the same banner or popup ad code repeatedly in a very short time range.
4. When changing page or tabs, the old banner must be removed / destroyed completely after page transition animation is finished.