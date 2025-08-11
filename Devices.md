Managing devices, or assets, is the main function of the system. Once [Locations](Locations) and [Device Types](Device-Types) are setup you can begin to record individual assets. To do this automatically see information regarding the [Updater Powershell](Updater-Powershell-Script) script. 

## Current Inventory

The current inventory screen is the main dashboard for viewing all active devices. Fields displayed in this table can be customized in the [Settings](Settings) area; however the Device Type, Name, Location, and Last Updated date will always display. Columns can be sorted or searched to narrow down the field of view. 

From this page you can create a new device manually or import a series of devices using the top action buttons. Clicking on a device name will display more information about a particular device. 

## Device Info

![alt text](https://github.com/eau-claire-energy-cooperative/simple-inventory/raw/master/screenshots/Detail_Screen.PNG "Device Details")

The device information page shows all the detailed information about a particular device. The fields shown are chosen based on the available attributes for that Device Type. For ease of navigation attributes are broken up into categories: 

* General - overview information
* Hardware - hardware specific information
* Network - networking properties
* Licenses - any assigned licenses
* Notes - notes, if any are set
* Applications - assigned software, if any
* Services - available system services, if any

The __Actions__ menu contains additional functions that can be performed on this device.

### View History

From the __Actions__ menu a detailed history of all changes to this device can be viewed. This includes changes performed via the website, or from the API. For each entry a before and after snapshot is available to see the changed information. This information is limited to device specific attributes and does not include licenses or software information. 

![alt text](https://github.com/eau-claire-energy-cooperative/simple-inventory/raw/master/screenshots/Device_History.PNG "Device History")

## Decommissioning

From the __Actions__ menu of a device you can Decommission, or Delete, a device. While deleting simply removes the device and it's history, Decommissioning moves the device out of the active inventory but retains all it's attributes in a Read-Only state. This is useful for when you may need to keep history on a device but don't want to see it as an active inventory item. 

### Process

The decommissioning process starts by checking if the device is part of an active Checkout Request, or contains assigned Licenses. These must be fixed before anything else can happen. Additional information can also be entered such as if the device's hard drive was wiped, if the device has been recycled, or if it has been redeployed with a new name. 

Once confirmed the device is removed from the active inventory and all it's attributes moved the Decommissioned area. 

### Reviewing Decommissioned Devices

You can review decommissioned devices on the Decommissioned screen, available in the Devices menu. While most attributes are read-only you can update the HD Wipe and Recycled statuses should those change. 

Clicking on a device shows the device information in a format very similar to the Active Device information screen. The only difference is it cannot be edited. Normally a Scheduled Task is setup to permanently purge devices after a period of time, however an individual device can be manually deleted at any time. 