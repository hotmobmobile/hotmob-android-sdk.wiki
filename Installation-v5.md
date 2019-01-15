## Android Studio

### Add Hotmob repositories in your project gradle.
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

### Import HotmobSDK dependency.
```groovy
dependencies {
    compile 'com.hotmob.sdk:hotmob_android_sdk:5.x.x'
}
```

### Initiate Hotmob SDK
Put this line in your application in order to start Hotmob SDK:
```java
// Kotlin
class MyApplication : Application() {
    override fun onCreate() {
        super.onCreate()
        HotmobSDKApplication().onCreate(this)
        HotmobSettingsManager.debug = true       // Optional for debug
    }
}

// Java
class MyApplication extends Application {
    public void onCreate() {
        new HotmobSDKApplication().onCreate(this)
        HotmobSettingsManager.setDebug(true);    // Optional for debug
    }
}
```

## Eclipse
Eclipse implementation of Hotmob SDK is no longer supported. HotmobSDK.jar will be provided per request for Eclipse project integration.