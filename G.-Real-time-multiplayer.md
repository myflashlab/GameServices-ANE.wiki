**NOTE:** checkout the [sample codes here](https://github.com/myflashlab/GameServices-ANE/tree/master/FD/src) and try to compile and run them. you might find these sample codes very helpful as they are practically using all the theory I am explaining here in this wiki.

**DISCRIMINATION:** We have copied and when needed has modified the Google documents so it will fit the needs of Adobe Air community. If you wish to see the original documentations in Android/iOS, [visit here](https://developers.google.com/games/services/android/quickstart). But if you are interested to do things in Adobe Air, then you are in the right place.

----
### Starting a real-time multiplayer game ###
Your main screen is the player's primary entry point to start a real-time multiplayer game, invite other players, or accept a pending invitation. We recommend that at minimum you implement these UI components on the main screen of your game:
* **Quick Game button** - Lets the player play against randomly selected opponents (via auto-matching).
* **Invite Players button** - Lets the player invite friends to join a game session or specify some number of random opponents for auto-matching.
* **Show Invitations button** - Lets the player see any pending invitations sent by another player. Selecting this option should launch the invitation inbox, as described in Handling invitations.

### Quick Game option ###
When the player selects the Quick Game option, your game should create a virtual room object to join players, auto-match the player to randomly selected opponents without displaying the player picker UI, and immediately start the game.
```actionscript
function startQuickGame():void
{
	var minAutoMatch:int = 1;
	var maxAutoMatch:int = 1;
	var exclusiveBitMask:int = 0;
	var variant:int = -1;
	
	// listen to RealTimeEvents.ROOM_CREATED for the results
	GameServices.google.multiplayerRealTime.createRoom(minAutoMatch, maxAutoMatch, exclusiveBitMask, variant);
}
```
If your game has multiple player roles (such as farmer, archer, and wizard) and you want to restrict auto-matched games to one player of each role, add an exclusive bitmask to your room configuration. When auto-matching with this option, players will only be considered for a match when the logical AND of their exclusive bit masks is equal to 0.

### Invite Players option ###
When the Invite Players option is selected, your game should launch a player picker UI that prompts the initiating player to select friends to invite to a real-time game session or select a number of random players for auto-matching. Your game should create a virtual room object using the player's criteria, then start the game session, once players are connected to the room.

To obtain the user's selection, your game can display the built-in player picker UI provided by Google Play games services. To launch the default player picker UI, call the [showNativeWindowInvitePlayers](http://myflashlab.github.io/asdoc/com/myflashlab/air/extensions/gameServices/google/multiplayer/realTime/ApiRealTime.html#showNativeWindowInvitePlayers()) method.
```actionscript
var minPlayers:int = 1;
var maxPlayers:int = 3;
var exclusiveBitMask:int = 0;
var variant:int = -1;
GameServices.google.multiplayerRealTime.showNativeWindowInvitePlayers(minPlayers, maxPlayers, exclusiveBitMask, variant);
```
An example of the default player picker UI is shown below.

**How it looks in iOS:**
![Invitations in iOS](http://myflashlab.github.io/wiki_img/Invitation_iOS.PNG)

**How it looks in Android:**
![Invitations in Android](http://myflashlab.github.io/wiki_img/Invitation_Android.png)

Your game should set up listeners to receive notifications of room status changes or incoming messages.

### Starting the game before all players are connected ###
When creating the waiting room, your game can specify the minimum number of players required to start the game session. If the number of connected participants is more than or equal to the specified minimum to start the game, the system enables the Start Playing option in the waiting room UI.

When a player clicks the Start Playing option, the waiting room UI is not automatically dismissed for the other players in the game. To dismiss the waiting room for the other players, your game should send a reliable real-time message to the other players to indicate that the game is starting early. When your game receives the message, it should dismiss the waiting room UI [dismissNativeWaitingRoom()](http://myflashlab.github.io/asdoc/com/myflashlab/air/extensions/gameServices/google/multiplayer/realTime/ApiRealTime.html#dismissNativeWaitingRoom())

### Handling room creation errors/events ###
To be notified of errors/events during room creation, your game can use the ```RealTimeEvents.ROOM_*``` listeners. If a room creation error occurred, your game should display a message to notify players and return to the main screen.

```actionscript
GameServices.google.multiplayerRealTime.addEventListener(RealTimeEvents.ROOM_CREATED, onRoomCreation);
GameServices.google.multiplayerRealTime.addEventListener(RealTimeEvents.ROOM_LEFT, onRoomLeft);
GameServices.google.multiplayerRealTime.addEventListener(RealTimeEvents.ROOM_JOINED, onRoomJoined);
GameServices.google.multiplayerRealTime.addEventListener(RealTimeEvents.ROOM_CONNECTED, onRoomConnected);

function onRoomCreation(e:RealTimeEvents):void
{
	if (e.status != GamesStatusCodes.STATUS_OK)
	{
		trace("room creation failed with status: " + e.status);
	}
	else
	{
		trace("room creation was successfull");
	}
}

function onRoomLeft(e:RealTimeEvents):void
{
	trace("onRoomLeft status = " + e.status);
	trace("onRoomLeft roomId = " + e.roomId);
}

function onRoomJoined(e:RealTimeEvents):void
{
	if (e.status != GamesStatusCodes.STATUS_OK)
	{
		trace("Joining room failed with status: " + e.status);
	}
	else
	{
		trace("Joining room was successfull");
	}
}

function onRoomConnected(e:RealTimeEvents):void
{
	if (e.status != GamesStatusCodes.STATUS_OK)
	{
		trace("Connecting to the room failed with status: " + e.status);
	}
	else
	{
		trace("Connecting to the room was successfull");
	}
}
```
### Connecting players ###
To be notified when all players are connected, your game can use the ```RealTimeEvents.ROOM_CONNECTED``` callback. Your game can also use the ```RealTimeEvents.ROOM_STATUS_UPDATED``` listener to monitor the connection status of the participants. Based on the participant connection status, your game can decide whether to start or cancel the gaming session.

**NOTE:** The player ID is not the same as the participant ID. A player ID is a permanent identifier for a particular user and is consistent from game to game. A participant ID is a temporary identifier that is valid only for a particular room. Players who were directly invited by name (such as via Google+ circles, in cases where that data is available) may have both a player ID and a participant ID. Players who joined the room via auto-match will only have a participant ID and not a player ID, to preserve anonymity. Even if you require players to log in with Google+, their player ID can only be used in Games APIs.

### Querying a participant's status ###
The [participant.status](http://myflashlab.github.io/asdoc/com/myflashlab/air/extensions/gameServices/google/multiplayer/Participant.html#status) property returns the current status of the participant. But make sure to call the [updateData()](http://myflashlab.github.io/asdoc/com/myflashlab/air/extensions/gameServices/google/multiplayer/Participant.html#updateData()) method first to retrive the latest participant information.

* [STATUS_INVITED](http://myflashlab.github.io/asdoc/com/myflashlab/air/extensions/gameServices/google/multiplayer/Participant.html#STATUS_INVITED): The participant has been invited but has not yet acted on the invitation.
* [STATUS_DECLINED](http://myflashlab.github.io/asdoc/com/myflashlab/air/extensions/gameServices/google/multiplayer/Participant.html#STATUS_DECLINED): The participant has declined the invitation.
* [STATUS_JOINED](http://myflashlab.github.io/asdoc/com/myflashlab/air/extensions/gameServices/google/multiplayer/Participant.html#STATUS_JOINED): The participant has joined the room.
* [STATUS_LEFT](http://myflashlab.github.io/asdoc/com/myflashlab/air/extensions/gameServices/google/multiplayer/Participant.html#STATUS_LEFT): The participants has left the room.

Your game can also detect if a participant is connected by calling [isConnectedToRoom](http://myflashlab.github.io/asdoc/com/myflashlab/air/extensions/gameServices/google/multiplayer/Participant.html#isConnectedToRoom).

Make sure to construct your game logic carefully to take each participant's status and connectedness into account. For example, in a racing game, to determine if all racers have crossed the finish line, your game should only consider the participants who are connected. Your game should not wait for all players in the room cross the finish line, because not all participants might be connected (for example, one or more players might have left the room or declined the invitation).

### Detecting when a player is disconnected ###
Your player might be disconnected from the room due to network connectivity or server issues. To be notified when the player is disconnected from the room, listen to ```RealTimeEvents.ROOM_STATUS_UPDATED``` and wait for the [EVENT_ON_DISCONNECTED_FROM_ROOM](http://myflashlab.github.io/asdoc/com/myflashlab/air/extensions/gameServices/google/multiplayer/realTime/RoomStatusUpdatedData.html#EVENT_ON_DISCONNECTED_FROM_ROOM) event.

```actionscript
function onRoomStatusUpdated(e:RealTimeEvents):void
{
	var data:RoomStatusUpdatedData = e.roomUpdateData;
	
	if(data.event == RoomStatusUpdatedData.EVENT_ON_DISCONNECTED_FROM_ROOM)
	{
		// you will leave the room automatically when this happens
	}
}
```

### Handling invitations ###
Once the player has signed in, your game may be notified of invitations to join a room created by another player. Your game should handle invitations for these scenarios. All you have to do is to listen to ```InvitationsEvents.RECEIVED``` and optionally join the room using the invitation ID as follow:
```actionscript
GameServices.google.invitations.addEventListener(InvitationsEvents.RECEIVED, onInvitationReceived);

function onInvitationReceived(e:InvitationsEvents):void
{
	var invitation:Invitation = e.invitation;
	
	// when you get the invitation id, you can join the game like below.
	// it's better to show a button to the player instead of automatically joining the room!
	GameServices.google.multiplayerRealTime.joinRoom(invitation.invitationId);
}
```
**NOTE:** There is a bug on the iOS SDK and the ```InvitationsEvents.RECEIVED``` may never be called! Google knows about this and they will probably fix it soon. We are also keeping an eye on this and as soon as it's fixed, we will update the ANE. cheers. to by pass this problem in iOS, you might consider loading the list of available invitations using the [load()](http://myflashlab.github.io/asdoc/com/myflashlab/air/extensions/gameServices/google/multiplayer/invitation/ApiInvitation.html#load()) method.
```actionscript
GameServices.google.invitations.addEventListener(InvitationsEvents.LOAD_RESULT, onInvitationsLoadResult);
GameServices.google.invitations.load(GameServices.SORT_ORDER_SOCIAL_AGGREGATION);

function onInvitationsLoadResult(e:InvitationsEvents):void
{
	var invitation:Invitation;
	for (var i:int = 0; i < e.invitations.length; i++) 
	{
		invitation = e.invitations[i];
	}
}
```

### The Invitation Inbox ###
The Invitation Inbox is an optional UI component that your game can display by calling [showNativeWindow()](http://myflashlab.github.io/asdoc/com/myflashlab/air/extensions/gameServices/google/multiplayer/invitation/ApiInvitation.html#showNativeWindow()). The Inbox displays all the available invitations that a player received. If the player selects a pending invitation from the Inbox, your game should accept the invitation and launch the game screen.

### Sending messages ###
Your game can only send messages to connected participants. To send a message, your game can use either the [sendReliableMessage()](http://myflashlab.github.io/asdoc/com/myflashlab/air/extensions/gameServices/google/multiplayer/realTime/ApiRealTime.html#sendReliableMessage()) or [sendUnreliableMessage()](http://myflashlab.github.io/asdoc/com/myflashlab/air/extensions/gameServices/google/multiplayer/realTime/ApiRealTime.html#sendUnreliableMessage()) method, depending on the kind of message to send.

For example, to send a reliable message to another participant:
```actionscript
var token:int = GameServices.google.multiplayerRealTime.sendReliableMessage("my reliable message", "roomId", "otherParticipantId");
trace("send message with token: " + token);
```

Alternatively, your game can use the [sendUnreliableMessage()](http://myflashlab.github.io/asdoc/com/myflashlab/air/extensions/gameServices/google/multiplayer/realTime/ApiRealTime.html#sendUnreliableMessage()) method to send a broadcast message to all participants or one or more particular participants.
```actionscript
var state:int = GameServices.google.multiplayerRealTime.sendUnreliableMessage("unreliable message", "roomId", []);
if (state != GamesStatusCodes.STATUS_OK) trace("there was a problem sending the message!");
```

### Receiving messages ###
When your game receives a message, it is notified by the ```RealTimeEvents.MESSAGE_RECEIVED``` listener.
```actionscript
GameServices.google.multiplayerRealTime.addEventListener(RealTimeEvents.MESSAGE_RECEIVED, onMessageReceived);

function onMessageReceived(e:RealTimeEvents):void
{
	var msg:Message = e.message;
	trace("isReliable = " + msg.isReliable);
	trace("senderParticipantId = " + msg.senderParticipantId);
	trace("messageData = " + msg.messageData);
}
```

### Leaving the room ###
To leave the room, call [leave()](http://myflashlab.github.io/asdoc/com/myflashlab/air/extensions/gameServices/google/multiplayer/realTime/ApiRealTime.html#leave()). After you leave the room, wait until you receive a call to the ```RealTimeEvents.ROOM_LEFT``` before attempting to start or join another room.