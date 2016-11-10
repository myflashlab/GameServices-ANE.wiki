## Embeding the Game Services ANE into your project ##
implementing the Game Services ANE into your current Air project is similar to all the other ANEs you have embedded before. There is nothing special about this one. The only thing that you must consider is that this Game Services ANE will not work unless you have added the dependency ANEs to your project. The following dependencies are required to be added to the ```<extensions>``` tag of your air manifest .xml file. Here's the complete list of ANEs you need to implement into your project for the Game Services to work properly in your Air project:

```xml
  <extensions>
	
	<!-- download the dependency ANEs from https://github.com/myflashlab/common-dependencies-ANE -->
	<extensionID>com.myflashlab.air.extensions.dependency.overrideAir</extensionID>
	<extensionID>com.myflashlab.air.extensions.dependency.androidSupport</extensionID>
	<extensionID>com.myflashlab.air.extensions.dependency.googlePlayServices.games</extensionID>
	<extensionID>com.myflashlab.air.extensions.dependency.googlePlayServices.drive</extensionID>
	<extensionID>com.myflashlab.air.extensions.dependency.googlePlayServices.plus</extensionID>
	<extensionID>com.myflashlab.air.extensions.dependency.googlePlayServices.base</extensionID>
	<extensionID>com.myflashlab.air.extensions.dependency.googlePlayServices.basement</extensionID>
	<extensionID>com.myflashlab.air.extensions.dependency.googlePlayServices.auth.base</extensionID>
	
	<!-- And finally embed the main gameServices ANE -->
	<extensionID>com.myflashlab.air.extensions.gameServices</extensionID>
	
	<!-- Required if you are targeting AIR 24+ and have to take care of Permissions mannually -->
	<extensionID>com.myflashlab.air.extensions.permissionCheck</extensionID>
	
  </extensions>
```

