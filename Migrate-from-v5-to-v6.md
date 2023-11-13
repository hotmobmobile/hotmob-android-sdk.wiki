It is highly recommended to integrate SDK with the new integration guide to fully benefit from the new SDK API design. The followings are the simplest way to upgrade to the latest SDK v6 from v5 with fewest code change.

## Assumption
1. The existing implementation is a normal SDK v5 integration using interface:
    1. HotmobSDKApplication
    2. HotmobSettingsManager
    3. HotmobReloadManager
2. The existing implementation provides correct reload behaviour. 

If there is any issue regarding to ad reloading, it is recommended to integrate SDK with the new integration guide.

## Steps of Migration

### Add Google Admob App ID to AndroidManifest.xml
Google Admob Application ID is required in Google Ad SDK in :
```xml
<meta-data
	android:name="com.google.android.gms.ads.APPLICATION_ID"
	android:value="ca-app-pub-3940256099942544~3347511713" />
```



