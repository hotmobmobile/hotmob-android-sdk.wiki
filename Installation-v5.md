## Android Studio

### Add Hotmob repositories in your project gradle
```groovy
repositories {
    maven {
        credentials {
            username <HOTMOB_PROVIDED_USERNAME>
            password <HOTMOB_PROVIDED_PASSWORD>
        }
        url "http://sdk.hot-mob.com/artifactory/libs-release-local"
    }
}
```
You need to request for unique credentials for Hotmob repositories per application.

### Import HotmobSDK dependency
```groovy
dependencies {
    implementation 'com.hotmob.sdk:hotmob_android_sdk:5.4.0'
}
```

### Add Compile Options
```groovy
compileOptions {
    sourceCompatibility JavaVersion.VERSION_1_8
    targetCompatibility JavaVersion.VERSION_1_8
}
```

### Import Google Play Service Ads dependencies
```groovy
// May use the latest version
implementation 'com.google.android.gms:play-services-ads:20.0.0'
```

Add the following Meta-data inside `<application>` in AndroidManifest.xml
```xml
<meta-data
    android:name="com.google.android.gms.ads.AD_MANAGER_APP"
    android:value="true"/>
```

If you have an AdMob aacount, add these lines:
```xml
<!-- Sample AdMob App ID: ca-app-pub-3940256099942544~3347511713 -->
<meta-data
    android:name="com.google.android.gms.ads.APPLICATION_ID"
    android:value="YOUR_ADMOB_APP_ID"/>
```

### Required Permission
Hotmob SDK requires the following permissions:
```xml
<uses-permission android:name="android.permission.INTERNET" />
<uses-permission android:name="android.permission.ACCESS_NETWORK_STATE" />
<uses-permission android:name="android.permission.ACCESS_WIFI_STATE" />
```

### Initiate Hotmob SDK
Put this line in your application in order to start Hotmob SDK:

Kotlin
```kotlin
class MyApplication : Application() {
    override fun onCreate() {
        super.onCreate()
        HotmobSDKApplication().onCreate(this)
        HotmobSettingsManager.debug = true       // Optional for debug
    }
}
```
Java
```java
class MyApplication extends Application {
    public void onCreate() {
        new HotmobSDKApplication().onCreate(this);
        HotmobSettingsManager.setDebug(true);    // Optional for debug
    }
}
```

### ProGuard
Add the followings if Proguard is used:
```
# Google GMS 
-keep public class com.google.android.gms.** { public *; }
-dontwarn com.google.android.gms.**

# Retrofit2 and Okhttp3
-dontwarn okio.**
-dontwarn retrofit2.Platform$Java8

# ProGuard bug (optional)
-optimizations !class/unboxing/enum
```

## Eclipse
Eclipse implementation of Hotmob SDK is no longer supported. HotmobSDK.jar will be provided per request for Eclipse project integration.