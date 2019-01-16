There are some cases that cannot use normal reload implementation listed above. The solution for some known cases are discrubed below.

* [ViewPager](#viewpager)
* [Fragment Transaction using "Add"](#fragment-transaction-using-add)
* [Page Transition for Deep Link](#page-transition-for-deep-link)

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
Please take a look at the [suggested implementation TBC](TBC).

## Fragment Transaction using "Add"
When using "add" for Fragment transaction, `onResume()` will not run when user is back to the previous page. In this case, both `loadAd()` for manual reload and `setCurrentPage()` for auto reload will not run and thus Banner cannot reload.

#### Manual Reload
The Activity holding the Fragments needs to notify or call Banner in the child view to reload when user goes back to previous page.

#### Auto Reload
The Activity holding the Fragments needs to get back the "previous page" and set it to HotmobReloadManager for Banner reloading.
* You can use page name as String and track for page changing and put the correct page name to HotmobReloadManager.
* You can give tag to Fragments and retrieve Fragments by the tag to get back the "previous Fragment" and set it to HotmobReloadManager.

Please take a look at the [suggested solution TBC](TBC) which is using counter as tag.

## Page Transition for Deep Link
Below is one example that demonstrates false Banner reload when reacting to deep link:

Both Page A, Page B and Page C have Banners.
When Banner in Page B triggers a deep link to Page C, Page B will close and Page A will open Page C after that.
* Current view layer: Page A -> Page B -> User
* Final view layer: Page A -> Page C -> User
1. Page B Banner clicks by user.
2. Page B closes.
3. Page A `onResume()` triggers because Page B is closed.
4. Page A starts Page C.
5. Page C shows.

In step 3, Banner in Page A may reload if `setCurrectPage()` is called in `onResume()`. This reload is a false reload as Page A is not the final destination and the Banner in Page A may not be able to show to user as Page C is soon overlapping Page A.

#### Manual Reload
Block or remove the Banner call in step 3.

#### Auto Reload
Disable SDK auto reload feature when doing the transition and enable it back after Page C shows so that Banner reload in step 3 can be blocked.

---

*Please try out the demo project and read the suggested implementation for more cases which may suit you.*