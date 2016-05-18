**NOTE:** checkout the [sample codes here](https://github.com/myflashlab/GameServices-ANE/tree/master/FD/src) and try to compile and run them. you might find these sample codes very helpful as they are practically using all the theory I am explaining here in this wiki.

----
### How to get the access-token? ###
Unlike the official Android/iOS SDKs provided by Google, we decided to add some ANE APIs for you to be able to access the web REST API of Game Services while using our ANE. This will open a whole new door for you to dig inside the Game Services web API directly from within your Adobe Air app!

you can use the REST API for many different reasons but the most important use-case is to load different images/banners from your Google Play Console game settings or player's avatars.

To be able to access the REST API, you will need a valid access-token for the currently connected user and to get the access-token, you should call the following method after the user is signed-in. Notice that this token might expire soon so you should not save it. Instead make sure you are using an updated token each time the player signs-in to your app.

```actionscript
GameServices.google.auth.addEventListener(AuthEvents.AUTH, onAuthDataRetrived);
GameServices.google.auth.getAuth();

function onAuthDataRetrived(e:AuthEvents):void
{
	trace("name = " + e.auth.name);
	trace("email = " + e.auth.email);
	trace("scopes = " + e.auth.scopes);
	trace("token = " + e.auth.token);
}
```

**NOTE:** on the Android side, you will need the following permission before you can call the *getAuth()* method. ```<uses-permission android:name="android.permission.GET_ACCOUNTS" />``` If you have not yet setup your Air manifest .xml file, [please read this wiki](https://github.com/myflashlab/GameServices-ANE/wiki/A.-Preparing-the-Adobe-Air-side).

**What is the ```e.auth.scopes``` property?** Well, If you happened to have read the official documentations by Google written for Android or iOS platforms, you might have seen that when Android or iOS devs are trying to initialize the Game Services, they have to specify what *scopes* their app needs to have access to in order to have the necessary permissions to work with the Game Services APIs. But with our ANE, considering that we are only using the Game Services APIs, we decided not to make things complicated for you and instead, we are adding the necessary scopes automatically inside the ANE. (required scopes on Android and iOS are different) So, now you might ask: if we are not supposed to do anything with this *scopes* property, why is it delivered? That's a good question I must say. The reason that we added this property, is that you as the developers who are using the Game Services ANE, would get familiar with the concept of Google APIs scopes so when we are developing other Google ANEs, you will be able to easily merge your project with the new ANEs. That's the reason. As for now, we are adding the scopes automatically for you. And by the way, If you are already using an ANE from other providers which might have used other Google APIs with different scopes, you shouldn't worry about how the scopes might conflict! because they won't :) you're safe.

### How to call the REST API? ###
Now that you have the access-token String, all you have to do is to use the ```GameServices.google.restAPI.call()``` method to call different Games Services web API.

```actionscript
// listen for the results
GameServices.google.restAPI.addEventListener(RestAPIEvents.ERROR, onRestAPICallError);
GameServices.google.restAPI.addEventListener(RestAPIEvents.COMPLETE, onRestAPICallComplete);

var apiToCall:String = "https://www.googleapis.com/games/v1/players/me";
GameServices.google.restAPI.call(apiToCall, "token", URLRequestMethod.GET, null);
```
You will be able to get the callback results using the ```data``` property as follow:
```actionscript
function onRestAPICallError(e:RestAPIEvents):void
{
	trace("data = " + e.data);
}
function onRestAPICallComplete(e:RestAPIEvents):void
{
	trace("data = " + e.data);
}
```
the ```e.data``` object is a Json String. You should parse and extract the information you need out of it. To learn how to use the Games Services REST API, [study the documentations here](https://developers.google.com/games/services/web/api/).