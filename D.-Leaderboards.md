**NOTE:** checkout the [sample codes here](https://github.com/myflashlab/GameServices-ANE/tree/master/FD/src) and try to compile and run them. you might find these sample codes very helpful as they are practically using all the theory I am explaining here in this wiki.

**DISCRIMINATION:** We have copied and when needed has modified the Google documents so it will fit the needs of Adobe Air community. If you wish to see the original documentations in Android/iOS, [visit here](https://developers.google.com/games/services/android/quickstart). But if you are interested to do things in Adobe Air, then you are in the right place.

----
### Updating the player's score ###
When the player's score changes (for example, when the player finishes the game), your game can update their score on the leaderboard by calling [submitScore()](http://myflashlab.github.io/asdoc/com/myflashlab/air/extensions/gameServices/google/leaderboard/ApiLeaderboards.html#submitScore()), and passing in the LEADERBOARD_ID and the raw score value and an optional metadata about the score.
```actionscript
GameServices.google.leaderboards.submitScore("LEADERBOARD_ID", 23, false, "ScoreTag");
```
**NOTE** the third parameter [is explained here](https://github.com/myflashlab/GameServices-ANE/wiki/B.1.-Using-cache-or-force-it).

When making calls to update and load player scores, make sure to also follow these [best practices](https://developers.google.com/games/services/bestpractices) to avoid exceeding your API quota.

### Displaying a leaderboard ###
To display a leaderboard you have two options, either load player scores using the methods in [Leaderboard API](http://myflashlab.github.io/asdoc/com/myflashlab/air/extensions/gameServices/google/leaderboard/package-detail.html). Or call [	
showNativeWindow](http://myflashlab.github.io/asdoc/com/myflashlab/air/extensions/gameServices/google/leaderboard/ApiLeaderboards.html#showNativeWindow()) and passing in the LEADERBOARD_ID, timespan in which you wish to show the information and the collection type which can be either ```COLLECTION_SOCIAL``` or ```COLLECTION_PUBLIC```.
```actionscript
GameServices.google.leaderboards.showNativeWindow("LEADERBOARD_ID", GameServices.TIME_SPAN_ALL_TIME, GameServices.COLLECTION_SOCIAL);
```

An example of the default leaderboard UI is shown below in iOS and Android respectfully.

**How it looks in iOS:**
![Leaderboards in iOS](http://myflashlab.github.io/wiki_img/Leaderboards_iOS.PNG)

**How it looks in Android:**
![Leaderboards in Android](http://myflashlab.github.io/wiki_img/Leaderboards_Android.png)