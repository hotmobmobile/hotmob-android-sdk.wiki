Starting from v5.2.0, Hotmob SDK support Google ads through Hotmob ad system.

In order to enable Google ads in your app, add these lines in manifests:
```xml
<meta-data
    android:name="com.google.android.gms.ads.AD_MANAGER_APP"
    android:value="true"/>
```

If your ad is on AdMob, add these lines:
```xml
<!-- Sample AdMob App ID: ca-app-pub-3940256099942544~3347511713 -->
<meta-data
    android:name="com.google.android.gms.ads.APPLICATION_ID"
    android:value="YOUR_ADMOB_APP_ID"/>
```