# Interstitial
|State  |Description|Next State|
|-------|-----------|----------|
|INIT   |Controller initialised without any ad|LOADING: call `.loadAd()`|
|LOADING|Controller is making ad request|LOADED: ad request is done<br />NO_AD: no ad returns|
|LOADED |Controller receives an ad and is going to show it|SHOWING: the ad is rendered and shows on screen in a form of an Activity|
|SHOWING|The ad is on screen|HIDDEN: when user closes the Interstitial or leaves the app|
|HIDDEN |The ad is closed|LOADING: call `.loadAd()`|
|NO_AD  |No ad returns|HIDDEN: Interstitial will immediately change to HIDDEN|
|DESTROY|Controller is destroyed and cannot be used again||

# Banner
|State  |Description|Next State|
|-------|-----------|----------|
|INIT   |Controller initialised without any ad|LOADING: call `.loadAd()`|
|LOADING|Controller is making ad request|LOADED: ad request is done<br />NO_AD: no ad returns|
|LOADED |Controller receives an ad and is going to show it|SHOWING: the ad is rendered and shows on screen in a form of a View|
|SHOWING|The ad is on screen|CLOSE_BY_USER: when user closes the Banner<br />HIDDEN: call `.hide()` or is closed by auto-reload|
|CLOSE_BY_USER|The ad is closed by user tapping on the close button|HIDDEN: call `.hide()` or is closed by auto-reload|
|NO_AD  |No ad returns|HIDDEN: call `.hide()` or is closed by auto-reload|
|HIDDEN |The ad is closed|LOADING: call `.loadAd()`|
|DESTROY|Controller is destroyed and cannot be used again||

> Be noted that both Interstitial and Banner go to LOADING state only when the state is INIT or HIDDEN. For Banner, you must call `.hide()` before loading an new ad when doing manual reloading.