* [Getting started](https://github.com/Flymob/Android-SDK/wiki#getting-started)
    * [Requirements and Dependencies](https://github.com/Flymob/Android-SDK/wiki#requirements-and-dependencies)
    * [Proguard](https://github.com/Flymob/Android-SDK/wiki#proguard)
* [Integration](https://github.com/Flymob/Android-SDK/wiki#integration)
    * [Gradle (jcenter)](https://github.com/Flymob/Android-SDK/wiki#gradle-jcenter)
    * [Jar integration](https://github.com/Flymob/Android-SDK/wiki#jar-integration)
* [Interstitial](https://github.com/Flymob/Android-SDK/wiki#interstitial)
    * [Mediation Adapters](https://github.com/Flymob/Android-SDK/wiki/Mediation-Adapters)
* [NativeAd](https://github.com/Flymob/Android-SDK/wiki#nativead)


Getting started
=====
Requirements and Dependencies
-----------------------
* Android **2.3.1** (API Version 9) and up;
* Google Play Services, we recommend at least 7.0.0 (You should compile your app against the Google Play Services Library in order to use the Android Advertising ID instead of the device ID, as required by Google. Not using Android Advertising ID may result your submission to the Play Store being **rejected**).

Proguard
-----------------------
If you use proguard, add this to your proguard file:
```xml
# FlyMob
-keep public class com.flymob.sdk.common.** { public *; }

# Facebook
-dontwarn com.facebook.**
-keep public class com.facebook.** { public *; }

# Amazon
-keep class com.amazon.** { *; }
-dontwarn com.amazon.**

# Mopub
-keep public class com.mopub.**
-keepclassmembers class com.mopub.** { public *; }
-keep public class com.mopub.mobileads.* { public *; }
-dontwarn com.mopub.volley.toolbox.**

# Applovin
-keep class com.applovin.** { *; }
-dontwarn com.applovin.**

# Chartboost
-keep class com.chartboost.** { *; }
-dontwarn com.chartboost.**

# Inmobi
-keepattributes SourceFile,LineNumberTable,InnerClasses
-keep class com.inmobi.** { *; }
-dontwarn com.inmobi.**

# Avocarrot
-keep class com.avocarrot.** { *; }
-keepclassmembers class com.avocarrot.** { *; }
-dontwarn com.avocarrot.**
-keep public class * extends android.view.View {
  public <init>(android.content.Context);
  public <init>(android.content.Context, android.util.AttributeSet);
  public <init>(android.content.Context, android.util.AttributeSet, int);
  public void set*(...);
}

# Admob
-keep class com.google.android.gms.ads.** { *; }
-keep public class com.google.ads.mediation.* { public *; }

# Legacy
-keep class org.apache.http.** { *; }
-dontwarn org.apache.http.**
-dontwarn android.net.http.**

# Google Play Services library 9.0.0 only
-dontwarn android.security.NetworkSecurityPolicy
-keep public @com.google.android.gms.common.util.DynamiteApi class * { *; }
```

Integration
=====
Gradle (jcenter)
-----------------------
1.Add lines below to your dependencies:
```xml
compile 'com.flymob:FlyMobSdk:1.5.2'
//Admob
//You should compile your app against the Google Play Services Library in order to use
//the Android Advertising ID instead of the device ID, as required by Google.
compile 'com.google.android.gms:play-services-ads:8.4.0'

//MoPub
compile('com.mopub:mopub-sdk:4.5.1@aar') {
    transitive = true
}
```

2.Download Facebook SDK 
[here](https://github.com/Flymob/Android-SDK/tree/master/third%20party%20libraries), add it to your project.

3.Upgrade your Android Manifest (add all permissions, activities and services):
```xml
<manifest xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:tools="http://schemas.android.com/tools">
    <application>
        <!--AdMob-->
        <activity
            android:name="com.google.android.gms.ads.AdActivity"
            android:configChanges="keyboard|keyboardHidden|orientation|screenLayout|uiMode|screenSize|smallestScreenSize"
            android:theme="@android:style/Theme.Translucent" />
        <!--AdMob end-->

        <!--MoPub-->
        <activity
            android:name="com.mopub.mobileads.MoPubActivity"
            android:configChanges="keyboardHidden|orientation|screenSize" />
        <activity
            android:name="com.mopub.mobileads.MraidActivity"
            android:configChanges="keyboardHidden|orientation|screenSize" />
        <activity
            android:name="com.mopub.common.MoPubBrowser"
            android:configChanges="keyboardHidden|orientation|screenSize" />
        <activity
            android:name="com.mopub.mobileads.MraidVideoPlayerActivity"
            android:configChanges="keyboardHidden|orientation|screenSize" />

        <meta-data
            android:name="com.google.android.gms.version"
            android:value="@integer/google_play_services_version" />
        <!--MoPub end-->

        <!--Facebook-->
        <activity android:name="com.facebook.ads.InterstitialAdActivity"
        android:configChanges="keyboardHidden|orientation|screenSize" />
        <!--Facebook end-->
    </application>
</manifest>
```

Jar integration
-----------------------
1.Get latest sdk and add it to your project (https://github.com/Flymob/Android-SDK/tree/master/lib).

2.Upgrade your Android Manifest (add all permissions, activities and services):
```xml
<manifest xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:tools="http://schemas.android.com/tools">
 
    <uses-permission android:name="android.permission.INTERNET" />
    <uses-permission android:name="android.permission.ACCESS_NETWORK_STATE" />
 
    <uses-permission android:name="android.permission.ACCESS_COARSE_LOCATION" />
    <uses-permission android:name="android.permission.ACCESS_FINE_LOCATION" />
 
    <!--for MRAID store picture-->
    <uses-permission android:name="android.permission.WRITE_EXTERNAL_STORAGE" />
    <!--for MRAID store picture end-->
 
    <uses-feature
        android:name="android.hardware.location"
        android:required="false" />
    <uses-feature
        android:name="android.hardware.location.gps"
        android:required="false" />
    
    <!--Custom permissions with signature level protection do not stop 
    the auto-update from Google Play Store.-->
    <permission
        android:name="${applicationId}.flymob.sdk.broadcast"
        android:label="FlyMob sdk permission"
        android:protectionLevel="signature" />
    <uses-permission android:name="${applicationId}.flymob.sdk.broadcast" />
 
    <!--override facebook min sdk version 11 to our min sdk version-->
    <uses-sdk tools:overrideLibrary="com.facebook.ads" />

    <application>
        <activity
            android:name="com.flymob.sdk.common.ads.interstitial.activity.FlyMobActivity"
            android:configChanges="keyboardHidden|orientation|screenSize" />
        <!--MRAID video-->
        <activity
            android:name="com.flymob.sdk.common.ads.interstitial.activity.FlyMobVideoActivity"
            android:configChanges="keyboardHidden|orientation|screenSize" />
        <!--MRAID video end-->
        <service
            android:name="com.flymob.sdk.common.server.FlyMobService"
            android:exported="false" />
        
        <!--AdMob-->
        <activity
            android:name="com.google.android.gms.ads.AdActivity"
            android:configChanges="keyboard|keyboardHidden|orientation|screenLayout|uiMode|screenSize|smallestScreenSize"
            android:theme="@android:style/Theme.Translucent" />
        <!--AdMob end-->

        <!--MoPub-->
        <activity
            android:name="com.mopub.mobileads.MoPubActivity"
            android:configChanges="keyboardHidden|orientation|screenSize" />
        <activity
            android:name="com.mopub.mobileads.MraidActivity"
            android:configChanges="keyboardHidden|orientation|screenSize" />
        <activity
            android:name="com.mopub.common.MoPubBrowser"
            android:configChanges="keyboardHidden|orientation|screenSize" />
        <activity
            android:name="com.mopub.mobileads.MraidVideoPlayerActivity"
            android:configChanges="keyboardHidden|orientation|screenSize" />

        <meta-data
            android:name="com.google.android.gms.version"
            android:value="@integer/google_play_services_version" />
        <!--MoPub end-->
       
        <!--Facebook-->
        <activity android:name="com.facebook.ads.InterstitialAdActivity"
        android:configChanges="keyboardHidden|orientation|screenSize" />
        <!--Facebook end-->
    </application>
</manifest>
```
**Important:** Replace ${applicationId} by your package name if you are not using gradle.

**Custom permissions with signature level protection do not stop the auto-update from Google Play Store.**

**Note:** ACCESS_COARSE_LOCATION or ACCESS_FINE_LOCATION are only needed if you want the device to automatically send the user's location for targeting (not required).
WRITE_EXTERNAL_STORAGE is only needed for mraid banners, with save picture function (not required).

3.Add Google Play Sevices
Follow the [instructions](https://developers.google.com/android/guides/setup) on the Android Developer Site for setting up Google Play Services. We recommend always using the latest version of Google Play Services.

4.Add MoPub to your project. Follow the [instructions](https://github.com/mopub/mopub-android-sdk/wiki/Getting-Started).

5.Download Facebook SDK 
[here](https://github.com/Flymob/Android-SDK/tree/master/third%20party%20libraries), add it to your project.

6.You can enable detailed logs by setting FlyMob.setDebugMode(true), or creating empty folder **FlyMobSdkLog** in the root of the external storage of the device.

Interstitial
=====
1.The FlyMob SDK provides a custom class, FlyMobInterstitial, that handles fetching and displaying fullscreen interstitial ads.

To ensure a **smooth** experience, you **should pre-fetch** the content **as soon as your Activity is created**, then display it if the fetch was successful.

In the Activity in which you want to show the interstitial ad, declare a FlyMobInterstitial instance variable:
```java
FlyMobInterstitial mFlyMobInterstitial;
```
2.In your Activity’s onCreate() method, instantiate the FlyMobInterstitial using the context and the zoneId (use onCreateView for fragment):
```java
mFlyMobInterstitial = new FlyMobInterstitial(this, YOUR_ZONE_ID/*605778 for example*/);
```
3.Add listener to your FlyMobInterstitial (you can add more than one listener if it is necessary):
```java
mFlyMobInterstitial.addListener(new IFlyMobInterstitialListener() {
    @Override
    public void loaded(FlyMobInterstitial interstitial) {
    }
 
    @Override
    public void failed(FlyMobInterstitial interstitial, FailResponse response) {
       //response.getStatusCode() will be 204 (response.getResponseString() will be "NO FILL"), if there is no ads for the device.
    }
 
    @Override
    public void shown(FlyMobInterstitial interstitial) {
    }
 
    @Override
    public void clicked(FlyMobInterstitial interstitial) {
    }
 
    @Override
    public void closed(FlyMobInterstitial interstitial) {
    }
 
    @Override
    public void expired(FlyMobInterstitial interstitial) {
    }
});
```
4.Now you can display your ad.

Use **load()** to load add. And **show()** for showing it.
You should follow the following steps:

* In your onCreate() method, call **load()** to begin prefetching the ad. It’s **important to fetch interstitial** ad content before you plan to show it, since it often incorporates rich media and may take some time to load. We suggest prefetching when your Activity is first created, but you may also choose to do it based on events in your app, like beginning a game level.
* When you receive load in your listener, you can display your ad. Also you can check if your ad is loaded by **isLoaded()**. If the ad was loaded, but expired by time, you'll receive expired event in your listener.
* You can add logic to the other interstitial lifecycle methods to handle what should happen when your user interacts with the ad.
* Don't forget to call **onDestroy()** on the interstitial in your Activity’s onDestroy method (use onDestroyView for fragment).
* You can enable writing logs by FlyMob.setDebugMode(true). By default it is switched off.

Your completed Activity code should look something like this:
```java
public class InterstitialActivity extends AppCompatActivity {
    Toolbar mToolBar;
    View mButtonLoad;
    View mButtonShow;
    FlyMobInterstitial mFlyMobInterstitial;
    private static final int ZONE_ID = 605778;
 
    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_interstitial);
        mToolBar = (Toolbar) findViewById(R.id.toolbar);
        setSupportActionBar(mToolBar);
 
        mButtonLoad = findViewById(R.id.button_load);
        mButtonShow = findViewById(R.id.button_show);
 
        initInterstitial();
 
        //To ensure a smooth experience, you should pre-fetch the content as soon
        // as your Activity is created, then display it if the fetch was successful.
        loadInterstitial();
 
        mButtonLoad.setOnClickListener(new View.OnClickListener() {
            @Override
            public void onClick(View v) {
                loadInterstitial();
            }
        });
 
        mButtonShow.setOnClickListener(new View.OnClickListener() {
            @Override
            public void onClick(View v) {
                mButtonShow.setEnabled(false);
                if (mFlyMobInterstitial.isLoaded()) {
                    mFlyMobInterstitial.show();
                }
            }
        });
    }
 
    private void loadInterstitial() {
        mButtonShow.setEnabled(false);
        mFlyMobInterstitial.load();
    }
 
    private void initInterstitial() {
        //Some Ad networks need Activity's context, so pass here Activity's context, if it is possible!
        mFlyMobInterstitial = new FlyMobInterstitial(this, ZONE_ID);
        mFlyMobInterstitial.addListener(new IFlyMobInterstitialListener() {
            @Override
            public void loaded(FlyMobInterstitial interstitial) {
                showMessage("loaded");
                mButtonShow.setEnabled(true);
            }
 
            @Override
            public void failed(FlyMobInterstitial interstitial, FailResponse response) {
                showMessage("failed " + response.getResponseString());
            }
 
            @Override
            public void shown(FlyMobInterstitial interstitial) {
                showMessage("shown");
            }
 
            @Override
            public void clicked(FlyMobInterstitial interstitial) {
                showMessage("clicked");
            }
 
            @Override
            public void closed(FlyMobInterstitial interstitial) {
                showMessage("closed");
            }
 
            @Override
            public void expired(FlyMobInterstitial interstitial) {
                showMessage("expired");
                loadInterstitial();
            }
        });
    }
 
    @Override
    protected void onDestroy() {
        if (mFlyMobInterstitial != null) {
            mFlyMobInterstitial.onDestroy();
            mFlyMobInterstitial = null;
        }
        super.onDestroy();
    }
 
    public void showMessage(String message) {
        Toast toast = Toast.makeText(this, message, Toast.LENGTH_SHORT);
        toast.setGravity(Gravity.CENTER_HORIZONTAL | Gravity.BOTTOM, 0, 70);
        toast.show();
    }
}
```
<i>See our sample app code.</i>


NativeAd
=====

1.The FlyMob SDK provides a custom class, FlyMobNativeAd, that handles loading and util functions for native ads.

In the Activity in which you want to show the NativeAd, declare a FlyMobNativeAd instance variable:
```java
FlyMobNativeAd mFlyMobNativeAd;
```
2.Instantiate the FlyMobNativeAd using the context and the zoneId:
```java
//Some Ad networks need Activity's context, so pass here Activity's context, if it is possible!
mFlyMobNativeAd = new FlyMobNativeAd(this, YOUR_ZONE_ID/*613296*/); 
```
3.Add listener to your FlyMobNativeAd (you can add more than one listener if it is necessary):
```java
mFlyMobNativeAd.addListener(new IFlyMobNativeAdListener() {
 
    @Override
    public void loaded(FlyMobNativeAd nativeAd) {
        //now you can display the add
    }
 
    @Override
    public void failed(FlyMobNativeAd nativeAd, FailResponse response) {
       //response.getStatusCode() will be 204 (response.getResponseString() will be "NO FILL"), if there is no ads for the device.
    }
 
    @Override
    public void shown(FlyMobNativeAd nativeAd) {
    }
 
    @Override
    public void clickUrlOpened(FlyMobNativeAd nativeAd) {
    }
 
    @Override
    public void expired(FlyMobNativeAd nativeAd) {
    }

});
```

4.Now you can display your ad.

Use **load()** to load ad. You can set if sdk should **preload** image and icon or not, use **preloadImage(boolean preload)** and **preloadIcon(boolean preload)** before load. By default image and icon are loaded.

When you receive **loaded** in your listener, you can get all the necessary data from your FlyMobNativeAd object.

NativeAd data and how to get it:
* title (String) - use **getTitle()**
* text (String) - use **getText()**
* rating (float) - use **getRating()**
* cta (call to action, String) - use **getCta()**

***
* image (Bitmap - 1200x627)

You can set if sdk should **preload** image or not (depending on your needs and design) use **preloadImage(boolean preload)** to turn on and off preloading. By default it is turned on.

When the Ad is loaded you should use **displayImage(yourImageView)** to display image. Anyway if for some reason you can't use such method, you can get urlString by **getImageUrl()** (don't forget to set **preloadImage(false)** in this case). 

We recommend always use **displayImage**. 

**displayImage** asynchronously load image and cash it in memory even if **preloadImage** is set to false.

***
* icon (Bimap - 80x80)

You can set if sdk should preload icon or not (depending on your needs and design) use **preloadIcon(boolean preload)** to turn on and off preloading. By default it is turned on.

When the Ad is loaded you should use **displayImage(yourImageView)** to display icon. Anyway if for some reason you can't use such method, you can get urlString by **getIconUrl()** (don't forget to set **preloadIcon(false)** in this case). 

We recommend always use **displayImage**. 

**displayIcon** asynchronously load icon and cash it in memory even if **preloadIcon** is set to false.
***

5.In order to enable handle the impression and the click automatically you must register the ad's view with the FlyMobNativeAd instance. You should call **registerView(View)**.

If you use ListView, GridView, RecyclerView or any other design, where you want to show one add more than one time on the screen, you should call **registerView** for every container (see sample app).

If you you re-use the view to show different ads, make sure to call **unregisterView** before registering the same view with a different instance of FlyMobNativeAd (see sample app).

***
**IMPORTANT:** 
If your NativeAd container will not be registered by **registerView**, ad impression will not be counted. (It is thought that ad was shown, if it was on the screen at least 1 second).
***
6.Don't forget to call **onDestroy()** on the NativeAd in your Activity’s onDestroy method (use onDestroyView for fragment).

Your completed code for displaying ad, can look something like this:
```java
...	
        @Override
        public void loaded(FlyMobNativeAd nativeAd) {
            ToastHelper.showToast(NativeAdActivity.this, "loaded");
        LayoutInflater layoutInflater = LayoutInflater.from(NativeAdActivity.this);
        ViewGroup nativeAdView = (ViewGroup) layoutInflater.inflate(R.layout.native_ad, null);
        TextView title = (TextView) nativeAdView.findViewById(R.id.title);
        TextView text = (TextView) nativeAdView.findViewById(R.id.text);
        TextView rating = (TextView) nativeAdView.findViewById(R.id.rating);
        Button openUrlButton = (Button) nativeAdView.findViewById(R.id.button_open_url);
        ImageView icon = (ImageView) nativeAdView.findViewById(R.id.icon);
        ImageView image = (ImageView) nativeAdView.findViewById(R.id.image);

        title.setText(mFlyMobNativeAd.getTitle());
        text.setText(mFlyMobNativeAd.getText());
        rating.setText(String.format(getString(R.string.rating), mFlyMobNativeAd.getRating()));
        openUrlButton.setText(mFlyMobNativeAd.getCta());

        mFlyMobNativeAd.displayIcon(icon);
        mFlyMobNativeAd.displayImage(image);

        //If you don't call registerView, impression and click will not work!
        mFlyMobNativeAd.registerView(openUrlButton);
        mFlyMobNativeAd.registerView(image);

        mNativeAdPlace.removeAllViews();
        mNativeAdPlace.addView(nativeAdView, new FrameLayout.LayoutParams(
                FrameLayout.LayoutParams.MATCH_PARENT, FrameLayout.LayoutParams.WRAP_CONTENT));
        }
...
```
<i>See our sample app code.</i>