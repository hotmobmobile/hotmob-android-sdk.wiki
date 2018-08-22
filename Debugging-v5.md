## FAQs
### How to check for ad double calls / hidden call?
Filter Logcat with `<NETWORK>` to trace all Hotmob SDK network request.
Ad requests are shown as `<NETWORK> getAd() params: ...`. Check the number of ad request against the number of ads that is expected to show on that page.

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
`<NETWORK> getSettings() params: {s=..., app_id=com.hotmob.demo, ostype=2, sdk=2...}`<br />
`<NETWORK> getSettings() request success`

#### Ad Request
`<NETWORK> getAd() params: {sdk=2, k=ad_code_1, i=Banner1...}`<br />
`<NETWORK> getAd() request success with creative id: 1234`

#### Ad Display

##### Interstitial
`[Interstitial] Interstitial1 with adCode: ad_code_1 creative id: 1234, display ad now`
##### Banner
`[Banner] Banner1 with adCode: ad_code_1 creative id: 1234, display ad now`

#### Auto-reloading

##### Set Banner auto-reload
`<RELOAD> set auto reload Banner Banner1 in page 'Page_A'`<br />
`<RELOAD> 'Page_A' now has 1 Banner(s)`

##### Change Page
`<RELOAD> setCurrentPage(Page_B)`<br />
`<RELOAD> Page change: Page_A -> Page_B`<br />
`<RELOAD> Hide 'Page_A' banners`<br />
`<RELOAD> Hide Banner1`<br />
`<RELOAD> Reload 'Page_B' banners`<br />
`<RELOAD> Reload Banner2`

#### Data Collection
`<DATA> Capture Event: event_A - {param1=ABC, ...}`<br />
`<NETWORK> dataCollection() params: {...}`

