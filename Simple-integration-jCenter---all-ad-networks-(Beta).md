1.Add lines below to your dependencies:
```xml
compile 'com.flymob:FlyMobSdk:1.5.6'
//Admob
//You should compile your app against the Google Play Services Library in order to use
//the Android Advertising ID instead of the device ID, as required by Google.
compile 'com.google.android.gms:play-services-ads:8.4.0'

//MoPub
compile('com.mopub:mopub-sdk:4.5.1@aar') {
   transitive = true
}
//Amazon
compile 'com.amazon.android:mobile-ads:5.+'
```

2..Download UnityAds.aar sdk
[here](https://github.com/Flymob/Android-SDK/tree/master/third%20party%20libraries), add it to your project.

That's all you need.

**Note:** FlyMob Sdk includes classes of: Facebook, AppLovin, Chartboost, InMobi, Avocarot, Adcolony, Vungle. So remove any dependences on these ad networks, if you have them in your project to avoid conflicts.