**Read the [Game Services requirements here](https://github.com/myflashlab/GameServices-ANE#requirements), to make sure you have all the requirments setup.**

To test if you have successfully embedded the ANE, import ```import com.myflashlab.air.extensions.gameServices.GameServices;``` and then call ```GameServices.init(false);``` If you received any error message or your app crashed, it means that there is something wrong in your setup. If that's the case, please watch [these videos here on YouTube](https://www.youtube.com/watch?v=Oubsb_3F3ec&list=PL_mmSjScdnxnSDTMYb1iDX4LemhIJrt1O). In these videos, I have explained all different reasons that might have caused the crash. To help you even more, I can list some of the specefic mistakes that developers do when using this ANEs:
- Do NOT run the ANE on a simulator. Use a real device.
- Compile in debug or captive mode. Shared compilation will fail on Android if the ```overrideAir.ane``` has been used.
- Use the latest Adobe Air SDK always.
- Make sure you have copied the [iOS frameworks](https://github.com/myflashlab/GameServices-ANE/blob/master/GPG_FRAMEWORKS.zip) to "YOU_AIR_SDK\lib\aot\stub"
- Double check if you have added [the iOS resources](https://github.com/myflashlab/GameServices-ANE/tree/master/FD/bin) to your bin folder (next to the main .swf of your project)

## Configuring the Air manifest .xml file ##
When you are sure that you have successfully implemented the ANE into your project, it's time to set the Air manifest file so your app can correctly communicate with the Google Games Services servers. If you have not yet created your OAuth client ID explained in [Step 2](https://github.com/myflashlab/GameServices-ANE/wiki/02-Setting-up-Games-Services-in-Google-Play-Developer-Console), please go back and generate that ID first before continuing here.

**Manifest setup required for the Android side:**  
First you need the internet permissions so your app can communicate with Google servers and also the write permission so the ANE can can do some of it's internal works.
```xml
<uses-permission android:name="android.permission.INTERNET" />
<uses-permission android:name="android.permission.WRITE_EXTERNAL_STORAGE"/>
```

Optionally you are required to add ACCOUNT permissions if you wish to access the connected player's email address OR if you wish to grab the players token id for [accessing the Game Services REST API](https://github.com/myflashlab/GameServices-ANE/wiki/I.-Accessing-Games-REST-API)
```xml
<uses-permission android:name="android.permission.GET_ACCOUNTS" />
```

Then, you need to add the meta tags as follow. You should replace the 00000000000 with your own application ID which you received in [Step 2](https://github.com/myflashlab/GameServices-ANE/wiki/02-Setting-up-Games-Services-in-Google-Play-Developer-Console). 
```xml
<meta-data android:name="com.google.android.gms.games.APP_ID" android:value="\ 00000000000" />
<meta-data android:name="com.google.android.gms.version" android:value="@integer/google_play_services_version" />
```
**NOTE:** If your OAuth client ID is ```547360250816-d3gtu2bgtrql22dnr537dohoksl1lj9e.apps.googleusercontent.com```, you must add only the initial digit part. So your meta-data tag should look something like below:  
**NOTE:** leave the ```\ ``` and the proceeding space character as they are! It is required because we want Android to compile this as a String not a number.
```xml
<meta-data android:name="com.google.android.gms.games.APP_ID" android:value="\ 547360250816" />
```

**Manifest setup required for the iOS side:** 
On the iOS side, you should first add some key/values to the ```<InfoAdditions>``` tag.
```xml
<!-- iOS 7.0 or higher can support this ANE -->
<key>MinimumOSVersion</key>
<string>7.0</string>

<!-- Enter the OAuth client id here also -->
<key>com.google.android.gms.games.APP_ID</key>
<string>547360250816-d3gtu2bgtrql22dnr537dohoksl1lj9e.apps.googleusercontent.com</string>

		<key>CFBundleURLTypes</key>
		<array>
			<dict>
				<key>CFBundleTypeRole</key>
				<string>Editor</string>
				
				<!-- unique string -->
				<key>CFBundleURLName</key>
				<string>myflashlabs_GPG_ane_clientID</string>
				
				<!-- 
					Enter the OAuth client ID here again BUT this time, enter it upside down!
					starting from com.googleuser........
				-->
				<key>CFBundleURLSchemes</key>
				<array>
					<string>com.googleusercontent.apps.547360250816-d3gtu2bgtrql22dnr537dohoksl1lj9e</string>
				</array>
			</dict>
			<dict>
				<key>CFBundleTypeRole</key>
				<string>Editor</string>
				
				<!-- enter your app bundle id here -->
				<key>CFBundleURLName</key>
				<string>com.site.myapp</string>
				
				<!-- enter your app bundle id here also -->
				<key>CFBundleURLSchemes</key>
				<array>
					<string>com.site.myapp</string>
				</array>
			</dict>
		</array>
		
		<!-- 
			Add this for the push notification thing required by iOS.
			But don't be surprised if notifications are not always (or at all) received! 
			It's a known bug in the current version of Game Services for iOS.
			https://developers.google.com/games/services/ios/knownIssues
		-->
		<key>UIBackgroundModes</key>
		<array>
			<string>fetch</string>
			<string>remote-notification</string>
		</array>
```

Now you need to add the ```Entitlements``` tag
```xml
		<key>keychain-access-groups</key>
		<array>
			<!-- Replace this with your own apple access group key -->
			<string>XXXXXXXXXX.*</string>		
		</array>
		
		<key>get-task-allow</key>
		<!-- set to 'false' for adHoc or production builds -->
		<true/>
		
		<key>application-identifier</key>
		<!-- Replace this with your own apple access group key -->
		<string>XXXXXXXXXX.com.site.myapp</string>
		
		<key>com.apple.developer.team-identifier</key>
		<!-- Replace this with your own apple access group key -->
		<string>XXXXXXXXXX</string>
		
		<key>aps-environment</key>
		<!-- set to 'production' for adHoc or production builds -->
		<string>development</string>
```
**What is the Entitlements tag?** When you are adding push notifications to your iOS app, you need to generate new certificates (developer and production) in your apple developer console. And after adding push notifications you need to regenerate your developer and production provision files. If you open the newly generated provision files in a text editor software as shown in the screenshot below, you will find the Entitlements tag which you can simply copy/paste it to your Air manifest file! I know, it's confusing :) but that's how apple works. Anyway, to register your push notification .p12 files into the Google Play Console, [please read the first 3 steps explained here](https://developers.google.com/games/services/ios/notifications).

![Entitlements tag in provision files](http://www.myflashlabs.com/wp-content/uploads/2015/12/Capture.jpg)

**How do I know if the push notification services has been implemented successfully?** When a player sign-in successfully to the Google Games in your app, a dialog like the below screenshot will open. That's when you know your setup is correct.

![apns](http://www.myflashlabs.com/wp-content/uploads/2015/12/apns.jpg)

**NOTE:** But don't be surprised if notifications are not always (or at all) received! [It's a known bug in the current version of Game Services for iOS.](https://developers.google.com/games/services/ios/knownIssues) And you can be sure that as soon as Google fixes this bug, we will also update the ANE :) This is our job.