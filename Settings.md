The Settings page has several areas where you can tweak the functionality of the web interface. Do note that by default all of these values are __not__ encrypted at rest in the database. You can set an encryption key to have them encrypted at rest using the [instructions for settings encryption](https://github.com/eau-claire-energy-cooperative/simple-inventory/wiki/Encrypting-Settings). It is best practice to do this after install. 

## General

This area controls basic functionality that applies to the program as a whole. 

__Authentication Method__ 

This setting controls how users are authenticated to the web interface. This can be one of two values Local Users or LDAP Connection. In each case you must setup the user within the Simple Inventory application in the Users area. If this is set to Local Users the user password will be stored in the local database and used for authentication. If the authentication method is set to LDAP, then the user password will be verified via the LDAP connection (specified in the setting below). The username must match the LDAP username for this to work. 

__Update Script Auth Key__

The Updater Powershell script has an ```-ApiAuthKey``` parameter that must be passed in to allow interactions with the REST API. The value passed to the script must match the value of this setting or the REST API will reject all requests. 

__Computer Ignore List__

Sometimes there are computers on the network that users log in to, but you don't want to show up in the Inventory system. This setting allows you to specify these machines, by machine name, and they won't be added to the database. Multiple computers can be listed with a comma in between each name. 

__Enable Computer Auto Add__

This controls if new computers should be automatically added to the Inventory system or if their attempts to update information should be rejected until an admin user adds them manually. When set to False (default) the process will work as follows: 

1. Updater script attempts to add new computer to database
2. Computer is rejected
3. Email is sent to admin users with new computer information, indicating it tried to add itself to the Inventory system
4. The admin can ignore this request or go in to the Computer Inventory screen and manually add the computer using the name listed. The next request to send information will succeed after this. 

When the value is set to True the process will work as follows: 

1. Updater script attempts to add new computer to database
2. Computer and it's information are all automatically allowed to be added
3. Admin users are emailed with a notification about the new computer with a link to it's information in the web interface.

__Inventory List Fields To Display__

Controls which fields are displayed in the table on the main inventory list page. All of the fields shown are collected, or can be collected, by the updater script. Highlighted fields will be displayed while the others are hidden. The table can get rather large when too many fields are displayed so best practice is to select those which help identify systems quickly in a list or during a sort. 

## Computer Detail Page
These settings control information on the Computer Detail page for individual computers in the inventory. 

__Show Computer Commands__

This controls whether additional commands should be shown in the Current Status area. If a computer is currently online (checked via ICMP Ping) then you can use these commands to remotely Shutdown or Reboot the computer. Note that these only work if the proper Admin properties have been setup below. 

__DNS Search Domain__

The DNS suffix of your domain, usually your domain.LOCAL. This is used to construct a DNS name to be used for ICMP Ping requests to check if a computer is currently running. 

__Shutdown Computer Message__

_Note: Only applicable if Show Computer Commands is set to true._ The message that will be shown if initiating a Shutdown command. 

__Admin Account__

_Note: Only applicable if Show Computer Commands is set to true._ The name of a domain administrator account. 

__Admin Password__

_Note: Only applicable if Show Computer Commands is set to true._ The password of a domain administrator account. 

__Fields To Display__

Controls which fields are displayed on the different tiles within the Computer Detail page. All of the fields shown are collected, or can be collected, by the updater script. Highlighted fields will be displayed while the others are hidden. 

## LDAP Settings

LDAP settings allow connection to an Active Directory system. This can be used for authentication (see above) or to [compare the Inventory database with AD](Active-Directory-Sync) to find missing/old computers. 

__LDAP Host and LDAP Port__

The IP address and LDAP port of a domain controller on your system. 

__LDAP Authentication Search Base__

_Note: Only applicable when using an LDAP Connection for authentication._ The OU containing users when using LDAP authentication. Should be in the format ```ou=OU Name,dc=domain,dc=local```. 

__LDAP Computer Search Base__

The OU containing computers on your domain. This will be searched as part of the Active Directory Sync process to find old computers or compare the Inventory system with computers in AD. Should be in the format ```ou=OU Name,dc=domain,dc=local```. 

__LDAP Username and LDAP Password__

The username and password of a user to authenticate LDAP for computer listings. 

## Mail Settings

These settings specify an outgoing mail server for use in sending admin email notifications. The settings here should be pretty self explanatory. 
