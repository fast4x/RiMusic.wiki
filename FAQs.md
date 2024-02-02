### ❓ Is RiMusic a legal app?

➡️ The app is legal because it is opensource and uses APIs that are published by YouTube and YouTube Music. RiMusic is just one of thousands of apps that play music from YT.
Remember that YT Music has many other features that in apps like RiMusic can not be added, just because those features are paid.

### ❓ How often is a new version released?
➡️ It is generally released every Friday between 15:00 and 23:00 UTC

### ❓ Why does it no longer show album art on the lockscreen since Android 11?

➡️ This feature has not been available since Android 11. Though present from Android 5 through 10, Android 11 removed it without explanation, despite protests.

See:
- [article in 9to5Google](https://9to5google.com/2020/08/02/android-11-lockscreen-art/)
- [comment at r/androidapps](https://www.reddit.com/r/androidapps/comments/i1ej83/google_we_no_longer_show_album_art_on_the_lock/)
- [comment at r/AndroidQuestions](https://www.reddit.com/r/AndroidQuestions/comments/xyqo0j/lockscreen_cover_art_for_android_12/) 


### ❓ Why are there no plans to implement Google/YouTube login?

➡️ Implementing Google/YouTube login would require a Google tracker for authentication, which would invade the privacy of all users. Additionally, it would likely not be possible to publish the app on F-Droid.


### ❓ How to play video?

➡️ RiMusic currently does not support video playback.


### ❓ Why does the app close automatically after I pause it for a while?

➡️ This usually happens because Android automatically closes the app after a certain period of inactivity. To prevent this, we recommend enabling the Invincible Service and setting no restrictions for RiMusic. This will allow the app to stay in memory even if it's not actively used for a long time.

### ❓ What permissions are used?
| Permission| Why|
| :-------- | :------- |
**android.permission.INTERNET** | Needed to connect to the Internet
**android.permission.ACCESS_NETWORK_STATE** | Needed to check state of internet connection
**android.permission.POST_NOTIFICATIONS** | Needed to run as a service
**android.permission.RECEIVE_BOOT_COMPLETED** | Needed to start as a service after a device reboot
**android.permission.WAKE_LOCK** | Needed to prevent the device from going into suspension  you are listening to a song (if enabled Keep Screen On in settings)
**android.permission.REQUEST_IGNORE_BATTERY_OPTIMIZATIONS** | Needed to prevent the device from restricting battery use
**android.permission.FOREGROUND_SERVICE** | Needed to play music even if the screen is off or the app is closed
**android.permission.FOREGROUND_SERVICE_MEDIA_PLAYBACK** | (ADDED FROM VERSION 0.6.20) Like **android.permission.FOREGROUND_SERVICE**
**android.permission.FOREGROUND_SERVICE_DATA_SYNC** | (ADDED FROM VERSION 0.6.20) Needed to download songs
**android.permission.READ_MEDIA_AUDIO** | Needed to read local songs
**android.permission.RECORD_AUDIO** | Needed ONLY if you want to use the visualizer effect which is disabled by default. Permission is ONLY required if you enable the Visualizer option from the settings. (For more information see https://developer.android.com/reference/android/media/audiofx/Visualizer)
**android.permission.MODIFY_AUDIO_SETTINGS** | Depends on **android.permission.RECORD_AUDIO** for only show the microphone settings page
**android.permission.REQUEST_INSTALL_PACKAGES** | (ADDED FROM VERSION 0.6.20) Needed for in app check update and install directly
**android.permission.READ_EXTERNAL_STORAGE** | **(REMOVED AND NOT NEEDED FROM VERSION 0.6.19)** In order to read the external folders to the space reserved for the application
**android.permission.WRITE_EXTERNAL_STORAGE** | **(REMOVED REMOVED AND NOT NEEDED FROM VERSION 0.6.19)** In order to write on the external folders to the space reserved for the application

### ❓ This song cannot be played due to server restriction?

➡️ If a song on YouTube is classified with the message "We recommend viewing to an adult audience", playing such songs requires user confirmation. RiMusic currently doesn't handle it.


### ❓ Is there a way to transfer playlists and favourites from ViMusic?

➡️ It's simple: create a backup from ViMusic and import it into RiMusic using the restore feature. Both backup and restore features are found within the Database settings.

### ❓ Icon explanation

| Icon | Meaning |
| :-------- | :------- |
<img src="https://raw.githubusercontent.com/fast4x/RiMusic/master/assets/ionicons/download.svg" width="20"> | download all
<img src="https://raw.githubusercontent.com/fast4x/RiMusic/master/assets/ionicons/outline/download-outline.svg" width="20"> | remove all downloaded
<img src="https://raw.githubusercontent.com/fast4x/RiMusic/master/assets/icons/enqueue.svg" width="20"> | enqueue
<img src="https://raw.githubusercontent.com/fast4x/RiMusic/master/assets/ionicons/shuffle.svg" width="20"> | shuffle
<img src="https://raw.githubusercontent.com/fast4x/RiMusic/master/assets/ionicons/lock-closed.svg" width="20"> | lock/unlock ordering
<img src="https://raw.githubusercontent.com/fast4x/RiMusic/master/assets/ionicons/ellipsis-horizontal.svg" width="20"> | menu playlist
<img src="https://raw.githubusercontent.com/fast4x/RiMusic/master/assets/ionicons/search.svg" width="20"> | search in playlist
<img src="https://raw.githubusercontent.com/fast4x/RiMusic/master/assets/icons/recent-played.svg" width="20"> | order by recently played
<img src="https://raw.githubusercontent.com/fast4x/RiMusic/master/assets/icons/arrow-up-right.svg" width="20"> | order by position
<img src="https://raw.githubusercontent.com/fast4x/RiMusic/master/assets/ionicons/trending-up.svg" width="20"> | order by most played
<img src="https://raw.githubusercontent.com/fast4x/RiMusic/master/assets/ionicons/text.svg" width="20"> | order by title
<img src="https://raw.githubusercontent.com/fast4x/RiMusic/master/assets/ionicons/person.svg" width="20"> | order by artist
<img src="https://raw.githubusercontent.com/fast4x/RiMusic/master/assets/ionicons/arrow-up.svg" width="20"> | sort order asc/desc for all order option
<img src="https://raw.githubusercontent.com/fast4x/RiMusic/master/assets/ionicons/add.svg" width="20"> | add in playlist
<img src="https://raw.githubusercontent.com/fast4x/RiMusic/master/assets/ionicons/bookmark.svg" width="20"> | bookmark

