* [Getting started](https://github.com/Flymob/Unity-Plugin/wiki#getting-started)
    * [Requirements and Dependencies](https://github.com/Flymob/Unity-Plugin/wiki#requirements-and-dependencies)
    * [Integration](https://github.com/Flymob/Unity-Plugin/wiki#integration)
* [Interstitial](https://github.com/Flymob/Unity-Plugin/wiki#interstitial)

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
-keep public class com.flymob.sdk.common.** { public *; }
-keep public class com.mopub.mobileads.* { public *; }
```

Integration
=====
gradle (jcenter)
-----------------------
Just add lines below to your dependencies:
```xml
compile 'com.flymob:FlyMobSdk:1.3.2'
//You should compile your app against the Google Play Services Library in order to use
//the Android Advertising ID instead of the device ID, as required by Google.
compile 'com.google.android.gms:play-services-ads:7.0.0'
```

Jar integration
-----------------------
1.Get latest sdk and add it to your project.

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
 
    <permission
        android:name="${applicationId}.flymob.sdk.broadcast"
        android:label="FlyMob sdk permission"
        android:protectionLevel="signature" />
    <uses-permission android:name="${applicationId}.flymob.sdk.broadcast" />
 
 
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
    </application>
</manifest>
```
**Important:** Replace ${applicationId} by your package name if you are not using gradle.

**Note:** ACCESS_COARSE_LOCATION or ACCESS_FINE_LOCATION are only needed if you want the device to automatically send the user's location for targeting.

3.Add Google Play Sevices
Follow the [instructions](https://developers.google.com/android/guides/setup) on the Android Developer Site for setting up Google Play Services. We recommend always using the latest version of Google Play Services.

4.You can enable detailed logs by setting FlyMob.setDebugMode(true), or creating empty folder **FlyMobSdkLog** in the root of the external storage of the device.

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