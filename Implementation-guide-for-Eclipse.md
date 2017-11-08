### Introduction

This guides shows you how to install Hotmob Android SDK into your project.

### Prerequisites

* Running Eclipse IDE (Eclipse Luna is recommended)
* Developing for Android level 15 or higher

### Installation

Before installation, you need to request the latest HotmobSDK module from Hotmob. The module is not opened for public due to the deprecation of Eclipse support.

#### Install Hotmob SDK

1.) Download and extract Hotmob Android SDK

2.) Import the SDK project in “project” folder into Eclipse

* Go to “File”, “New”, “Other”. Choose “Android”, “Android Project from Existing Code”.

![Import the Library](http://download.hot-mob.com/hotmob_android_sdk_integration_eclipse_1.png?_=22199)

* Select “project”, “Hotmob_Android_SDK_4″ as the root directory

![Select the porject](http://download.hot-mob.com/hotmob_android_sdk_integration_eclipse_2.png?_=32412)

* Tick on the project, and then press “Finish”. You will see the project was imported into Eclipse.

3.) Put the “hotmob” folder inside “assets” folder into “assets” folder of your project

4.) Add the imported SDK project into your application project as a Library

* Move the mouse on your project. Right click and choose “Properties”

![Update the project properties](http://download.hot-mob.com/hotmob_android_sdk_integration_eclipse_3.png?_=2186)

* In Properties window, choose “Android”. 

* Move to the bottom of the Properties window and press “Add”. In the “Project Selection” window,  choose the Hotmob SDK Library project and press “OK”.

![Add Hotmob SDK project into the project as library](http://download.hot-mob.com/hotmob_android_sdk_integration_eclipse_4.png?_=029576)

* You will see the Hotmob SDK library project is added into Library. Press “Apply” or “OK” to save the setting.

![Final project properties](http://download.hot-mob.com/hotmob_android_sdk_integration_eclipse_5.png?_=13579)

#### Modify Manifest XML

Open AndroidManifest.xml from your project. Add the following lines inside the <manifest> tag of the manifest:

``` xml
<uses-permission android:name="android.permission.INTERNET" />
<uses-permission android:name="android.permission.ACCESS_NETWORK_STATE" />
<uses-permission android:name="android.permission.ACCESS_WIFI_STATE" />
```

And add the following lines inside the <application> tag of the manifest:

```xml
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
     android:screenOrientation="user"
     android:theme="@android:style/Theme.Translucent.NoTitleBar" />
<activity
     android:name="com.hotmob.sdk.video.activity.HotmobVideoPlayerActivity"
     android:configChanges="keyboardHidden|orientation|screenSize"
     android:launchMode="singleTop"
     android:screenOrientation="sensor"
     android:theme="@android:style/Theme.Translucent.NoTitleBar.Fullscreen" />
```

#### Dependencies Required

Make sure your project includes the following dependencies for HotmobSDK to work properly.

com.google.android.gms:play-services-ads:11.4.2 or above

com.squareup.retrofit2:retrofit:2.3.0 or above

com.squareup.retrofit2:converter-gson:2.3.0 or above

com.squareup.okhttp3:logging-interceptor:3.4.1 or above