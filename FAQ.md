# Frequently Asked Questions

1. **General questions**
   1. [Why isn't the app on Google Play?](#11-why-isnt-the-app-on-google-play)
   2. [Where do I download it?](#12-where-do-i-download-it)
   3. [I had the Google Play version. How do I switch?](#13-i-had-the-google-play-version-how-do-i-switch)
   4. [Permissions and privacy](#14-permissions-and-privacy)
   5. [My count looks wrong](#15-my-count-looks-wrong)
   6. [Does it count RCS or chat messages?](#16-does-it-count-rcs-or-chat-messages)
   7. [Incorrect translations](#17-incorrect-translations)
2. **For version 3.3 and below**
   1. [Sent message count mismatch / does not count](#21-sent-message-count-mismatch--does-not-count)
   2. [Received count is displayed correctly, while sent count is not](#22-received-count-is-displayed-correctly-while-sent-count-is-not)

***

## General questions

### 1.1 Why isn't the app on Google Play?
To count the messages you send, the app needs permission to read your SMS history. Since 2019, Google Play only allows that permission for apps that are the default SMS, phone or assistant app, and counting messages isn't an allowed use. From 2019 the Play version had to work without it, so it could no longer count. In December 2026 the Play listing was unpublished, and the full app is distributed from GitHub instead. See [Permissions](Permissions#google-play-policies) for the background.

### 1.2 Where do I download it?
From [GitHub Releases](https://github.com/midhunhk/message-counter/releases/latest), the only official source. [Obtainium](https://obtainium.imranr.dev/) can install it from there and keep it up to date. Install steps are on the [website](https://midhunhk.com/message-counter/#install). See [[Alternate Sources]].

### 1.3 I had the Google Play version. How do I switch?
Install the APK from GitHub. If Android says the app can't be installed over the existing one, uninstall the Play version first. Uninstalling deletes its counts and ignore list.

### 1.4 Permissions and privacy
Version 6.0 asks for:
* **SMS**: to count the messages you send. It reads when each message was sent, the number, and the length of the text, to count multi-part messages. It stores only the counts.
* **Contacts** (optional): to show names and photos in the list of people you message most. It asks only when you open that list.
* **Notifications**: to tell you when you reach your limit.

The app has no internet permission, so it cannot send anything off your phone. It has no ads or analytics. See the [[Privacy Policy]] and [[Permissions]].

### 1.5 My count looks wrong
First check the cycle start date in Settings and the numbers on your ignore list. Messages that failed to send are not counted, and a long message sent in several parts counts as several. If the count is still wrong, please [open an issue](https://github.com/midhunhk/message-counter/issues) with your Android version and phone model.

### 1.6 Does it count RCS or chat messages?
No. It counts SMS text messages, which are the ones most plans limit. RCS chats and apps like WhatsApp use mobile data or Wi-Fi.

### 1.7 Incorrect translations
If you notice an incorrect translation, please report it with the correct text so it can be updated. The developer is not a native speaker of the other languages the app supports. You can [open an issue](https://github.com/midhunhk/message-counter/issues) or email aeapplabs-support at live.in.

## For version 3.3 and below
Version 4.0 was a complete rewrite. These answers apply only to older versions.

### 2.1 Sent message count mismatch / does not count
It has been noticed that at times, the sent count is not updated correctly by the app.

We use a background service to track whenever you send an SMS. Android kills background services and apps when there is a need for memory. This is a known Android feature and SMSes sent during this time before the service was restarted will not be counted.

It has been noted that if you use a **_task killer or memory cleaner_**, the background service may get stopped.

1. First of all make sure that you have enabled the "Count Sent Messages" in the application settings. Once all set, you should see more details in the "Counter" page. At this point, the background service that counts sent messages should be started.

2. You can make sure that the service is running by going to Settings -> Apps -> Running and check if Message Counter service is running. If it is, your sent messages should be counted correctly.

3. We have only tested this app in a generic list of devices, ROMS and firmwares. If by any chance your specific device does not support any feature required by the app, the sent count may not be displayed correctly.

### 2.2 Received count is displayed correctly, while sent count is not
Received count is displayed from the messages database stored in your phone, while the sent message counts are calculated by a service which can only count messages that are sent once it is started. See 2.1, or send a message and check back to see if it is updated correctly.
