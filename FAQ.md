# Frequently Asked Questions

##1. Sent Message count mismatch
It has been noticed that at times, the sent count is not updated correctly by the app. We use a background service to track whenever you send an SMS. Android kills background services and apps when there is a need for memory. This is a known Android feature and SMSes sent during this time before the service was restarted will not be counted.

You can make sure that the service is running by going to Settings -> Apps -> Running and check if Message Counter service is running. If it is, your sent messages should be counted correctly.

##2. Incorrect translations
If you notice any incorrect translations, kindly report with the correct translations so this can be updated. The developer is not native to the additional languages supported by this application and uses Google Translate for translation purposes. Kindly send an email to [aeapplabs-support at live.in](sendto:aeapplabs-support@live.in)