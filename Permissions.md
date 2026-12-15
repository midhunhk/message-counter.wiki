## Permissions in version 6.0
| Permission | Why |
|---|---|
| Read SMS | To count the messages you send: when each was sent, the number (for the ignore list) and the length of the text (to count multi-part messages). Only the counts are stored |
| Read contacts (optional) | To show names and photos in the list of people you message most. Asked for only when you open that list |
| Show notifications | To tell you when you reach your limit (Android 13 and later) |
| Run at startup, prevent the phone from sleeping, view network connections, run in the foreground | Added by Android's WorkManager library, which counts new messages in the background. None of these give internet access |

The app has **no internet permission**, so it cannot send anything off your phone. Versions 4.1.1 to 5.1.1 also had the Internet permission, for Firebase Analytics; it was removed in 6.0. See the [[Privacy Policy]].

## Google Play Policies
[Version en español](https://github.com/midhunhk/message-counter/wiki/Permissions-ES) | [Deutsche Version](https://github.com/midhunhk/message-counter/wiki/Permissions-DE) | [Version française](https://github.com/midhunhk/message-counter/wiki/Permissions-FR) | [Versão em português](https://github.com/midhunhk/message-counter/wiki/Permissions-PT)  

`Continue for English Version`  

Effective March 2019, Google Play restricts the [Use of SMS or Call Log permission groups](https://support.google.com/googleplay/android-developer/answer/10208820).
In-order to comply with these policies, we had to remove the core functionality of the app which is distributed via Google Play Store. 

Note that this restriction is applicable to all apps distributed on Google Play, including other message counter apps.

### Possibilities Explored
We did explore the possibilities to go forward.
 - Stop the development and support of the app completely  
 - Distribute via other distribution channels since this restriction is only for Google Play

### Background
The latest Google Play Policies state:

> You should only access Call Log or SMS permissions to enable your app’s core functionality.
> Core functionality is the main purpose of the app. It’s the feature most prominently documented and promoted in the app’s description; no other feature is more central to the app’s functionality. If this feature isn’t provided, the app is “broken” (for example, won’t perform as a user would expect).

Google does provide for exceptional scenarios, whereby temporary exception to apps that aren’t default SMS, Phone or Assistant handlers may be given when:

 - Use of the permission provides core app functionality to users
 - There is currently no alternative method to provide the core functionality  

Exceptional uses listed by Google includes Caller ID, spam detection and blocking; connected device companions; cross-device synchronization or transfer of SMS or calls; SMS-based financial transactions and related activity; and proxy calls (VoIP calling). If the app falls within these exceptions, Google may grant approval, implying a discretionary power in the hands of Google.

### Removal from Google Play
Although we filled in the personal form stating that accessing SMS is a Core feature of the app, this was not approved since it is not part of the exceptional scenarios they have listed. Hence the app was removed from Google Play Store in March 2019. 

### Present Situation
From 2019 the version on Google Play did not have the core functionality, and feature updates were provided through other sources. In December 2026, with version 6.0, the Play listing was unpublished. The full app is now distributed through [GitHub Releases](https://github.com/midhunhk/message-counter/releases/latest); see [[Alternate Sources]].

### Further Reading
 - https://support.google.com/googleplay/android-developer/answer/10208820
 - https://proandroiddev.com/no-more-sms-call-log-permissions-now-what-9b8226de7827