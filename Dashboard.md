__This is a feature currently in testing. It will be available in Version 7.0 and above__

The default landing page of the inventory system is the Dashboard. This displays some summary information and historical information about the system. 

## Totals

Across the top of the page are a series of totals. Each of these can be clicked on to jump to more information. Many of these areas are also available via the left-hand menu. 

* Total Device Types - total number of [device types](Device-Types) available in the system. 
* Total Devices - total number of devices of any type. Clicking this goes to the main inventory search page. 
* Unique Applications - total number of unique [software applications](Software#applications) installed
* Lifecycle Checks Required - total number of [software lifecycles](Software#lifecycles) that actively needing checking.

## Checkout Requests

__If__ there is a new, or expired, [checkout request](Device-Checkout) in the queue it will be shown next. This is conditional and if you're not using the device checkout feature it won't be active at all. 

## Expiring Licenses

Next is a section to list any licenses that are expired, or due for renewal. The renewal reminder is based on the date set within the [licenses area](Licenses). This display is conditional if license expiration dates assigned and any fall within the criteria. 

## Recent Activity

The system logs a lot of different activities. A detailed list of these can be found in the __Tools->Logs__ area. The recent activity table displays activity associated with users within the web application. These are shown chronologically so a timeline can be seen of when devices were created, modified, or removed; and most importantly by whom. Activities that show up here include: 

* User logins
* Device add/remove/changed
* Lifecycle add/remove/changed
* Checkouts approved/denied/extended
* Devices checked in or checked out
* Device types added/removed
* Schedules created/removed
* Locations added/removed/changed
* Devices decommissioned
* Decommissioned devices hard drive or recycle status changed

