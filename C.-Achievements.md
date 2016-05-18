**NOTE:** checkout the [sample codes here](https://github.com/myflashlab/GameServices-ANE/tree/master/FD/src) and try to compile and run them. you might find these sample codes very helpful as they are practically using all the theory I am explaining here in this wiki.

**DISCRIMINATION:** We have copied and when needed has modified the Google documents so it will fit the needs of Adobe Air community. If you wish to see the original documentations in Android/iOS, [visit here](https://developers.google.com/games/services/android/quickstart). But if you are interested to do things in Adobe Air, then you are in the right place.

----
### Unlocking achievements ###
To unlock an achievement, call the ```unlock()``` method and pass in the achievement ID.
```actionscript
GameServices.google.achievements.unlock("ACHIEVEMENT_ID");
```
If the achievement is of the incremental type (that is, several steps are required to unlock it), call ```increment()``` instead.
```actionscript
GameServices.google.achievements.increment("ACHIEVEMENT_ID", 1);
```
You do not need to write additional code to unlock the achievement; Google Play games services automatically unlocks the achievement once it reaches its required number of steps.

### Displaying achievements ###
To show a player's achievements you have two options, either use the [load()](http://myflashlab.github.io/asdoc/com/myflashlab/air/extensions/gameServices/google/achievement/ApiAchievements.html#load%28%29) method and listen for the [AchievementsEvents.LOAD](http://myflashlab.github.io/asdoc/com/myflashlab/air/extensions/gameServices/google/events/AchievementsEvents.html#LOAD) event. OR call ```showNativeWindow()``` method as follow:
```actionscript
GameServices.google.achievements.showNativeWindow();
```
An example of the default achievements UI is shown below in iOS and Android respectfully.

**How it looks in iOS:**
![Achievements in iOS](http://myflashlab.github.io/wiki_img/Achievements_iOS.PNG)

**How it looks in Android:**
![Achievements in Android](http://myflashlab.github.io/wiki_img/Achievements_Android.png)