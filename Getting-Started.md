This guide is meant for those starting from a new install, after following the [Install instructions](https://github.com/eau-claire-energy-cooperative/simple-inventory/blob/master/INSTALL.md). You should have a working web interface and be able to log in with the default credentials of __admin__ and __pass__. 

## Navigation

Upon login you'll be greeted with the Dashboard screen, there isn't much here yet. For details on the various components check out the [Dashboard]() page area. Utilizing the side menu you'll see several options: 

* Devices - organize device types and view current assets
* Software - manage software, licenses, and operating systems
* Scheduled Tasks - schedule email reminders
* Tools - logs and settings

Under the __Tools__ menu find the Settings page to setup basics about your system. 

### Settings 

The most important settings to set up initially are: 

* Api Auth Key - change this from the default
* Mail Setttings - for outgoing mail

If you plan on utilizing LDAP integration you can also set that up as well. The rest of the settings are explained in the [Settings area](Settings). 

### Users

Next navigate to the __Tools->Users__ area. Create a new user and enable emails. Log out from the default admin and log back in as your new user. The default admin can now be deleted. 

## Scheduled Tasks

Next navigate to __Scheduled Tasks__. The most important one to setup initially is the Send Emails task. It is recommended to set this up with a schedule of _* * * * *_. This will check the email queue every minute and send any messages. 

### Testing email 

With the email task set up you can now test sending an email. Navigate to the Users area and click the Test Email button next to a user. This will send a test message to verify the email settings. 

## Adding Devices

Now that the basics are working you can set up additional [Locations](Locations) and [Device Types](Device-Types) to start recording your assets. A basic _Computer_ device type is setup by default. Read over the [Devices](Devices) page for more details on creating assets and device administration. 