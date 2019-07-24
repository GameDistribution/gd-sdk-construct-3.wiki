![](https://static.gamedistribution.com/wiki/2CexZ6P.png)
# GameDistribution SDK for Construct 3 1.1.0

## Installation

* Make sure you have an account and your game is registered on <a href="https://developer.gamedistribution.com/" target="_blank">developer.gamedistribution.com</a> 
* Download the latest version of the plugin from here: 
<a href="https://github.com/GameDistribution/gd-sdk-contstruct-3/raw/master/dist/gamedistribution-sdk.c3addon" target="_blank">sdk.c3addon</a> 


* In your Construct3 project, go to `Menu > View > Addon manager`
* Click `Install new addon`
* Select and upload the `.c3addon` file you've just downloaded
* Restart the editor (refresh your browser if you are using the online version)
* Double click your stage and select `GameDistribution SDK`

![](https://static.gamedistribution.com/wiki/rB2XIgA.png)

* Select the new `GameDistribution SDK` object in the project folder.

![](https://static.gamedistribution.com/wiki/HRBrndH.png)

* Copy your Game ID and paste it into the `Game ID` field in the object properties.

![](https://static.gamedistribution.com/wiki/rUFsI9J.png)

You can find your Game ID within your Gamedistribution control panel after creating a new game.

![](https://static.gamedistribution.com/wiki/wYAMvqF.png)

## Making ads appear
Making ads appear is very easy. Simply use the `Show an advertisement` action from the `GameDistribution SDK` object within your event sheet. Choose "Interstitial" ad type to show a standard ad.

![](https://static.gamedistribution.com/wiki/sadv24072019.png)

It is very important that you pause your game and mute any audio when an ad is being displayed. 

The SDK provides two events (`Advertisement is active` and `Advertisement is not active`) for you to use in order to accomplish this. 

Have a look at this example to get an idea of how to use it.

![Mute example](https://raw.githubusercontent.com/GameDistribution/gd-sdk-construct-3/master/docs/example-mute.png)


## Rewarded ads :boom: :new:
Users can watch an in-game video and receive rewards (like in-game currency, premium content, extra lives and credits, etc) in return. For detailed explanations: [Rewarded Ads are here!](https://blog.gamedistribution.com/rewarded-ads-are-here/)

Recommended way of using rewarded ads is preloading the ad first and show it when your user wants to get a reward. Our SDK provides an event (`Preloaded advertisement`) for this purpose.

To preload a rewarded ad is also very easy! Just use our `preloadAd` action and set ad type parameter as `Rewarded`.

![](https://static.gamedistribution.com/wiki/pr24072019.png)

To show the rewarded ad, simply use the `Show an advertisement` action and set ad type parameter as `Rewarded`.

![](https://static.gamedistribution.com/wiki/sr24072019.png)


