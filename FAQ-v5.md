# When should a Banner to be destroyed?
It is recommended to destroy a Banner when the related Activity/Fragment is destroying (`onDestroy`). 

# How to mute Hotmob video ad programmatically?
HotmobBanner has a function `muteVideo()` to mute the video ad content.

# It is not accepted to show Interstitial when receiving app link / deep link from other app.
Call `HotmobReloadManager.instance.disableResumeInterstitialOnce()` in `onCreate()` of the Activity receiving the deep link intent.

# It is not accepted to show Interstitial when going to select photo from image gallery and go back to app.
Call `HotmobReloadManager.instance.disableResumeInterstitialOnce()` right before going to image gallery.