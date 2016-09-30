1.Add lines below to your dependencies:
```xml
compile 'com.flymob:FlyMobSdk:1.5.9'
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

2.Download unity-ads.aar
[here](https://github.com/Flymob/Android-SDK/tree/master/third%20party%20libraries), add it to your project.

That's all you need.

**Note:** FlyMob Sdk includes classes of: Facebook, AppLovin, Chartboost, InMobi, Avocarot, Adcolony, Vungle. So remove any dependences on these ad networks, if you have them in your project to avoid conflicts.

Rewarded video
=====
1.The FlyMob SDK provides a custom class, FlyMobRewardedVideo, that handles fetching and displaying rewarded videos.
To ensure a **smooth** experience, you **should pre-fetch** the content as soon **as your Activity is created**, then display it if the fetch was successful.
In the Activity in which you want to show the rewarded video, declare a FlyMobRewardedVideo instance variable:
```java
FlyMobRewardedVideo mFlyMobRewardedVideo;
```
2.In your Activity’s onCreate() method, instantiate the FlyMobRewardedVideo using the context and the zoneId (use onCreateView for fragment):
```java
mFlyMobRewardedVideo = new FlyMobRewardedVideo(this, YOUR_ZONE_ID/*759265 for example*/);
```
3.Add listener to your FlyMobRewardedVideo (you can add more than one listener if it is necessary):
```java
mFlyMobRewardedVideo.addListener(new IFlyMobRewardedVideoListener() {
    @Override
    public void loaded(FlyMobRewardedVideo video) { 
    }

    @Override
    public void failed(FlyMobRewardedVideo video, FailResponse response) {
        //response.getStatusCode() will be 204 (response.getResponseString() will be "NO FILL"), if there is no ads for the device.
    }

    @Override
    public void shown(FlyMobRewardedVideo video) {
    }

    @Override
    public void closed(FlyMobRewardedVideo video) {
    }

    @Override
    public void started(FlyMobRewardedVideo video) {
    }

    @Override
    public void completed(FlyMobRewardedVideo video) {
        //reward user here
    }

    @Override
    public void expired(FlyMobRewardedVideo video) {
    }

});
```
4.Now you can display your ad.

Use load() to load add. And show() for showing it.

You should follow the following steps:
* In your onCreate() method, call **load()** to begin prefetching the ad. **It’s important to fetch rewarded video** content before you plan to show it, since it often incorporates rich media and may take some time to load. We suggest prefetching when your Activity is first created, but you may also choose to do it based on events in your app, like beginning a game level.
* When you receive load in your listener, you can display your ad. Also you can check if your ad is loaded by **isLoaded()**. If the ad was loaded, but **expired** by time, you'll receive expired event in your listener.
* You can add logic to the other ad lifecycle methods to handle what should happen when your user interacts with the ad.
* Don't forget to call **onDestroy()** on the FlyMobRewardedVideo in your Activity’s onDestroy method (use onDestroyView for fragment).
* You can enable writing logs by FlyMob.setDebugMode(true). By default it is switched off.

_See our [sample app](https://github.com/Flymob/Android-SDK/tree/master/rewardedVideoDemoApp) code._