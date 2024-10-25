Utilizing the Licenses feature you can keep track of license expirations, as well as license keys assigned to individual devices. 

## Licenses

Creating a license allows you to specify the license name, as well as the vendor your purchase it through. This could be the license provider directly, or a third party re-seller. Any notes regarding the license, such as a direct contact for renewal, web address, etc can be set in the Notes field. Markdown is allowed here. Licenses are generally either perpetual (no expiration) or something that needs periodic renewal. If your license has an expiration date you can set it and the number of months prior to expiration you need to start the renewal process. 

Once created you will see a list of licenses on the main license page. The expiration date is color coded based on the reminder date. 

* Black - everything is fine
* Yellow - time to renew
* Red - past expiration

## License Keys

A license can contain one or more license keys. These are created and attached to the license. Additionally one license key could be valid for more than one device. This is adjusted by using the quantity field. Most common is 1 key per device. 

The license key table displays all keys, their quantity, and how many devices are assigned to that key. Clicking on the quantity will display all devices assigned. You can also see the license key on the information page for that device. Once the max quantity for a key is met you must remove the license from a device before you can reassign it to another. This can be done on the device page, or on the license key details page. 

### Deleting Keys and Devices

Devices cannot be decommissioned or deleted if they have a license key attached. This is done purposefully to draw attention to the licensed software so it can be properly removed, reassigned, or perhaps allowed to expire. 

Similarly a license key, or the license itself, cannot be deleted while a device is actively assigned to it. Again, this was done purposefully to avoid licensed software unwittingly left on devices. This helps ensure proper records are kept regarding the number of license keys in use, and where they are assigned. 

## Renewal Reminders

In the Scheduled Tasks area the __License Renewal Reminders__ task can be setup for email reminders. This will check all licenses with an expiration date and send email reminders starting at the configured reminder time period. Set this to run as often as necessary - once a month recommended - to kick-start the renewal process. 