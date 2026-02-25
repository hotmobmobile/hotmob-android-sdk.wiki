It is highly recommended to integrate SDK with the new integration guide to fully benefit from the new SDK API design. The followings are the simplest way to upgrade to the latest SDK v6.0.3 from v6 with fewest code change.

## Steps of Migration

### Change Java version to 17:
```groovy
compileOptions {
  	sourceCompatibility JavaVersion.VERSION_17
  	targetCompatibility JavaVersion.VERSION_17
}
kotlin {
  	jvmToolchain(17)
}
```

### Change Google Play Service Ads dependency version to 25.0.0
```groovy
// May use the latest version
implementation 'com.google.android.gms:play-services-ads:25.0.0'
```

### Resolve R.layout.hotmob_ad_viewholder
Change from
```kotlin
LayoutInflater.from(context).inflate(R.layout.hotmob_ad_viewholder, parent, false)
```
to
```kotlin
LayoutInflater.from(context).inflate(com.hotmob.sdk.R.layout.hotmob_ad_viewholder, parent, false)
```



