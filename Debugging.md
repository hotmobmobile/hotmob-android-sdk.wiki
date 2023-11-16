## FAQs
### How to check for ad double calls / hidden call?
Filter Logcat with `<NETWORK>` to trace all Hotmob SDK network request.
Ad requests are shown as `<NETWORK> ad request exec() with url: ...`. Check the number of ad request against the number of ads that is expected to show on that page.

If there is extra ad request, check the ad code or the identifier parameters in the request to trace which Hotmob object is the source of the calling.

If you are using auto-reload, check for the times of calling `setCurrentView()` and the show of `<AD_LOAD> Change page [Page A] -> [Page B].` in Logcat as Hotmob SDK performs auto-reload only when page change is detected.

## SDK Debug Log

|Tag        |Description|
|-----------|-----------|
|`<AD_LOAD>`|Ad loading lifecycle and Auto-reload logic|
|`<NETWORK>`|Network requests and results, including ad, settings and data requests|
|`<DATA>`   |Data collections|
|`<VIDEO>`  |Video ad information|
|`<MRAID>`  |HTML ad MRAID events|

### Log Examples

#### Ad Request
```
<NETWORK> ad request exec() with url: https://ad.hot-mob.com/hmapi/v2/, params: {k=hotmob_android_v2_html_internal_popup, i=DeepLinkInterstitial, ...}
<NETWORK> Success with model: 15216
```

#### Ad Display

##### Interstitial
```
<AD_LOAD> [DeepLinkInterstitial] Ad received, start rendering
```
##### Banner
```
<AD_LOAD> [DetailBanner] Ad received, start rendering
```

#### Auto-reloading

##### Set Banner auto-reload
```
<AD_LOAD> Set auto reload with AdView [DetailBanner] on page [DetailPage].
<AD_LOAD> Page [DetailPage] now has 1 ads.
```

##### Change Page
```
<AD_LOAD> Change page [home] -> [dashboard].
<AD_LOAD> Show page [dashboard] banners.
<AD_LOAD> Show banner [Hotmob Ad] on page [dashboard].
<AD_LOAD> Hide page [home] banners.
<AD_LOAD> Hide banner [List Banner 1] on page [home].
<AD_LOAD> Hide banner [List Banner 2] on page [home].
<AD_LOAD> [Hotmob Ad] loadAd() starts now!
<AD_LOAD> [Hotmob Ad] Ad received, start rendering
```

#### Data Collection
```
<DATA> Capture event: test_user_action, with param: enter_page
<NETWORK> exec() with url: https://trk.hot-mob.com/api/v1/, params: {...}
```

