# Additional Handling for Layout Misalignment in Native Video Banner Fullscreen Mode

If you found the following layout misalignment in Native Video Banner fullscreen mode, you should do the following additional implementation:  
![](http://download.hot-mob.com/Screenshot_20160822-195037.png)
![](http://download.hot-mob.com/Screenshot_20160822-195210.png)

1.) In the HotmobManagerListener object for banner, add the following codes:
```java
@Override
public void hotmobBannerIsChangeToFullscreenMode(boolean isChangeToFullscreenMode) {
    if (isChangeToFullscreenMode) {
        final Handler handler = new Handler();
        handler.postDelayed(new Runnable() {
            @Override
            public void run() {
                ViewGroup rootView = (ViewGroup)activity.getWindow().getDecorView().getRootView();
                FrameLayout contentLayout = (FrameLayout)rootView.findViewById(android.R.id.content);

                for (int i = 0; i < contentLayout.getChildCount(); i++) {
                    View subviewLevel1 = contentLayout.getChildAt(i);

                    if (subviewLevel1.getClass().equals(RelativeLayout.class)) {
                        for (int j = 0; j < ((RelativeLayout)subviewLevel1).getChildCount(); j++) {
                            View subviewLevel2 = ((RelativeLayout)subviewLevel1).getChildAt(j);

                            try {
                                if (subviewLevel2.getClass().equals(Class.forName("com.hotmob.sdk.core.view.HotmobVideoView"))) {
                                    contentLayout.removeView(subviewLevel1);
                                    activity.getWindow().addContentView(subviewLevel1, new RelativeLayout.LayoutParams(RelativeLayout.LayoutParams.MATCH_PARENT, RelativeLayout.LayoutParams.MATCH_PARENT));
                                }
                            } catch (ClassNotFoundException e) {
                                e.printStackTrace();
                            }
                        }
                    }
                }
            }
        }, 100);
    }
}
```
2.) Build and run the application again.

The expected result will be shown as below:  
![](http://download.hot-mob.com/Screenshot_20160822-201414.png)

# Handling of NoClassDefFound exception after integrating Hotmob Android SDK v4.1.2 into Eclipse project

If NoClassDefFound exception found after integrating Hotmob Android SDK v4.1.2 into Eclipse project, please make the following changes:

1.) Open AndroidManifest.xml of Hotmob_Android_SDK_4 project.  
2.) In the XML, change the package from “com.hotmob.android.sdk” to “com.hotmob.sdk” 

i.e. From:
```xml
<manifest xmlns:android="http://schemas.android.com/apk/res/android"
    package="com.hotmob.android.sdk"
    android:versionCode="1"
    android:versionName="1.0" >
```
To:
```xml
<manifest xmlns:android="http://schemas.android.com/apk/res/android"
    package="com.hotmob.sdk"
    android:versionCode="1"
    android:versionName="1.0" >
```
3.) Build and run the application again.

# Preventing reload activity when change orientation of Native Video Ads Banner and Instant Video Popup

1.) In the AndroidManifest.xml of your project, find the ```<activity>``` tag of the activities you created.  
2.) In those ```<activity>``` tag, add ```android:configChanges="keyboardHidden|orientation|screenSize"``` into ```<activity>``` tag.

i.e. From:
```xml
<activity
    android:name=".HotmobDemoMainActivity"
    android:label="@string/title_activity_main"
    android:screenOrientation="portrait" />
```
To:
```xml
<activity
    android:name=".HotmobDemoMainActivity"
    android:label="@string/title_activity_main"
    android:configChanges="keyboardHidden|orientation|screenSize"
    android:screenOrientation="portrait" />
```

# Back button not working properly when Video Ads in fullscreen (not backing to app)
Override the onBackPressed method as below in your Activity:
```java
@Override
    public void onBackPressed() {
        if (HotmobManager.isHotmobBannerOverlappedOnWindow(this) || HotmobHandler.getInstance(this).hotmobBackButtonPressed()) {
             HotmobHandler.getInstance(this).onBackPressed();
        } else {
            super.onBackPressed();
        }
    }
```

# How to mute a video ad before starting my own audio channel?
Broadcast this Hotmob notification to mute all unmute video ads.
```java
Intent intent = new Intent("kHotmobVideoAdsBannerShouldMuteNotification");
LocalBroadcastManager.getInstance(context).sendBroadcast(intent);
```