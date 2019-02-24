# GameDistribution SDK for Construct 3

![](https://imgur.com/GD5g1JA.jpg)

## Installation

* Make sure you have an account and registered your game at https://developer.gamedistribution.com/
* Download the latest version of the plugin from here: https://github.com/GameDistribution/gd-sdk-contstruct-3/raw/master/dist/gamedistribution-sdk.c3addon
* In your project, go to `Menu > View > Addon manager`
* Click `Install new addon`
* Select and upload the `.c3addon` file you've just downloaded
* Restart the editor
* Double click your stage and select `GameDistribution SDK`

![](https://imgur.com/c3akPXR.jpg)

* Select the new `GameDistribution SDK` object in the project folder

![](https://imgur.com/wV9ULhn.png)

* Copy your Game ID and paste it into the `Game ID` field in the object properties.

![](https://i.imgur.com/rOIU3zn.png)

You can find yout Game ID within your Gamedistribution control panel after creating a new game.

![](https://i.imgur.com/WMXeUzf.png?2)

## Making ads appear
Making ads appear is very easy. Simply use the `Display an ad` action from the `GameDistribution SDK` object within your event sheet.

![](https://i.imgur.com/zBLe71A.png)

It is very important that you pause your game and mute any audio when an ad is being displayed. The SDK provies two events (`Ad playing` and `Ad finished`) for you to use in order to accomplish this. Have a look at this example to get an idea of how to use it.

![Mute example](https://raw.githubusercontent.com/GameDistribution/gd-sdk-construct-3/master/docs/example-mute.png)

