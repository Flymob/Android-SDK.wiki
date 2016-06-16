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