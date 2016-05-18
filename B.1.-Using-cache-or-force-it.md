When calling different Game Services API calls, there is a parameter known as ```$immediate``` or sometimes ```$forceReload``` which it's job is to make sure the API call you have triggered is effected immediately. Take a look at the asdoc for the [unlock()](http://myflashlab.github.io/asdoc/com/myflashlab/air/extensions/gameServices/google/achievement/ApiAchievements.html#unlock%28%29) method or the [load()](http://myflashlab.github.io/asdoc/com/myflashlab/air/extensions/gameServices/google/achievement/ApiAchievements.html#load%28%29) method for example.

BUT, this only works on the Android side! The native iOS SDK does not have such a feature and all the calls will use the SDK cache by default. at least with the current version of the official SDK by Google. 

As it's obvious, when you are forcing the Android SDK to commit changes to Google servers immediately, the returned results will be delayed a few seconds. but when you are easy on that and let the cache system does it's job, you will notice that everything happens as fast as the iOS side.

We had a long fight here at myflashlabs office between the iOS and Android teams to decide if we must eventually let the end developers have access to this parameter or not! The Android team won the battle and the parameter IS available as you can see but it works on the Android side only of course.

In brief, If you wish the Android and iOS side perform the method calls with an equivalent speed, just turn the ```$immediate``` or ```$forceReload``` parameter off when you are calling the methods.