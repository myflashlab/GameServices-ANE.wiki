You certainly can't develop your game without testing how things work in real world scenarios, right? Your Google Play Console is providing you with a set of tools so you can add testers to your game. That means although your game is not released, all the testers will be able to play your game with no problem. To learn how to add test users to your game, [read this page](https://developers.google.com/games/services/console/testpub). Everything you need to know is well described there.

On the Air side though, for as long as you are testing and developing your app, you must make sure the following setups are correctly set.

* In your [manifest .xml file](https://github.com/myflashlab/GameServices-ANE/blob/master/FD/application.xml), for the iOS side of your project, in the ```Entitlements``` tag, make sure you have set the ```get-task-allow``` key to ```true```
```xml
<key>get-task-allow</key>
<!-- set to 'false' for adHoc or production builds -->
<true/>
```

* Again on the ```Entitlements``` tag, make sure you have set the environment to ```development```
```xml
<key>aps-environment</key>
<!-- set to 'production' for adHoc or production builds -->
<string>development</string>
```

* And finally when you are in development mode, make sure you are sending the ```false``` parameter to the ANE initializer method.
```actionscript
GameServices.init(false); // set this to 'true' when you are building for adHoc or production
```