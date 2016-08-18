# Getting Started
This document describes the detailed process of integrating the Hotmob SDK with your mobile application. If you have any questions, don't hesitate to email us at sdk.support@hot-mob.com

Here are the basic integration steps:  
1. Download the Hotmob SDK  
2. Add the SDK into your project.  
3. Create and enable banner and/or popup ads.  

If you implement Hotmob Android SDK into an Eclipse project. Please refer to [Implementation guide for Eclipse](Implementation-guide-for-Eclipse/).

# Download the Hotmob Android SDK
The current version of the SDK is v4.1.4.
Download the latest SDK [here](https://github.com/hotmobmobile/hotmob-android-sdk/archive/master.zip).

# Integrate Hotmob Android SDK in Activity-based Application

1.) Import the SDK into project

2.) Modify Manifest XML
Open AndroidManifest.xml from your project. Add the following lines inside the <manifest> tag of the manifest:
```xml
<uses-permission android:name="android.permission.INTERNET" />
<uses-permission android:name="android.permission.ACCESS_NETWORK_STATE" />
<uses-permission android:name="android.permission.ACCESS_WIFI_STATE" />
```
And add the following lines inside the ```<application>``` tag of the manifest:
```xml
<meta-data
    android:name="com.google.android.gms.version"
    android:value="@integer/google_play_services_version" />

<activity
    android:name="com.hotmob.sdk.core.activity.HotmobPopupActivity"
    android:configChanges="keyboardHidden|orientation|screenSize"
    android:theme="@android:style/Theme.Translucent.NoTitleBar" />
<activity
    android:name="com.hotmob.sdk.inapp.activity.HotmobBrowserActivity"
    android:configChanges="keyboardHidden|orientation|screenSize"
    android:launchMode="singleTop"
    android:theme="@android:style/Theme.Translucent.NoTitleBar" />
<activity
    android:name="com.hotmob.sdk.video.activity.HotmobVideoAdsActivity"
    android:configChanges="keyboardHidden|orientation|screenSize"
    android:screenOrientation="sensor"
    android:theme="@android:style/Theme.Translucent.NoTitleBar.Fullscreen" />
<activity
    android:name="com.hotmob.sdk.video.activity.HotmobVideoPlayerActivity"
    android:configChanges="keyboardHidden|orientation|screenSize"
    android:launchMode="singleTop"
    android:screenOrientation="sensor"
    android:theme="@android:style/Theme.Translucent.NoTitleBar.Fullscreen" />
```
3.) Override the BaseActivity and extent the BaseActivity on **All Activity in the Project**. Please note that when affiliate using third-party library as BaseActivity also need to follow this guideline to modify the Library.

```java
public class BaseActivity extends Activity{
    @Override
    protected void onStart() {
        super.onStart();

        HotmobHandler.getInstance(this).onStart();
    }
    @Override
    protected void onStop() {
        super.onStop();

        HotmobHandler.getInstance(this).onStop();
    }

    @Override
    public void onBackPressed() {
        if (!HotmobHandler.getInstance(this).hotmobBackButtonPressed()){
            super.onBackPressed();
        }else {
            HotmobHandler.getInstance(this).onBackPressed();
        }
    }

    @Override
    protected void onResume() {
        super.onResume();

        HotmobHandler.getInstance(this).onResume();
    }

    @Override
    protected void onPause() {
        super.onPause();

        HotmobHandler.getInstance(this).onPause();
    }
}
```

# Integrate Hotmob Android SDK in Fragment-based Application

If your application is in Fragment-based, you should refer to [Integrate the Hotmob Android SDK in Activity-based Application](https://github.com/hotmobmobile/hotmob-android-sdk/wiki/Getting-Started#integrate-hotmob-android-sdk-in-activity-based-application) first. And then integrate the following additional steps:

1.) Add ```HotmobManager.setCurrentFragment(this);``` before the place ```HotmobBanner.getBanner()``` called.  
If the Fragment does not contain ```HotmobBanner.getBanner()```, add ```HotmobManager.setCurrentFragment(this);``` into ```onCreateView()``` of the Fragment.

2.) Add ```HotmobHandler.getInstance(this.getActivity()).onFragmentViewCreated();``` after the place ```HotmobBanner.getBanner()``` called.
If the Fragment does not contain ```HotmobBanner.getBanner()```, add ```HotmobHandler.getInstance(this.getActivity()).onFragmentViewCreated();``` into ```onActivityCreated``` of the Fragment.

```java
public class BaseFragment extends Fragment{
    @Override
    public View onCreateView(LayoutInflater inflater, ViewGroup container, Bundle savedInstanceState) {
        HotmobManager.setCurrentFragment(this);
        
        return super.onCreateView(inflater, container, savedInstanceState);
    }

    @Override
    public void onActivityCreated(Bundle savedInstanceState) {
        super.onActivityCreated(savedInstanceState);

        HotmobManager.getBanner(this, listener, HotmobManager.getScreenWidth(this.getActivity()), identifier, adCode);

        HotmobHandler.getInstance(this.getActivity()).onFragmentViewCreated();
    }
}
```

When affiliate using third-party library as BaseFragment please following the above guideline to modify the Library.