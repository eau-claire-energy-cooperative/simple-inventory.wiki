The inventory system allows categorizing devices by their type. Different types can include different types of attributes and allow for more streamlined groupings. By default the __Computer__ device types will be created. This is the reference type and is typically what is used when adding Windows based computers using the Updater PowerShell script. 

## Managing Device Types

Under the __Manage__ menu you can view the currently defined device types. In this list you'll see the number of data attributes this type has as well as how many assets are currently assigned to this type. The _slug_ attribute is value you'd use when specifying this device type using the API. 

## Device Type Settings

When creating or editing a device type the following settings are available: 

### Device Type Name

The name of this type as you want it to appear throughout the site. 

### Icon

The icon associated with this device type. This will be shown throughout the site and is specified by using the [font awesome](https://fontawesome.com/v5.15/icons?d=gallery&p=2) CSS class name. The default icon is a desktop computer using the class `fa-desktop`. 

### Attributes Allowed 

Many data attributes are available for each device type. Use CTL-Click to highlight which attributes you want to set for this device type. These are the only attributes you'll be able to set when creating, editing, or viewing devices of this type. Not all attributes make sense for all kinds of devices. 

### Allow Decommissioning 

The Decommission process makes the most sense for PCs; but there may be other devices you want this to apply to. Decommissioning moves a device off the main inventory window but retains it's attributes for reference later. Checking _No_ here will remove the option for devices of this type. 

### Check Running Status

If you've allowed checking of device status' on the [settings](Settings) page this will allow it for this type of device. On the info page for these devices a "ping" check will attempt to see if this device is available on the network. 

### Exclude AD Compare

Devices excluded from Active Directory comparisons will not be used when looking in Active Directory. You'll want to set this to _Yes_ for devices you aren't also adding to your Active Directory environment or you'll get a lot of false information when using AD Sync. 