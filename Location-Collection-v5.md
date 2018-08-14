Hotmob SDK Location Module is a passive feature that will only run when it is activated. There will be no location information received in Hotmob server if there is no coding activating this module.

## Required Permission
Hotmob SDK Location Module requires the following permissions:
```xml
<!-- Choose any one or both -->
<uses-permission android:name="android.permission.ACCESS_FINE_LOCATION" />
<uses-permission android:name="android.permission.ACCESS_COARSE_LOCATION" />
```
For Android 5 or above, it is required to grant run-time permission before the permission is really enabled. 

## Enabling Location Module
Hotmob SDK Location Module will only collect location information when the application is in foreground. To track application's status, we use the same logic as for resume Interstitial.
```java
@Override
protected void onStart() {
    super.onStart();
    LocationManager.activityOnStart(this);
}

@Override
protected void onStop() {
    super.onStop();
    LocationManager.activityOnStop();
}
```