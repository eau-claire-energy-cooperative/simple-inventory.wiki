Active Directory Sync can be found under the __Manage__ menu in the left hand navigation. This will allow you to compare the Inventory system with your Active Directory system in a few different ways. This will help admins to find computers that may need to be added or decommissioned.

Do note that this area is only accessible if the LDAP Computers Search Base setting is set in the [Settings](Settings) area. Additionally the _Exclude AD Compare_ setting must be set to __No__ for [device types](Device Types) that you want to compare with Active Directory.

## Compare AD to Inventory

This section compares the computer names in the Inventory system to the ones found in the LDAP search path specified in the settings. This can be useful if you are trying to find out if there are computers in AD that are not linking up to the Inventory system correctly. Each computer listed here will have one of two statuses: 

* Not in Inventory - these are computers that exist in AD but are not in the Inventory system
* Not in Active Directory - these are computers that are in the Inventory system but not in AD. 

## Find Old Computers

This will check the ```lastlogontimestamp``` attribute of the Computer object. Displayed will be the last AD login recorded for this computer in the table. By default you will see computers that have gone 30 days since their last login. Using the dropdown menu this can be changed to 30, 60 or 90 day increments. 