### ❓ Why no longer show album art on the locksceen on Android since version 11?

➡️ This feature has not been available since Android 11. Android had that feature from Android 5 through Android 10. Android 11 removed it, without explanation and despite protest.

See:
- [article in 9to5Google](https://9to5google.com/2020/08/02/android-11-lockscreen-art/)
- [comment at r/androidapps](https://www.reddit.com/r/androidapps/comments/i1ej83/google_we_no_longer_show_album_art_on_the_lock/)
- [comment at r/AndroidQuestions](https://www.reddit.com/r/AndroidQuestions/comments/xyqo0j/lockscreen_cover_art_for_android_12/) 


### ❓ Why are there no plans to implement Google/YouTube login?

➡️ Implementing Google/YouTube login would require a Google tracker for authentication, which would invade the privacy of all users. In addition, it would probably not be possible to publish the app on F-Droid.


### ❓ How to play video?

➡️ For now RiMusic not support video play.


### ❓ Why does it close after some time i have paused?

➡️ It usually happens because it is closed by Android after a certain time. It is recommended to enable Invincible service, setting no restrictions for RiMusic. This will keep it in memory even if it is not used for a long time.

### ❓ What permissions are used?
➡️ 
> **android.permission.INTERNET**
>> _Needed to connect to the Internet_

> **android.permission.ACCESS_NETWORK_STATE**
>> _Needed to check state of internet connection_

> **android.permission.POST_NOTIFICATIONS**
>> _Needed to run as a service_

> **android.permission.RECEIVE_BOOT_COMPLETED**
>> _Needed to start as a service after a device reboot_

> **android.permission.WAKE_LOCK**
>> _Needed to prevent the device from going into suspension if you are listening to a song_

> **android.permission.REQUEST_IGNORE_BATTERY_OPTIMIZATIONS**
>> _Needed to prevent the device from restricting battery use_

> **android.permission.READ_EXTERNAL_STORAGE**
>> _Needed, up to Android 10, in order to read the external folders to the space reserved for the application_

> **android.permission.WRITE_EXTERNAL_STORAGE**
>> _Needed, up to Android 10, in order to write on the external folders to the space reserved for the application_

> **android.permission.FOREGROUND_SERVICE**
>> _Needed to play music even if the screen is off or the app is closed_

> **android.permission.READ_MEDIA_AUDIO**
>> _Needed to read local songs_

> **android.permission.RECORD_AUDIO**
>> _Needed ONLY if you want to use the visualizer effect which is disabled by default. Permission is ONLY required if you enable the Visualizer option from the settings. (For more information see https://developer.android.com/reference/android/media/audiofx/Visualizer)_

> **android.permission.MODIFY_AUDIO_SETTINGS**
>> _Depends on **android.permission.RECORD_AUDIO** for only show the microphone settings page_


### ❓ This song cannot be player due to server restriction?

➡️ The song on YouTube is classified with the message "We recommend viewing to an adult audience". Requires confirmation of user acceptance to be reproduced.
Currently this condition is not managed by RiMusic.

### ❓ Is there a way to transfer playlist and favourites from ViMusic?

➡️ It is simple, from ViMusic create the backup and import it from RIMusic with restore. Backup and Restore feature are on Database settings.
