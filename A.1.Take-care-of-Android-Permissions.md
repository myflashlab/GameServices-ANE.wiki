## How to take care of Permissions required by the ANE ##
Since AIR SDK 24 (or higher versions) are using newer Android compilers, you need to make sure you are asking the required permissions needed for this ANE. 

**NOTE:** If you need to learn more about runtime Permissions, the following two articles will give you all the information you would need about Runtime Permissions:
* [Understanding Runtime Permissions on Android/iOS prior to AIR 24](http://www.myflashlabs.com/understanding-android-ios-permissions-in-adobe-air-apps/)
* [Understanding Runtime Permissions on Android/iOS After the AIR 24](http://www.myflashlabs.com/adobe-air-app-permissions-android-ios/)

In simple terms, to make sure you are correctly supporting Newer and older Android devices (The ANE will take care of iOS permissions internaly), the first thing you should do is to add the following to your manifest under the ```<manifestAdditions>``` tag:

```xml
<!--The new Permission thing on Android works ONLY if you are targetting Android SDK 23 or higher-->
<uses-sdk android:targetSdkVersion="23"/>
```

Then, implement the [PermissionCheck ANE](https://github.com/myflashlab/PermissionCheck-ANE/) into your project.

```xml
<!-- Required if you are targeting AIR 24+ and have to take care of Permissions mannually -->
<extensionID>com.myflashlab.air.extensions.permissionCheck</extensionID>
```

Now, read this information [here](https://github.com/myflashlab/GameServices-ANE#permissions) about what Permissions this ANE needs.

You're almost set. The final step is to ask for the permissions before initializing the GameServices ANE like below:

```actionscript
// import the PermissionCheck ANE first
import com.myflashlab.air.extensions.nativePermissions.PermissionCheck;

// Later initialize it
private var _exPermissions:PermissionCheck = new PermissionCheck();

// create a function like below when ready to use the GameServices ANE:
private function checkPermissions():void
{
	checkForStorage();
	
	function checkForStorage():void
	{
		var permissionState:int = _exPermissions.check(PermissionCheck.SOURCE_STORAGE);
		
		if (permissionState == PermissionCheck.PERMISSION_UNKNOWN || permissionState == PermissionCheck.PERMISSION_DENIED)
		{
			_exPermissions.request(PermissionCheck.SOURCE_STORAGE, onStorageRequestResult);
		}
		else
		{
			checkForContacts();
		}
	}
	
	function onStorageRequestResult($state:int):void
	{
		if ($state != PermissionCheck.PERMISSION_GRANTED)
		{
			trace("You did not allow the app the required permissions!");
		}
		else
		{
			checkForContacts();
		}
	}
	
	function checkForContacts():void
	{
		var permissionState:int = _exPermissions.check(PermissionCheck.SOURCE_CONTACTS);
		
		if (permissionState == PermissionCheck.PERMISSION_UNKNOWN || permissionState == PermissionCheck.PERMISSION_DENIED)
		{
			_exPermissions.request(PermissionCheck.SOURCE_CONTACTS, onContactsRequestResult);
		}
		else
		{
			// now initialize the GameServices ANE
			init();
		}
	}
	
	function onContactsRequestResult($state:int):void
	{
		if ($state != PermissionCheck.PERMISSION_GRANTED)
		{
			trace("You did not allow the app the required permissions!");
		}
		else
		{
			// now initialize the GameServices ANE
			init();
		}
	}
}
```

**NOTE:** If you have added ```<uses-permission android:name="android.permission.GET_ACCOUNTS" />``` in your manifest to receive the player email address or access token ID, then you will need to ask for the ```PermissionCheck.SOURCE_CONTACTS``` permission. If you don't need that permission, you can simply escape that request.

Honestly we also feel limited by how Android 6+ is forcing us to ask for permissions on runtime, but that's how it goes from now on and we have to get used to it. Your users will also have to get used to the new Google rules :)

**NOTE:** If you don't wish to use the new Android Permission thing, simply set the ```targetSdkVersion``` to a number lower than 23. But make yourself ready for the new changes because future Adobe AIR SDKs will support the new Permission thing from now on.