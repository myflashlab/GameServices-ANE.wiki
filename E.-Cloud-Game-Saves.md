**NOTE:** checkout the [sample codes here](https://github.com/myflashlab/GameServices-ANE/tree/master/FD/src) and try to compile and run them. you might find these sample codes very helpful as they are practically using all the theory I am explaining here in this wiki.

**DISCRIMINATION:** We have copied and when needed has modified the Google documents so it will fit the needs of Adobe Air community. If you wish to see the original documentations in Android/iOS, [visit here](https://developers.google.com/games/services/android/quickstart). But if you are interested to do things in Adobe Air, then you are in the right place.

----
### Displaying Saved Games ###
You can integrate the Saved Games API wherever your game provides players with the option to save or restore their progress. Your game might display such an option at designated save/restore points or allow players to save or restore progress at any time.

Once players select the save/restore option in your game, your game should bring up a screen that prompts the players to enter information for a new saved game or select an existing saved game to restore. To simplify your development, the Saved Games API provides a default Saved Games selection user interface (UI) that you can use out-of-the-box. The Saved Games selection UI allows players to create a new saved game, view details about existing saved games, and load previous saved games.

To bring up the default Saved Games UI simply call [showNativeWindow()](http://myflashlab.github.io/asdoc/com/myflashlab/air/extensions/gameServices/google/snapshot/ApiSnapshot.html#showNativeWindow()) passing in the title to display in the action bar of the native window. A Boolean to decide whether or not to display a "create new snapshot" option in the selection UI. Another Boolean to decide whether or not to provide a delete overflow menu option for each snapshot in the selection UI. And finally an integer indicating the maximum number of snapshots to display in the UI.
```actionscript
GameServices.google.snapshots.showNativeWindow("my game saves!", true, true, 6);
```

### Writing Saved Games ###
If the player selects to create a new saved game or load an existing saved game, the UI sends a request to Google Play games services. If the request is successful, Google Play games services returns through the following events ```SnapshotsEvents.SNAPSHOT_WINDOW_NEW``` and ```SnapshotsEvents.SNAPSHOT_WINDOW_PICK```.

The following code snippet shows a sample implementation of the game saves UI:
```actionscript
GameServices.google.snapshots.addEventListener(SnapshotsEvents.SNAPSHOT_WINDOW_NEW, toSaveNewSnapshot);
GameServices.google.snapshots.addEventListener(SnapshotsEvents.SNAPSHOT_WINDOW_CANCELED, onSnapshotWindowCanceled);
GameServices.google.snapshots.addEventListener(SnapshotsEvents.SNAPSHOT_WINDOW_PICK, onSnapshotWindowPicked);
GameServices.google.snapshots.showNativeWindow("my game saves!", true, true, 6);

function onSnapshotWindowCanceled(e:SnapshotsEvents):void
{
	trace("onSnapshotWindowCanceled");
}

function onSnapshotWindowPicked(e:SnapshotsEvents):void
{
	trace("on Snapshot Window Picked: " + e.snapshotName);	
	GameServices.google.snapshots.load(e.snapshotName);
}

function toSaveNewSnapshot(e:SnapshotsEvents):void
{
	// to Save New Snapshot...
	
	// generate a unique name for this save instance.
	var name:String = "mySave-" + Number(Math.random().toFixed(5)) * 100000;
	
	// this is the game content you're saving
	var content:String = "save any string but you may find saving JSON Strings more helpful for saving complex game data.";
	
	// This is the description
	var description:String = "description of the save item";
			
	// (optional) cover image for your save-game item
	var coverImg:Bitmap = new MyBitmap() as Bitmap;
	var coverImgBmd:BitmapData = coverImg.bitmapData;
	
	// (optional) progress value
	var progressValue:Number = 20;
	
	// (optional) played time
	var playedTime:Number = 123456;
	
	GameServices.google.snapshots.save(name, content, description, coverImgBmd, progressValue, playedTime, GameServices.RESOLUTION_POLICY_MANUAL);
}
```
By calling the [save()](http://myflashlab.github.io/asdoc/com/myflashlab/air/extensions/gameServices/google/snapshot/ApiSnapshot.html#save()) method, you must listen to the required events to know the result of the save progress.
```actionscript
GameServices.google.snapshots.addEventListener(SnapshotsEvents.SAVE_STARTED, onSnapshotSaveStarted);
GameServices.google.snapshots.addEventListener(SnapshotsEvents.CONFLICTED, onSnapshotsConflicted);
GameServices.google.snapshots.addEventListener(SnapshotsEvents.SAVE_ENDED, onSnapshotSaveEnded);
```
If the player's device is not connected to a network when your app calls ```save()``, Google Play games services stores the saved game data locally on the device. Upon device re-connection, Google Play games services syncs the locally cached saved game changes to Google's servers.

### Loading Saved Games ###
To retrieve all saved games for the currently signed-in player, call the [getList()](http://myflashlab.github.io/asdoc/com/myflashlab/air/extensions/gameServices/google/snapshot/ApiSnapshot.html#getList()) method and listen to the ```SnapshotsEvents.GET_LIST``` event.

By calling the [load()](http://myflashlab.github.io/asdoc/com/myflashlab/air/extensions/gameServices/google/snapshot/ApiSnapshot.html#load()) method and passing in the name of the selected snapshot, your game saved data will be returned and you must listen to the required events to know when your game snapshot is loaded.
```actionscript
GameServices.google.snapshots.addEventListener(SnapshotsEvents.LOAD_STARTED, onSnapshotLoadStarted);
GameServices.google.snapshots.addEventListener(SnapshotsEvents.LOAD_ENDED, onSnapshotLoadEnded);

function onSnapshotLoadEnded(e:SnapshotsEvents):void
{
	// use the GamesStatusCodes class to see what each status code means
	trace("------------ Load Ended status: " + e.status);
	
	trace("e.snapshot.uniqueName = " + e.snapshot.uniqueName);
	trace("e.snapshot.description = " + e.snapshot.description);
	trace("e.snapshot.lastModifiedTimestamp = " + e.snapshot.lastModifiedTimestamp.toLocaleDateString());
	trace("e.snapshot.playedTime = " + e.snapshot.playedTime);
	trace("e.snapshot.progressValue = " + e.snapshot.progressValue);
	trace("e.snapshot.content = " + e.snapshot.content);
}
```

### Handling saved game conflicts ###
When using the Saved Games service in your game, it is possible for multiple devices to perform reads and writes on the same saved game. In the event that a device temporarily loses its network connection and later reconnects, this might cause data conflicts whereby the saved game stored on a player's local device is out-of-sync with the remote version stored in Google's servers. The Saved Games services provides a conflict resolution mechanism that presents both sets of conflicting saved games at read-time and lets you implement a resolution strategy that is appropriate for your game.

When Google Play games services detects a data conflict, it notifies your game by this event: ```SnapshotsEvents.CONFLICTED```. This event returns two snapshots of your game which are conflicting with each other. Your job is two analyze these snapshots based on your game preferences and then call [resolveConflict()](http://myflashlab.github.io/asdoc/com/myflashlab/air/extensions/gameServices/google/snapshot/ApiSnapshot.html#resolveConflict()) passing in the ```conflictId``` and the final ```content``` you wish to use. It is probable that the ```resolveConflict()``` method causes another ```SnapshotsEvents.CONFLICTED``` event which you should resolve that again.

```actionscript
function onSnapshotsConflicted(e:SnapshotsEvents):void
{
	// Snapshots Conflicted! You should resolve the conflict now.
	
	trace("conflict id = " + e.conflict.id);
	trace(">>>>>>>>>");
	trace("\t server version uniqueName = " + 					e.conflict.serverSnapshot.uniqueName);
	trace("\t server version progressValue = " + 				e.conflict.serverSnapshot.progressValue);
	trace("\t server version content = " + 						e.conflict.serverSnapshot.content);
	trace("\t server version lastModifiedTimestamp = " +		e.conflict.serverSnapshot.lastModifiedTimestamp.toLocaleString());
	trace(">>>>>>>>>");
	trace("\t conflicted version uniqueName = " + 				e.conflict.conflictingSnapshot.uniqueName);
	trace("\t conflicted version progressValue = " + 			e.conflict.conflictingSnapshot.progressValue);
	trace("\t conflicted version content = " + 					e.conflict.conflictingSnapshot.content);
	trace("\t conflicted version lastModifiedTimestamp = " + 	e.conflict.conflictingSnapshot.lastModifiedTimestamp.toLocaleString());
}
```