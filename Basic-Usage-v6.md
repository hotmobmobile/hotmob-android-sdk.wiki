## Interstitial
### Create an Interstitial
To create an Interstitial instance for Interstitial control:

Kotlin
```kotlin
val interstitial = HotmobInterstitial("IDENTIFIER", "ADCODE")
```
Java
```java
HotmobInterstitial interstitial = new HotmobInterstitial("IDENTIFIER", "ADCODE");
```
It is required to set a unique identifier for all Interstitial for better control of each instance.
You can change the ad code of the interstitial anytime before calling an ad request.

### Set Resume Interstitial
To make an Interstitial appear automatically when app launch or app resume:
Kotlin
```kotlin
val interstitial = HotmobInterstitial("IDENTIFIER", "ADCODE")
HotmobReloadManager.instance.setResumeInterstitial(context, interstitial)
```
Java
```java
HotmobInterstitial interstitial = new HotmobInterstitial("IDENTIFIER", "ADCODE");
HotmobReloadManager.getInstance().setResumeInterstitial(context, interstitial);
```

> See more for Hotmob SDK auto-reload function for resume Interstitial: [**Auto Reload**](https://github.com/hotmobmobile/hotmob-android-sdk/wiki/Ad-Reloading-v5#auto-reload).

### Load an Interstitial
If you need to load an interstitial, call `loadAd(context)` to load an Interstitial:

Kotlin
```kotlin
interstitial.loadAd(context)
```
Java
```java
interstitial.loadAd(context);
```
Hotmob Interstitial will show automatically after successful ad request.
The same Interstitial cannot be loaded again before it is closed by user.
> Call `interstitial.loadAd(context, false)` to not calling Google Ad from this ad call.

## Banner
### Create a Banner
Add `HotmobBanner` in your view:
```xml
<com.hotmob.sdk.ad.HotmobBanner
        android:id="@+id/IDENTIFIER"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        app:adcode="AD_CODE"/>
```
Or create an Banner instance by code:

Kotlin
```kotlin
val banner = HotmobBanner(context)
banner.identifier = "IDENTIFIER"
banner.adCode = "ADCODE"
// Add the Banner view to the Layout holding it
banner.bindToView(bannerContainer)
```
Java
```java
HotmobBanner banner = new HotmobBanner(getContext());
banner.setIdentifier("IDENTIFIER");
banner.setAdCode("ADCODE");
// Add the Banner view to the Layout holding it
banner.bindToView(bannerContainer);
```
It is required to set a unique identifier for all Banner for better control of each instance.
You can change the ad code of the Banner anytime before calling an ad request.

_**It is recommended to insert Banners to each individual page instead of using one Banner instance across different pages.**_

_**The latter breaks SDK's reload handling and you will need to implement Banner reload logic on your own. It is hard to maintain the code and Hotmob Technical Team cannot provide any useful support on your own code.**_

### Load a Banner
By default, Hotmob Banner shall control ad loading and showing itself. There is no need to do the followings.

If you need to load a banner, call `loadAd()` to load a Banner:

Kotlin
```kotlin
banner.loadAd()
```
Java
```java
banner.loadAd();
```
Hotmob Banner will show automatically after successful ad request.

> If you want to use Hotmob SDK auto-reload function for Banner reload, please read section [**Auto Reload**](https://github.com/hotmobmobile/hotmob-android-sdk/wiki/Ad-Reloading-v5#auto-reload).

### Hide a Banner
By default, Hotmob Banner shall control ad loading and showing itself. But there is some cases (e.g. ViewPager) that the Banner cannot reload ad itself. That Banner needs to be hidden when the page it belongs leaves the screen.

Call `hide()` to hide a Banner:

Kotlin
```kotlin
banner.hide()
```
Java
```java
banner.hide();
```
A Banner needs to be hidden before loading another ad.

#### Hide Banner in ViewPager
Hotmob Banner is not able to hide ad automatically inside a ViewPager as it cannot detect the real visibility when the Fragment containing it is moved out of the screen but not killed by system immediately. It is required to call `hide()` when in `setUserVisibleHint()` the Fragment is actually not viewable by user.

Kotlin

```kotlin
override fun onPause() {
	super.onPause()
	banner.hide()
}

override fun onResume() {
	super.onResume()
	banner.loadAd()
}
```

Java

```java
@Override
public void onPause() {
	super.onPause()
    banner.hide();
}

@Override
public void onResume() {
	super.onResume()
    banner.loadAd();
}
```

### Destroy a Banner

A Banner should be destroyed together with the view holding it. Call `destroy()` to destroy a Banner:

Kotlin
```kotlin
banner.destroy()
```
Java
```java
banner.destroy();
```

### Animation
Starting from v5.1.3, Hotmob Banners supports having expand and collapse animation when showing and hiding.

To enable this feature, add `app:animated="true"` to Banners in XML or add the following line:

Kotlin
```kotlin
banner.animated = true
```
Java
```java
banner.setAnimated(true);
```

### RecyclerView
It is recommended to separate Hotmob ad view from original item views by using `itemViewType` in RecyclerView.Adapter. The following example in Kotlin demonstrates how to add Hotmob ad into a RecyclerView.

```kotlin
class MyRecyclerViewAdapter(
    private val values: List<DummyItem>,    // Original data array
    val adMap: Map<Int, HotmobBanner>       // Map storing Hotmob Banner with position index
) : RecyclerView.Adapter<RecyclerView.ViewHolder>() {    // Use [RecyclerView.ViewHolder] to support multiple ViewHolder

    companion object {
        const val NORMAL = 0    // View type, can have more if necessary
        const val AD = 1
    }

    /**
     * @param parent
     * @param viewType
     * @return RecyclerView.ViewHolder <-- Use [RecyclerView.ViewHolder] to support multiple ViewHolder
     */
    override fun onCreateViewHolder(parent: ViewGroup, viewType: Int): RecyclerView.ViewHolder {
        return if (viewType == AD) {
            HotmobAdViewHolder(HotmobAdViewHolder.getAdViewHolderView(parent))  // use Hotmob HotmobAdViewHolder
        } else {
            val view = LayoutInflater.from(parent.context)
                .inflate(R.layout.listitem_dummyitem, parent, false)
            ViewHolder(view)
        }
    }

    /**
     * determine view type by checking ad position on adMap
     * @param position Int
     */
    override fun getItemViewType(position: Int): Int {
        return if (adMap[position] == null)
            NORMAL
        else
            AD
    }

    /**
     * Need to separate ViewHolder logic here
     * @param holder RecyclerView.ViewHolder <-- Use [RecyclerView.ViewHolder] to support multiple ViewHolder
     * @param position Int
     */
    override fun onBindViewHolder(holder: RecyclerView.ViewHolder, position: Int) {
        // calculate number of item shift by adding ads
        var numberOfAdAbove = 0
        adMap.keys.forEach {
            if (it < position)
                numberOfAdAbove++
        }
        val itemType = getItemViewType(position)

        if (itemType == AD) {
            (holder as HotmobAdViewHolder).putAdView(adMap[position]!!)
        } else {
            val item = values[position-numberOfAdAbove]
            (holder as ListItemRecyclerViewAdapter.ViewHolder).idView.text = item.id
            holder.contentView.text = item.content
        }
    }

    override fun getItemCount(): Int = values.size + adMap.size

    inner class ViewHolder(val view: View) : RecyclerView.ViewHolder(view) {
        private val binding = ListitemDummyitemBinding.bind(view)
        val idView: TextView = binding.itemNumber
        val contentView: TextView = binding.content

        override fun toString(): String {
            return super.toString() + " '" + contentView.text + "'"
        }
    }
}
```

### ListView
It is recommended to separate Hotmob ad view from original item views by using `itemViewType` in ArrayAdapter. The following example in Kotlin demonstrates how to add Hotmob ad into a ListView.

```kotlin
class ListItemListViewAdapter (
    context: Context,
    values: List<DummyItem>,             // Original data array
    val adMap: Map<Int, HotmobBanner>    // Map storing Hotmob Banner with position index
) : ArrayAdapter<DummyItem>(context, 0, values) {

    companion object {
        const val NORMAL = 0    // View type, can have more if necessary
        const val AD = 1
    }

    override fun getView(position: Int, convertView: View?, parent: ViewGroup): View {
        val viewType = getItemViewType(position)
        var view = convertView
        if (view == null || view.tag != viewType) {
            view = if (viewType == AD) {
                LayoutInflater.from(context).inflate(R.layout.hotmob_ad_viewholder, parent, false)  // use Hotmob HotmobAdViewHolder
            } else {
                LayoutInflater.from(context).inflate(R.layout.listitem_dummyitem, parent, false)
            }
            view?.tag = viewType
        }
        if (viewType == AD) {
            adMap[position]?.bindToView(view as ViewGroup)
        } else {
            val item = getItem(position)
            val binding = ListitemDummyitemBinding.bind(view!!)
            binding.itemNumber.text = item!!.id
            binding.content.text = item.content
        }
        return view!!
    }

    override fun getItem(position: Int): DummyItem? {
        return if (getItemViewType(position) == AD) {
            null
        } else {
            // calculate number of item shift by adding ads
            var numberOfAdAbove = 0
            adMap.keys.forEach {
                if (it < position)
                    numberOfAdAbove++
            }
            super.getItem(position-numberOfAdAbove)
        }
    }

    /**
     * determine view type by checking ad position on adMap
     * @param position Int
     */
    override fun getItemViewType(position: Int): Int {
        return if (adMap[position] == null)
            NORMAL
        else
            AD
    }

    override fun getCount(): Int {
        return super.getCount() + adMap.size
    }
}
```

## Scrollers
### Header Scroller and Interscroller
Banners on scrollable view (e.g. ListView, RecyclerView, ScrollableView) can be set to support display behaviour as a Header Scroller or an Interscroller. If a Banner is set to support Scrollers, it will display a scroller ad with the corresponding behaviour. If not, that ad will be displayed as normal Banner. Normal Banners are not affected by this settings.

#### RecyclerView
Set the RecyclerView holding the Banner to the Banner's scrollable parent.

Kotlin
```kotlin
banner.scrollableParent = myRecyclerView
```
Java
```java
banner.setScrollableParent(myRecyclerView);
```

#### ListView and ScrollableView
Set the RecyclerView holding the Banner to the Banner's scrollable parent, as well as adding `banner.onScrolled()` to your list OnScrollListener. There are many ways to set scrolling listener to ListView and ScrollableView. One is shown below as an example:

Kotlin
```kotlin
myRecyclerView.setOnScrollListener(object : AbsListView.OnScrollListener {
    override fun onScroll(
        view: AbsListView?, 
        firstVisibleItem: Int, 
        visibleItemCount: Int,
        totalItemCount: Int
    ) {
        banner.onScrolled()
    }

    override fun onScrollStateChanged(view: AbsListView?, scrollState: Int) {
    }
})
```



## Interactive Ad Handling

For supporting interactive ad, the SDK needs to prevent parent view gesture event. Add the following config will makes SDK prevent parent view gesture event

Kotlin

```kotlin
banner.disallowParentTouch = true
```

Java

```java
banner.setDisallowParentTouch(true);
```



## Ad Event Listener

Both **Interstitial** and **Banner** have a bunch of events that can be listened to.

| Event             | Description                              |
| ----------------- | ---------------------------------------- |
| START_LOADING     | Ad starts loading.                       |
| LOADED            | Ad is loaded and is ready to show.       |
| NO_AD             | Ad request returns no ad or error has occurred and the ad will not show. |
| SHOW              | Ad is showing on screen.                 |
| HIDE              | Ad is hidden or closed by user.          |
| CLICK             | Ad is clicked by user.                   |
| VIDEO_MUTE        | The video ad has turn the volume off.    |
| VIDEO_UNMUTE      | The video ad has turn the volume on.     |
| RESIZE            | Ad view has changed its size.            |
| FULL_SCREEN       | Ad is expanding to fullscreen mode.      |
| CLOSE_FULL_SCREEN | Ad is closed from fullscreen mode.       |

You can listen to all ad events by the following code:

Kotlin
```kotlin
interstitial.listener = object : HotmobAdListener {
    override fun onAdEvent(adEvent: HotmobAdEvent) {
        // YOUR CODE HERE
    }
}
```
Java
```java
banner.setListener(new HotmobAdListener() {
    @Override
    public void onAdEvent(@NotNull HotmobAdEvent adEvent) {
        // YOUR CODE HERE
    }
});
```

### Deep Link Event
If your application supports deep link from Hotmob ads, you can listen to those deep link clicks by the following code:

Kotlin
```kotlin
interstitial.deepLinkListener = object : HotmobAdDeepLinkListener {
    override fun onDeepLink(deepLink: String) {
        // YOUR CODE HERE
    }
}
```
Java
```java
banner.setDeepLinkListener(new HotmobAdDeepLinkListener() {
    @Override
    public void onDeepLink(@NotNull String deepLink) {
        // YOUR CODE HERE
    }
});
```

## Floating Banner

### Create a Floating Banner

Add `HotmobFloating` in your view:

```xml
<com.hotmob.sdk.ad.HotmobFloating
        android:id="@+id/IDENTIFIER"
        android:layout_width="match_parent"
        android:layout_height="match_parent"
        android:layout_alignParentBottom="true"
        android:layout_alignParentEnd="true"
        app:identifier="IDENTIFIER"
        app:adcode="AD_CODE" />
```

Or create an Banner instance by code:

Kotlin

```kotlin
val floating = HotmobFloating(getContext())
val params = RelativeLayout.LayoutParams(
  RelativeLayout.LayoutParams.MATCH_PARENT,
  RelativeLayout.LayoutParams.MATCH_PARENT
)
params.addRule(RelativeLayout.ALIGN_PARENT_BOTTOM)
params.addRule(RelativeLayout.ALIGN_PARENT_END)

floating.layoutParams = params
floating.identifier = "IDENTIFIER"
floating.adCode = "ADCODE"
// Add the Banner view to the Layout
floating.bindToView(this.view as ViewGroup)
```

Java

```java
HotmobFloating floating = new HotmobFloating(getContext());
RelativeLayout.LayoutParams params = new RelativeLayout.LayoutParams(
  RelativeLayout.LayoutParams.MATCH_PARENT,
  RelativeLayout.LayoutParams.MATCH_PARENT
);
params.addRule(RelativeLayout.ALIGN_PARENT_BOTTOM);
params.addRule(RelativeLayout.ALIGN_PARENT_END);
floating.setIdentifier("IDENTIFIER");
floating.setAdCode("ADCODE");
// Add the Banner view to the Layout
floating.bindToView(this.view as ViewGroup);
```

It is required to set a unique identifier for all Banner for better control of each instance.
You can change the ad code of the Banner anytime before calling an ad request.

_**It is recommended to insert Banner to each individual page instead of using one Banner instance across different pages.**_

_**The latter breaks SDK's reload handling and you will need to implement Banner reload logic on your own. It is hard to maintain the code and Hotmob Technical Team cannot provide any useful support on your own code.**_

### Load a Floating Banner

By default, Hotmob Bottom Floating Banner shall control ad loading and showing itself. There is no need to do the followings.

If you need to load a banner, call `loadAd()` to load a Banner:

Kotlin

```kotlin
floating.loadAd()
```

Java

```java
floating.loadAd();
```

Hotmob Bottom Floating Banner will show automatically after successful ad request.

> If you want to use Hotmob SDK auto-reload function for Banner reload, please read section [**Auto Reload**](https://github.com/hotmobmobile/hotmob-android-sdk/wiki/Ad-Reloading-v5#auto-reload).

### Hide a Floating Banner

By default, Hotmob Bottom Floating Banner shall control ad loading and showing itself. But there is some cases (e.g. ViewPager) that the Banner cannot reload ad itself. That Banner needs to be hidden when the page it belongs leaves the screen.

Call `hide()` to hide a Banner:

Kotlin

```kotlin
floating.hide()
```

Java

```java
floating.hide();
```

A Banner needs to be hidden before loading another ad.

#### Hide Floating Banner in ViewPager

Hotmob Floating Banner is not able to hide ad automatically inside a ViewPager as it cannot detect the real visibility when the Fragment containing it is moved out of the screen but not killed by system immediately. It is required to call `hide()` when in `onPause()` the Fragment is actually not viewable by user.

Kotlin

```kotlin
override fun onPause() {
	super.onPause()
	floating.hide(false)
}

override fun onResume() {
	super.onResume()
	floating.loadAd()
}
```

Java

```java
@Override
public void onPause() {
	super.onPause()
    floating.hide(false);
}

@Override
public void onResume() {
	super.onResume()
    floating.loadAd();
}
```

### Destroy a Floating Banner

A Banner should be destroyed together with the view holding it. Call `destroy()` to destroy a Banner:

Kotlin

```kotlin
floating.destroy()
```

Java

```java
floating.destroy();
```