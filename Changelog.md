The changes contained in each public release of Message Counter's are described here.   
Message Counter releases now follow [Semantic Versioning](https://semver.org/).  
More than one major version can reuse the same or a variant of an existing code name.

# Change log by Releases
1. [Version 1.1 (Orthrus)](#version-11-orthrus)
2. [Version 1.2 (Pegasus)](#version-12-pegasus)
3. [Version 2.0 (Qiqirn)](#version-20-qiqirn)
4. [Version 2.1 (Reindeer)](#version-21-reindeer)
5. [Version 2.2 (Silversun)](#version-22-silversun)
6. [Version 2.3 (Silvermoon)](#version-23-silvermoon)
7. [Version 3.0 (Talisman)](#version-30-talisman)
8. [Version 3.1 (Talisman)](#version-31-talisman)
9. [Version 3.2 (Unicorn)](#version-32-unicorn)
10. [Version 3.3 (Valkyrie)](#version-33-valkyrie)
11. [Version 4.0 (Wyvern)](#version-40-wyvern)
12. [Version 4.1 (Xingtian)](#version-41-xingtian)

# Change logs

## Version 4.1 (Xingtian)
**Message Counter Version 4.1.0 (Mar 2019)**
 - [REMOVED] 'READ_SMS' permission removed for compliance with Google Play Policies
 - [CHANGED] Created a new app with all features for Alternate App Stores[#61](https://github.com/midhunhk/message-counter/issues/61)

## Version 4.0 (Wyvern)

**Message Counter Version 4.0.2 (Oct 2018)**
 - [FIXED] JobService scheduling issues [#55](https://github.com/midhunhk/message-counter/issues/55)
 - [CHANGED] Consume In-App Purchases [#57](https://github.com/midhunhk/message-counter/issues/57)
 - [CHANGED] Use new In-App products [#57](https://github.com/midhunhk/message-counter/issues/57)

**Message Counter Version 4.0.1 (Sep 2018)**
 - [CHANGED] Prevent multiple indexing at same time
 - [CHANGED] Set LaunchMode for MainActivity
 - [FIXED] Handle IllegalStateException when setting Fragment

**Message Counter Version 4.0.0 (Aug 2018)**
 - [CHANGED] Completely rewritten and redesigned [#43](https://github.com/midhunhk/message-counter/issues/43)
 - [CHANGED] New Architecture [#43](https://github.com/midhunhk/message-counter/issues/43)
 - [ADDED] Run time permissions [#43](https://github.com/midhunhk/message-counter/issues/43)

## Version 3.3 (Valkyrie)

**Message Counter Version 3.3.0 (Oct 2017)**
 - [ADDED] Bottom Navigation View [#25](https://github.com/midhunhk/message-counter/issues/25)
 - [CHANGED] App Navigation
 - [ADDED] Ignore List for Sent messages

## Version 3.2 (Unicorn)
**Message Counter Version 3.2.1 (Aug 2017)**
 - [ADDED] Support for counting Multi part Messages properly [#24](https://github.com/midhunhk/message-counter/issues/24)
 - [ADDED] Language Support - German [#15](https://github.com/midhunhk/message-counter/issues/15)
 - [FIXED] Toolbar theme issue on Preferences

**Message Counter Version 3.2.0 (May 2017)**
 - [CHANGED] Project to Android Studio format
 - [ADDED] Experimental feature to count messages sent when background service is offline [#16](https://github.com/midhunhk/message-counter/issues/16)

## Version 3.1 (Talisman)
**Message Counter Version 3.1.1 (February 2016)**
 - [ADDED] Messages sent in a week
 - [UPDATED] Navigation Drawer
 - [CHANGED] UI Tweaks
 - [REMOVED] Toolbar overflow menu moved to Navigation Drawer

**Message Counter Version 3.1.0 (September 2015)**
 - [UPDATED] Support library for more material support
 - [ADDED] In-App Donations! Donate to the project.
 - [CHANGED] UI Tweaks and screen reorganizations
 - [FIXED] Widget text getting truncated in French Language

## Version 3.0 (Talisman)
**Message Counter Version 3.0.5 (February 2015)**
 - [ADDED] More material design
 - [FIXED] Reported bugs for LG Devices
 - [ADDED] Support for Navigation Drawer
 - [CHANGED] Bring back Chart Fragment on popular demand
 - [FIXED] NPE when pressing hardware menu button on LG Devices
 - [FIXED] Chart fragment with new color scheme

**Message Counter Version 3.0.3 (December 2014)**
 - [REMOVED] Non Contact setting entry from preference screen
 - [FIXED] Usage of API 16 method causing app crash

**Message Counter Version 3.0.2 (December 2014)**
 - [REMOVED] Chart Fragment
 - [CHANGED] UI Redesign based on Material Design Principles
 - [CHANGED] Message Counter is enabled by default

## Version 2.3 (Silvermoon)
**Message Counter Version 2.3.2 (August 2014)**
 - [FIXED] Minor Bug fixes

**Message Counter Version 2.3.1 (July 2014)**
 - [FIXED] Force Close issues reported on some Xperia and HTC devices

**Message Counter Version 2.3.1 (July 2014)**
 - [ADDED] Widgets!
 - [ADDED] Added support for Portuguese language [#21](https://github.com/midhunhk/message-counter/issues/21)

## Version 2.2 (Silversun)
**Message Counter Version 2.2.9 (June 2014)**
 - [FIXED]    Service not restarting on App Update
 - [ADDED]    Minor UI Tweaks

**Message Counter 2.2.8 (May 2014)**
 - [ADDED]   Previous cycle stats
 - [CHANGED] Simplified UI

**Message Counter 2.2.7 (April 2014)**
 - [ADDED] Notification on reaching sent limit
 - [ADDED] Non intrusive loading screen

**Message Counter Version 2.2.6 (February 2014)**
 - [FIXED] Planned bug fixes for Sent SMS Count feature

**Message Counter 2.2.5 [January 2014]**
 - [CHANGED] About screen layout
 - [ADDED]   Sent SMS Counter
 - [CHANGED] Updated App Icon and color scheme to holo blue
 - [ADDED]   ShareActionProvider in ActionBar
 - [ADDED]   Different ActionBar logo
 - [ADDED]   Toggle count stat page content when enabled or disabled
 - [FIXED]   -1 messages sent

## Version 2.1 (Reindeer)
**Message Counter 2.1.30 [December 2013]**
 - [ADDED]   Preference screen and message from non contact preference
 - [ADDED]   Filter out non contact messages from chart screen

**Message Counter 2.1.28 [December 2013]**
  - [CHANGED] Animations' duration
  - [ADDED]   Display draft messages
  - [CHANGED] Message counts at a glance

**Message Counter 2.1.25 [December 2013]**
 - [CHANGED]  Disabled orientation change
 - [CHANGED]  Simplified message counts at a glance
 - [OPTIMIZED] Code and layout
 - [CHANGED]   Text block highlight color

**Message Counter 2.1.20 [December 2013]**
 - [CHANGED] Supports API 8 and above
 - [CHANGED] ViewPager implementation to support more devices
 - [CHANGED] Layout Improvements
 - [ADDED]   Minor animations
 - [CHANGED] About page moved as a fragment from menu
 - [OPTIMIZED] Operations
 
## Version 2.0 (Qiqirn)
**Message Counter 2.0.102 [November 2013]**
 - [ADDED]   Support for Spanish language 
 - [ADDED]   Share icon in actionbar

**Message Counter 2.0.99 [August 2013]**
 - [CHANGED] Built against API 18
 - [CHANGED] Colors in chart
 - [ADDED]   Share this app
 - [ADDED]   Support for large screens	
 
**Message Counter 2.0.96 [August 2013]**
 - [CHANGED] Color theme for chart
 - [CHANGED] Chart starts from 12'O clock position
 - [CHANGED] Start of Test in chart getting clipped  
 
**Message Counter 2.0.94 [July 2013]**
 - [FIXED]   Fix for Chart Size issues
 - [ADDED]   Text describing Other Senders in Chart Page
 - [ADDED]   Share app added in the menu 
 - [ADDED]   Experimental support for French language
 - [ADDED]   Section Heading styles for section headings

**Message Counter 2.0.84 [July 2013]**
 - [ADDED]   Sent message count
 - [OPTIMIZED] Optimizations

**Message Counter 2.0.80 [July 2013]**
 - [FIXED]   Project's name for AppStore
 - [FIXED]   Messages from same contact using multiple numbers was duplicated
 - [CHANGED] Changed the default contact image to platform default
 - [OPTIMIZED]	Optimizations

**Message Counter 2.0.68 [July 2013]**
 - [CHANGED] Change in the way contact info is read from sms table in the library
 - [CHANGED] Minor optimizations for Chart Display page
 - [FIXED]   Fixed a chart value calculation error

**Message Counter 2.0.64 [July 2013]**
 - [OPTIMIZED] General Optimizations 
 - [ADDED]   Added license popup
 - [FIXED]   No data shown on orientation change
 - [ADDED]   Added title with count of top message senders for the chart fragment
 - [ADDED]   Added an improved icon for the launcher
 - [ADDED]   Minor styles for total message count
 - [CHANGED] Reworded some strings to make it better
 - [REMOVED] Removed some debug log statements
 
**Message Counter 2.0.57 [May 2013]**
 - [CHANGED] Min SDK Version is 11, for ViewPager
 - [ADDED]   Using Fragments instead of ViewFlipper
 - [CHANGED] MainActivity so as to hold data for fragments
 - [ADDED]   Fragments for Chart and List
 - [ADDED]   List View is now Sorted based on messages sent by each user 
 - [CHANGED] Circular Progress bar style
 - [REMOVED] Removed Progressbars from fragments
 - [CHANGED] Added Progress Dialog in MainActivity 
 - [ADDED]   Added Apache Licence, Version 2.0

## Version 1.2 (Pegasus)
**Message Counter 1.2.58 [Feb 2013]**
 - [ADDED]   QuickContactBadge instead of Contact Image
 - [ADDED]   MaxRowsCount for Chart
 - [ADDED]   Color themes for the chart in library
 - [FIXED]   Correction for message count calculation
 - [ADDED]   Inbox as well as all message count
 - [CHANGED] Sorted the list in the chart based on the count

**Message Counter 1.2.53 [Feb 2013]**
 - [FIXED]   Contact images for contacts without images
 - [FIXED]   Errors in calculation of Message Counts for chart

**Message Counter 1.2.50 [Feb 2013]**
 - [ADDED]   SimpleGraphView for message counts
 - [ADDED]   Labels for SimpleGraphViews
 - [CHANGED] Application view set to portrait
 - [ADDED]   Removed the ToggleButton to switch views and instead using a ViewFlipper
 - [ADDED]   Fix for exception in Chart view if there are no messages
 - [CHANGED] Change in Layout
 
**Message Counter 1.2.40 [Jan 2013]**
 - [ADDED]   Menu options and About app page
 - [ADDED]   Content and layout for About page
 
**Message Counter 1.2.30 [Jan 2013]**
 - [ADDED]   Sort message sender's list based on count

**Message Counter 1.2.28 [Jan 2013]**
 - [FIXED]   Multiple bug fixes
 - [CHANGED] Added methods in ContactManager to fetch contactId from rawContactId

**Message Counter 1.2.20 [Jan 2013]**
 - [FIXED]   Null pointer caused by null contactId
 - [CHANGED] Reverted to using BaseAdapter as base class for the list

## Version 1.1 (Orthrus)
**Message Counter 1.1.1 [Jan 2013]**
 - [ADDED]   Initial Code Setup
 - [CHANGED] Fetch the number of messages in inbox
 - [ADDED]   Using AeAppsLibrary for common code