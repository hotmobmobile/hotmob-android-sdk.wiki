Hotmob SDK Location Module is a passive feature that will only run when location permission is granted. There will be no location information received in Hotmob server if there is no permission.

## Required Permission
Hotmob SDK Location Module requires the following permissions:
```xml
<!-- Choose any one or both -->
<uses-permission android:name="android.permission.ACCESS_FINE_LOCATION" />
<uses-permission android:name="android.permission.ACCESS_COARSE_LOCATION" />
```
For Android 5 or above, it is required to grant run-time permission before the permission is really enabled. 