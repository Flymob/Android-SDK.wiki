1.Add lines below to your dependencies:
```xml
compile 'com.flymob:FlyMobSdk:2.0.0'
//Admob
//You should compile your app against the Google Play Services Library in order to use
//the Android Advertising ID instead of the device ID, as required by Google.
compile 'com.google.android.gms:play-services-ads:8.4.0'

//for facebook
compile 'com.android.support:appcompat-v7:25.1.0'
```

That's all you need.

**Note:** FlyMob Sdk includes classes of: Facebook, AppLovin, Adcolony, Vungle, UnityAds. So remove any dependences on these ad networks, if you have them in your project to avoid conflicts.

Rewarded video
=====
1.The FlyMob SDK provides a custom class, **FlyMobRewardedVideo**, that handles fetching and displaying rewarded videos.
To ensure a **smooth** experience, you **should pre-fetch** the content as soon **as your Activity is created**, then display it if the fetch was successful.

You should call **FlyMobRewardedVideo.initialize** to initialize rewarded video. Use the context and the zoneId.
```java
FlyMobRewardedVideo.initialize(context, YOUR_ZONE_ID/*759265 for example*/);
```
2.Set listener for FlyMobRewardedVideo:
```java
FlyMobRewardedVideo.setListener(new IFlyMobRewardedVideoListener() {
            @Override
            public void loaded() {
                //now you can show ads. Loaded can be called several times.
            }

            @Override
            public void shown() {
            }

            @Override
            public void closed() {               
            }

            @Override
            public void started() {
            }

            @Override
            public void completed() {
                //reward user here
            }
        });
```

* Use show() for showing ad.
* You can check if rewarded video is loaded by **FlyMobRewardedVideo.isLoaded()**.
* You can enable writing logs by FlyMob.setDebugMode(true). By default it is switched off.

_See our [sample app](https://github.com/Flymob/Android-SDK/tree/master/rewardedVideoDemoApp) code._