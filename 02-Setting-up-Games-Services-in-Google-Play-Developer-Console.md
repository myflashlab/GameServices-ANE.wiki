For your game to be able to connect to Google servers, you need a client ID and for this reason you need to register your package name into Google Play Console. *NOTE: If you don't have experience in retrieving the fingerprints from .p12 certificates, you might find this step a bit confusing.* But take your time and study [this page here](https://developers.google.com/games/services/console/enabling) and Google will tell you how to setup the Game Services in your Google Play Console.

At the end of this step, you must have your Game Services OAuth2 Client ID which looks something like this
```
 547360250816-d3gtu2bgtrql22dnr537dohoksl1lj9e.apps.googleusercontent.com
```
Take note of this string because later you will have to insert it into your air manifest .xml file. This is how your app will correctly connect to the Game Services on Google servers.