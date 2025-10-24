![](https://static.gamedistribution.com/wiki/2CexZ6P.png)
# GameDistribution SDK for Construct 3

## Installation

* Make sure you have an account and your game is registered on <a href="https://developer.gamedistribution.com/" target="_blank">developer.gamedistribution.com</a> 
* Download the latest version of the plugin from here: 
<a href="https://github.com/GameDistribution/gd-sdk-contstruct-3-v2/raw/main/dist/gamedistribution-sdk.c3addon" target="_blank">sdk.c3addon</a> 


* In your Construct3 project, go to `Menu > View > Addon manager`
* Click `Install new addon`
* Select and upload the `.c3addon` file you've just downloaded
* Restart the editor (refresh your browser if you are using the online version)
* Double click your stage and select `GameDistribution SDK`


> [!WARNING]  
> Click <a href="https://github.com/GameDistribution/gd-sdk-construct-3/raw/master/dist/gamedistribution-sdk.c3addon" target="_blank">here</a>  to access the Construct 3 legacy addon.


<img src="https://static.gamedistribution.com/wiki/rB2XIgA.png" width="70%">


* Select the new `GameDistribution SDK` object in the project folder.

<img src="https://static.gamedistribution.com/wiki/HRBrndH.png" width="70%">


* Copy your Game ID and paste it into the `Game ID` field in the object properties.

<img src="https://static.gamedistribution.com/wiki/rUFsI9J.png" width="70%">

You can find your Game ID within your Gamedistribution control panel after creating a new game.

<img src="https://static.gamedistribution.com/wiki/wYAMvqF.png" width="70%">


## Making ads appear
Making ads appear is very easy. Simply use the `Show an advertisement` action from the `GameDistribution SDK` object within your event sheet.

<img src="https://static.gamedistribution.com/wiki/showAdvertisement-construct-3.png" width="70%">

Correct ad-placement is key for a higher revenue potential of your game. Before you submit, make sure that your game includes a **pre-roll** and **mid-rolls**:

**Pre-roll: an ad shown before the user starts playing the game.**<br/> 
What you basically want to do is display the pre-roll as fast as possible to the user, so they don’t have the time to change their minds and close the game.<br/>
_Best practice: placing the pre-roll on buttons in the loading/splash screen (Start, Play, Continue)._<br/>

**Mid-roll: an ad shown in between game sessions.**<br/>
Ideally placed on all non-gameplay buttons, to spread the chance that users will see ads.<br/>
_Best practice: placing the mid-rolls on each button in the Game Over/Win screen (Replay, Next, Menu)._<br/>

To get the most out of your game revenue and to maintain a user friendly experience, we ask you to keep these requirements in mind when deciding on the placement of the ads: 
* Ads only display upon user input, e.g. when clicking a button
* Ads display outside of the gameplay only, to not disrupt the game experience
* Game audio is muted when the ad is displayed
* The game pauses when the ad is displayed

Don’t worry about spamming users with ads by placing ad-calls on too many buttons: we regulate the ad-interval through the SDK, so users will only see an ad when the set time-frame has passed.  

DO NOT FORGET TO SET "Worker Mode":"No". BECAUSE Construct3 does not support worker Mode in web view.


## Rewarded ads :boom: :new:
Users can watch an in-game video and receive rewards (like in-game currency, premium content, extra lives and credits, etc) in return. For detailed explanations: [Rewarded Ads are here!](https://github.com/GameDistribution/GD-HTML5/wiki/Rewarded-Ads)

Recommended way of using rewarded ads is preloading the ad first and show it when your user wants to get a reward. Our SDK provides an event (`Is rewarded advertisement available`) for this purpose.

<img src="https://static.gamedistribution.com/wiki/isRewarded-available-construct-3.png" width="70%">


To preload a rewarded ad is also very easy! Just use our `Preload a rewarded advertisement` action.

<img src="https://static.gamedistribution.com/wiki/preloadRewarded-construct-3.png" width="70%">

To show the rewarded ad, simply use the `Show a rewarded advertisement`.

<img src="https://static.gamedistribution.com/wiki/showRewarded-construct-3.png" width="70%">

<br><br>
**IMPORTANT:** 
DO NOT FORGET TO CHECK REWARDED ADS FLAG on https://developer.gamedistribution.com for your game. Otherwise, your game is unable to request rewarded ads.
<br><br>
<img src="https://static.gamedistribution.com/wiki/rewarded-ads-flag.png" width="70%">

## Best Practice for Rewarded Ads

You can use multiple ad slots for rewarded ads and give your players multiple way of gathering rewards. Samples below is very nice way of implementing this feature.

Also, check [Superhero.io](https://html5.gamedistribution.com/9faec663ce9b4b1ba4fa6bee4abc53cd/) game to see how rewarded ads are implemented.

`Let them watch an ad to increase their attacks!` <br>
<img src="https://static.gamedistribution.com/wiki/rewarded-usage-1.png" width="70%">
<br>

`No coin no pain? Oh, it is not. Let them gain some free coins.` <br>
<img src="https://static.gamedistribution.com/wiki/rewarded-usage-2.png" width="70%">
<br>

`Who doesn't want a second chance?` <br>
<img src="https://static.gamedistribution.com/wiki/rewarded-usage-3.png" width="70%">
<br>

`Your players can take their chances to gain some buffs!` <br>
<img src="https://static.gamedistribution.com/wiki/rewarded-usage-4.png" width="70%">
<br>

`You can give away some daily gifts to your players.` <br>
<img src="https://static.gamedistribution.com/wiki/rewarded-usage-5.png" width="70%">

