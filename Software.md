## Applications

The Applications area allows you to create applications that can be assigned to devices. It will also list all applications currently in the system and show how many devices they are assigned to. 

### Creating Applications

Creating applications can be done manually but the easiest way is to let them auto populate through the updater PowerShell script (for Windows machines). If an application doesn't show up, or you have non-Windows devices, you can create and assign the application manually. 

Keep in mind that devices which do report automatically with PowerShell will clear and re-add their application list automatically. This means manually assigned applications will be removed at the time of an auto update. In general it's best to pick manual vs auto for your device type at the time of creation. 

### Monitoring Applications

It is possible to "watch" a particular application through the use of the monitoring toggle. This creates an alert when devices with this application are found. Click the watch icon to turn on monitoring, and click it again to remove. 

A use case for this might be watching an older version of an application that is supposed to get updated automatically. You can keep a watch on exactly how many devices still have this application installed (or are reporting they do). 

## Lifecycles

Many applications have some type of lifecycle. This lifecycle includes new versions, and perhaps even planned deprecation. For many applications this lifecycle is handled automatically; browsers will generally keep themselves up to date. For other applications however this is a more manual process due to organization requirements or complex pre-requisites. 

Defining a Lifecycle for a particular software version allows better tracking of what devices are using it, when it should be updated, and how it should be updated. Using cron syntax an update check date can be calculated. This allows for some reminders on if a vendor should be contacted or downtime scheduled for a particular application. Notes can also be made about update procedures, links, or other issues that should be known. 

## Licensing

Compared to the other two areas Licensing is pretty straightforward. Here you can record licenses for specific applications and assign them to devices. The license will show up on the information page for the device, and can be reassigned if needed. Devices that have licenses applied to them will not be allowed to be decommissioned or deleted until the license is re-assigned. Licenses can be set to UNUSED as well. 