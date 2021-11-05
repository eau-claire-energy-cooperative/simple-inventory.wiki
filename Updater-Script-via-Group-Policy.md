The easiest way to make sure that updated information is always available for Windows PCs is to use the [PowerShell Updater Script](https://github.com/eau-claire-energy-cooperative/simple-inventory/blob/master/updater/inventory_updater.ps1). This script collects various information about the workstation and uploads it to the site. While it can be run manually, best practice is to set it up to run on each computer login for the workstations in your organization. This guide will attempt to explain how to setup the script as part of Group Policy on a Windows Domain. It is assumed that basic knowledge of your domain and how to setup group policy is known. You will need to be an Administrator on your system, or at least have privileges to create and edit Group Policies. 

### Download The Script

Before starting, log in to the Active Directory server in your domain. 

You can download the script [from source](https://github.com/eau-claire-energy-cooperative/simple-inventory/blob/master/updater/inventory_updater.ps1) or on your locally running installation it is available from the Downloads area of the site. Name this script `inventory_updater.ps1` and put it somewhere on the Desktop of your Active Directory Server. 

### Stage The Script

In order to be accessible across the domain, at login, the script will need to be moved to a network accessible directory. The easiest place to put it is in the [NETLOGON directory](https://www.windowstechno.com/what-is-netlogon-folder-in-active-directory/) since this is available within the domain namespace. Open a file explorer window and use the syntax `\\domainname\netlogon` to open the folder. Copy the `inventory_updater.ps1` file to this folder. 

### Create the GPO

Next, open the Group Policy Management MMC. You can add the script to an existing GPO if you are running other scripts at login but here we'll create a new one. Under the Group Policy Objects node, right-click and create a new GPO. Name it whatever you'd like to sound descriptive. Right-click the new GPO and edit it. The settings for a login script are under _User Configuration\Policies\Windows Settings\Scripts_. Find this and double click _Logon_. 

![GPO Settings Location](https://raw.githubusercontent.com/wiki/eau-claire-energy-cooperative/simple-inventory/images/gpo1.png)

In the PowerShell Scripts tab click add and then browse for the script. In the Nav bar type `\\domainname\netlogon` to quickly get to the NETLOGON directory and select `inventory_updater.ps1`. The script will also need some parameters to run. At the minimum it will need the URL of the Simple Inventory site, and the API Auth Key that you've set in the settings. An example parameter list would be: 

```

-Url http://localhost/inventory -ApiAuthKey passcode

```

Once set click OK and close out the GPO Settings Window. 

### Link GPO

In order to run this new policy must be linked to a node in your Active Directory. This is a user policy so it must be linked to an organization unit that contains domain users. In the Group Policy Management MMC find the OU you want to use, right click it, and select _Link and Existing GPO_. From here find the policy object you've created and link it. 

