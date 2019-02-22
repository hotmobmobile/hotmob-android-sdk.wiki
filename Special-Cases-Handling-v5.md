There are some cases that cannot use normal reload implementation. The solution for some known cases are described below.

> Please be noted that the following solution is only for using `HotmobReloadManager` or calling `loadAd()`, `hide()`. By default, Hotmob Banners control ad loading, showing and reloading itself.

* [ViewPager](#viewpager)
* [Fragment Transaction using "Add"](#fragment-transaction-using-add)

## ViewPager
As Android ViewPager will preload Fragments, there is a different implementation for this situation.

#### Manual Reload
As Fragments will be preloaded, parent view holding the ViewPager is the only view that knows which page is really showing by accessing ViewPager. Write the reload logic in the parent view. The concept is showed below:

Kotlin
```kotlin
viewPager.addOnPageChangeListener(object : ViewPager.OnPageChangeListener {
    override fun onPageSelected(position: Int) {
        fragments[position].loadBanner()    // implement this function in child view to load its Banner 
    }
});

fragments[0].loadBanner()   // call this to show Banner for the first showing child
```
Java
```java
viewPager.addOnPageChangeListener(new ViewPager.OnPageChangeListener() {
    @Override
    public void onPageSelected(int position) {
        fragments[position].loadBanner();    // implement this function in child view to load its Banner 
    }
});

fragments[0].loadBanner();   // call this to show Banner for the first showing child
```

#### Auto Reload
In the parent view of the ViewPager:

Kotlin
```kotlin
viewPager.addOnPageChangeListener(object : ViewPager.OnPageChangeListener {
    override fun onPageSelected(position: Int) {
        // update current page when page changed, this name should be sync in all child
        HotmobReloadManager.instance.setCurrentPage("Page"+(position+1))
    }
});

// set the first page for the first show Fragment. E.g. the 1st page
HotmobReloadManager.instance.setCurrentPage("Page1")
```
Java
```java
viewPager.addOnPageChangeListener(new ViewPager.OnPageChangeListener() {
    @Override
    public void onPageSelected(int position) {
        // update current page when page changed, this name should be sync in all child
        HotmobReloadManager.getInstance().setCurrentPage("Page"+(position+1));
    }
});

// set the first page for the first show Fragment. E.g. the 1st page
HotmobReloadManager.getInstance().setCurrentPage("Page1");
```

## Fragment Transaction using "Add"
When using "add" for Fragment transaction, `onResume()` will not run when user is back to the previous page. In this case, both `loadAd()` for manual reload and `setCurrentPage()` for auto reload will not run and thus Banner cannot reload.

#### Manual Reload
The Activity holding the Fragments needs to notify or call Banner in the child view to reload when user goes back to previous page.

#### Auto Reload
The Activity holding the Fragments needs to get back the "previous page" and set it to HotmobReloadManager for Banner reloading.
* You can use page name as String and track for page changing and put the correct page name to HotmobReloadManager.
* You can give tag to Fragments and retrieve Fragments by the tag to get back the "previous Fragment" and set it to HotmobReloadManager.

---

*Please try out the demo project and read the suggested implementation for more cases which may suit you.*