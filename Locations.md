The locations area allows you to setup physical, or logical, location groups for devices in the system. These could correspond to areas within a building (Lobby, Garage, etc), physical locations (Building A, Building B) or logical groups (Testing, Production). Each device can only be assigned to one location, but there are a few special cases where locations can be automatically assigned by components of the inventory system. 

## Managing Locations

Managing locations is fairly simple from the Locations dashboard area. You will see a list of locations, and how many devices are assigned to each one. Clicking the star button sets a default location (see below). Editing a device allows you to change the name or Auto Location expression. Changing the name will take effect for any device linked to that location. It many cases this is easier than trying to create and move devices to a new location. 

### Device Checkout Location

If utilizing the [Device Checkout](DeviceCheckout) feature you must specify a checkout location via the [settings](Settings) page. When a device is checked out it is moved automatically to this location and will return to it's original location when checked back in. It is useful to set this location to something like Remote Work or On Loan so devices in use can be easily grouped and found. 

## Auto Location

The auto location feature is a way to automatically set devices into specific locations. It can do this in two different ways: 

1. Utilizing LDAP to check the Location field for the device (for Windows devices)
2. Parsing the device name for a matching [regular expression](https://en.wikipedia.org/wiki/Regular_expression)

These methods can be used separately, or in combination. If used together LDAP is checked first, and then the regular expressions. Trying to select a location automatically only happens when the device is created, and only if using the Auto Add feature in the settings. If you manually move a device to other locations this will not be changed later. 

### LDAP

For LDAP matching to work you must first have a working LDAP connection with a Computer Search Base setup in the [Settings](Settings). When a device is added via the [REST API](API), and Auto Add is enabled, it will search LDAP for the device based on the device name. If a match if found and the location field is filled in within LDAP it will try and match this location to a valid Inventory location. 

It's important to note that the LDAP value must match a location already set up within the inventory system. If not match is found Auto Location will attempt to match based on a regular expression next. Below is a screenshot of where to set locations within Active Directory. 

![alt text](https://github.com/eau-claire-energy-cooperative/simple-inventory/raw/master/screenshots/LDAP_Location.png "Setup LDAP Location")

### Regular Expression Matching

Within the edit page of each location you can specify a regular expression that will be used to try and match on the device name. When a device is added via the Auto Add feature the first matched regular expression will associate with that location. Imagine an example where you're adding a computer named __NY-WAREHOUSE-01__. This device is in the New York location and located within the Warehouse. In the inventory system you have the following locations setup, each with a different auto location expression:

| Location | Expression |
|----------|------------|
|New York Office | (NY-OFFICE-\d+)
|New York Field | (NY-WAREHOUSE-\d+)\|(NY-GARAGE-\d+) |
|Chicago Office | (CH-OFFICE-\d+)
|Chicago Field | (CH-WAREHOUSE-\d+)\|(NY-GARAGE-\d+) |
| Unknown |  |

When the device is added it will match with the expression associated with the New York Field location. A device with the name __NY-GARAGE-02__ would also match with that same location. Using expressions you can map your device naming structure to your specific locations. Also note that you do not need to use auto location expressions at all for a location and can ignore them completely. 

### Default Location

The default location is the fallback location for any device that is not explicitly given a location, or fails to find one using the Auto Location feature. A default location must be set or devices will not Auto Add as there is no fallback. 