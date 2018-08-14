# Getting Started
This document describes the detailed process of integrating the Hotmob SDK with your mobile application. If you have any questions, don't hesitate to email us at sdk.support@hot-mob.com

Here are the basic integration steps:  
1.) Add Hotmob repositories in your project gradle.
```groovy
repositories {
    maven {
        credentials {
            username <Hotmob_provided_username>
            password <Hotmob_provided_password>
        }
        url "http://sdk.hot-mob.com/artifactory/libs-release-local"
    }
}
```
You need to request for unique credentials for Hotmob repositories per application.

2.) Import HotmobSDK dependency.
```groovy
dependencies {
    compile 'com.hotmob.sdk:hotmob_android_sdk:4.4.0'
}
```

3.) Create and enable banner and/or popup ads.  

If you implement Hotmob Android SDK into an Eclipse project. Please refer to [Implementation guide for Eclipse](Implementation-guide-for-Eclipse/).

# Integrate Hotmob Android SDK in Activity-based Application

Override the BaseActivity and extent the BaseActivity on **All Activity in the Project**. Please note that when affiliate using third-party library as BaseActivity also need to follow this guideline to modify the Library.

```java
public class BaseActivity extends Activity{
    @Override
    protected void onStart() {
        super.onStart();

        HotmobHandler.getInstance(this).onStart();
    }
    @Override
    protected void onStop() {
        super.onStop();

        HotmobHandler.getInstance(this).onStop();
    }

    @Override
    public void onBackPressed() {
        if (!HotmobHandler.getInstance(this).hotmobBackButtonPressed()){
            super.onBackPressed();
        }else {
            HotmobHandler.getInstance(this).onBackPressed();
        }
    }

    @Override
    protected void onResume() {
        super.onResume();

        HotmobHandler.getInstance(this).onResume();
    }

    @Override
    protected void onPause() {
        super.onPause();

        HotmobHandler.getInstance(this).onPause();
    }
}
```

# Integrate Hotmob Android SDK in Fragment-based Application

If your application is in Fragment-based, you should refer to [Integrate the Hotmob Android SDK in Activity-based Application](https://github.com/hotmobmobile/hotmob-android-sdk/wiki/Getting-Started#integrate-hotmob-android-sdk-in-activity-based-application) first. And then integrate the following additional steps:

1.) Add ```HotmobManager.setCurrentFragment(this);``` before the place ```HotmobBanner.getBanner()``` called.  
If the Fragment does not contain ```HotmobBanner.getBanner()```, add ```HotmobManager.setCurrentFragment(this);``` into ```onCreateView()``` of the Fragment.

```java
public class BaseFragment extends Fragment{
    @Override
    public View onCreateView(LayoutInflater inflater, ViewGroup container, Bundle savedInstanceState) {
        HotmobManager.setCurrentFragment(this);
        
        return super.onCreateView(inflater, container, savedInstanceState);
    }

    @Override
    public void onResume() {
        HotmobManager.setCurrentFragment(this);

        super.onResume();
    }
}

...

public class MainFragment extends BaseFragment {
    private View bannerView;
    ...
    public View onCreateView(LayoutInflater inflater, ViewGroup container, Bundle savedInstanceState) {
        super.onCreateView(inflater, container, savedInstanceState);
        bannerView = HotmobManager.getBanner(this, bannerListener, HotmobManager.getScreenWidth(getActivity()), "main_banner", "hotmob_uat_android_image_inapp_banner", false);
    }
}


```

When affiliate using a third-party library as BaseFragment please following the above guideline to modify the Library.