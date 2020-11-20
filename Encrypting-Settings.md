Encrypting your settings values is best practice, although it is not enabled by default. This ensures any sensitive values, like passwords, are stored in a non-readable state in the database. You will receive an alert at the top of the settings page prompting you to do this. 

### Enabling Encryption

__You must do things in this order to avoid messing up your DB settings.__

The first step to enabling encryption is to rename the ```app/Config/custom.ini.default``` file to simply ```custom.ini```. This is a non-versioned file where you can set the encryption key you wish to use. This file will not be overwritten during updates. In the file set your encryption key using a string greater than 32 bytes. Use the 512 bit SHA key on [https://keygen.io/](https://keygen.io/) to have one randomly generated for you. Do not touch the ```Settings.encrypt``` value yet. Save this file. 

Once your encryption key is set log in to the inventory site and navigate to the Settings page. Once this page has loaded now you can enable encryption by setting the ```Settings.encrypt``` value to __true__ in the ```custom.ini``` file. Save this file and then on your open browser window hit UPDATE to update the settings. This will send the current settings to the server, encrpyt them, and save them. If you don't do this the system will attempt to decrypt settings that have not been encrypted and cause issues with your system. 

Once the settings page reloads the encryption prompt will disappear. All of your settings values are now encrypted at rest in the database. 