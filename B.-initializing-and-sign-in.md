**NOTE:** checkout the [sample codes here](https://github.com/myflashlab/GameServices-ANE/tree/master/FD/src) and try to compile and run them. you might find these sample codes very helpful as they are practically using all the theory I am explaining here in this wiki.

----

In the [previous step](https://github.com/myflashlab/GameServices-ANE/wiki/A.-Preparing-the-Adobe-Air-side) you found out how you should implement the Game Services into your project and how you should set the [Air manifest .xml file](https://github.com/myflashlab/GameServices-ANE/blob/master/FD/application.xml). From here on, we will fully concentrate on the Actionscript part and you will see how different functionalities are used within the Game Services ANE.

The basic import statements for making the user-login happen in your game are as follow.
```actionscript
// This is the main entry point for the Game Services ANE
import com.myflashlab.air.extensions.gameServices.GameServices;

// All events are inside the com.myflashlab.air.extensions.gameServices.google.events package
import com.myflashlab.air.extensions.gameServices.google.events.AuthEvents;

// on a successful login, you will receive some information about the signed-in user (NO, you will not receive email address or access token of the user here!)
import com.myflashlab.air.extensions.gameServices.google.player.Player;
import com.myflashlab.air.extensions.gameServices.google.player.PlayerLevel;
```
If you are using other functionalities like Achievements, you would need to import some other classes. you may refer to the [sample codes](https://github.com/myflashlab/GameServices-ANE/tree/master/FD/src) to know more about the required import statements for each functionality.

### Initializing the Game Services ###
The first thing you would do in your project is to initialize the Game Services by calling the ```init``` method and then listen to the ```AuthEvents.INIT``` event to know when the ANE is ready to be used.
```actionscript
// initialize the Game Services and wait for a successful init call before doing anything else
GameServices.init(false); // set this to 'true' when you are building for production (or adHoc on iOS)
GameServices.google.auth.addEventListener(AuthEvents.INIT, onInit);
```

The ```onInit``` callback will tell you how the process of initialization went so you can notify your users if necessary. for example if the result is ```SERVICE_VERSION_UPDATE_REQUIRED``` it means that you must tell your user to update the Google app on their Android device because the current version they have is too old! If you may know, such result cannot be returned on the iOS side because on the iOS side of this ANE, the required Game Services libraries are embedded inside your own app. Anyway, the ```GameServices.SUCCESS``` is the ONLY result which you should count on when you are dealing with Games Services.

```actionscript
function onInit(e:AuthEvents):void
{
	// status code indicating whether Game Services can run in your app or not.
	if (e.status == GameServices.SUCCESS)
	{
		onSuccessfullInit();
	}
	else
	{
		trace("there's something wrong!")
	}
	
	trace("onInit result = " + e.status);
}
```

### Understanding the sign-in logic of Game Services ###
When working with Game Services ANE, there is a concept called *silent login try* which you must consider when building your game sign-in logic. After a successful initialization, you must listen for the event ```AuthEvents.TRYING_SILENT_LOGIN``` to check if the ANE can sign-in the player automatically or not. You should know that this would happen only if the player had logged in to your game before and she had not explicitly logged out yet. This is a very user-friendly approach because it would be very annoying to ask users to login to your game every time they start your app. So, after the successful initialization, listen to the following event and decide if you should show a login button? OR you may continue to your game.

```actionscript
GameServices.google.auth.addEventListener(AuthEvents.TRYING_SILENT_LOGIN, onSilentTry);
function onSilentTry(e:AuthEvents):void
{
	if (e.canDoSilentLogin)
	{
		// connecting to Game Services...
		// you should listen for the AuthEvents.LOGIN and AuthEvents.ERROR
		// to know the result of the sign-in process
	}
	else
	{
		// If the ANE cannot sign-in the player automatically, you must place
		// a login button in your game screen so they can hit and sign-in manually.
	}
}
```

No matter if the ANE can sign-in the player in automatically or the player has hit the login button manually, you should listen for the results of this process.
```actionscript
GameServices.google.auth.addEventListener(AuthEvents.LOGIN, onLoginSuccess);
GameServices.google.auth.addEventListener(AuthEvents.ERROR, onLoginError);
```

Manually starting the sign-in process is very easy! just call the following method and the ANE will take care of the rest for you.
```actionscript
GameServices.google.auth.login();
```

As soon as the player signs-in to your game, you will have access to her Google playing information and her game level information and xp. take the following as an example on how to retrive those information.

```actionscript
function onLoginSuccess(e:AuthEvents):void
{
	trace("displayName = " + 				e.player.displayName);
	trace("id = " + 						e.player.id);
	trace("title = " + 						e.player.title);
	trace("xp = " + 						e.player.xp);
	
	if (e.player.lastLevelUpTimestamp) // it will be null if the player has not leveled up yet!
	{
		trace("lastLevelUpTimestamp = " + 	e.player.lastLevelUpTimestamp.toLocaleString());
	}
	
	var currLevel:PlayerLevel = e.player.currentLevel;
	trace("currLevel.levelNumber = " + 		currLevel.levelNumber);
	trace("currLevel.minXp = " + 			currLevel.minXp);
	trace("currLevel.maxXp = " + 			currLevel.maxXp);
	
	var nextLevel:PlayerLevel = e.player.nextLevel;
	trace("nextLevel.levelNumber = " + 		nextLevel.levelNumber);
	trace("nextLevel.minXp = " + 			nextLevel.minXp);
	trace("nextLevel.maxXp = " + 			nextLevel.maxXp);
}
```

If you are wondering how you can get the current player's email address or avatar image, you must read [Accessing Games REST API](https://github.com/myflashlab/GameServices-ANE/wiki/I.-Accessing-Games-REST-API). basically, if you wish to load ANY graphics like avatars, images or banners, you should use the REST API and find the related URL of what you are looking for. when you have the url, you can simply load or cache it in your game. read the documentation about [REST API here](https://developers.google.com/games/services/web/api/players/get).

**NOTE:** As you might have noticed, Game Services is showing a popup window every now and then, presenting important noties that are happening in your game. For example when you login, or when an achievement is unlocked or when a quest is completed, etc. It's worthy to mention that you can have control over the location of these popup windows! [read the asdoc here to learn more.](http://myflashlab.github.io/asdoc/com/myflashlab/air/extensions/gameServices/google/auth/ApiAuth.html#gravityForPopups)

As the final note, you should always remember that call the other Game Services ANE API calls only after a successful signin-in. It's a good idea to check for the players login status using this property:

```actionscript
if (GameServices.google.auth.isLogin) // now call a Game Services API
```