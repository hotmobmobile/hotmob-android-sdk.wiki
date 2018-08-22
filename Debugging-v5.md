## FAQs
### How to check for ad double calls / hidden call?
Filter Logcat with `<NETWORK>` to trace all Hotmob SDK network request.
Ad requests are shown as `<NETWORK> getAd() params: ...`. Check the number of ad request against the number of ads that is expected to show on that page.

If there is extra ad request, check the ad code or the identifier parameters in the request to trace which Hotmob object is the source of the calling.

If you are using auto-reload, check for the times of calling `ReloadManager.setCurrentView()` and the show of `<RELOAD> Page change: ...` in Logcat as Hotmob SDK performs auto-reload only when page change is detected.

## SDK Debug Log

|Tag        |Description|
|-----------|-----------|
|`<RELOAD>` |Auto-reload logic|
|`<NETWORK>`|Network requests and results, including ad, settings and data requests|
|`<DATA>`   |Data collections|
|`<VIDEO>`  |Video ad information|
|`<MRAID>`  |HTML ad MRAID events|

### Log Examples
#### Settings Refresh
```
<NETWORK> getSettings() params: {s=..., app_id=com.hotmob.demo, ostype=2, sdk=2...}
<NETWORK> getSettings() request success
```

#### Ad Request
```
<NETWORK> getAd() params: {sdk=2, k=ad_code_1, i=Banner1...}
<NETWORK> getAd() request success with creative id: 1234
```

#### Ad Display

##### Interstitial
```
[Interstitial] Interstitial1 with adCode: ad_code_1 creative id: 1234, display ad now
```
##### Banner
```
[Banner] Banner1 with adCode: ad_code_1 creative id: 1234, display ad now
```

#### Auto-reloading

##### Set Banner auto-reload
```
<RELOAD> set auto reload Banner Banner1 in page 'Page_A'
<RELOAD> 'Page_A' now has 1 Banner(s)
```

##### Change Page
```
<RELOAD> setCurrentPage(Page_B)
<RELOAD> Page change: Page_A -> Page_B
<RELOAD> Hide 'Page_A' banners
<RELOAD> Hide Banner1
<RELOAD> Reload 'Page_B' banners
<RELOAD> Reload Banner2
```

#### Data Collection
```
<DATA> Capture Event: event_A - {param1=ABC, ...}
<NETWORK> dataCollection() params: {...}
```

