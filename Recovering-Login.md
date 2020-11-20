For a variety of reasons you may find yourself locked out of the system. Common reasons are wrong LDAP configurations, forgotten passwords, or incorrect settings encryption values. Whatever the case you can reset the password from the command line to at least get access back to the web pages. Before doing this you should set the [settings encryption value](https://github.com/eau-claire-energy-cooperative/simple-inventory/wiki/Encrypting-Settings) back to __false__ before doing this reset. This script will ignore the encryption setting when resetting the authentication type. 

To reset the authentication type back to local and reset the user passwords to a default state you can use the following command. You'll need physical access to the command line on the system where the inventory system is installed. Substitute the path for the actual path to your installation: 

```

/path/to/inventory/app/Console/cake -app /path/to/inventory/app AuthenticationReset

```

Once this completes all users will have their passwords reset to 'pass' and should be able to log in to the system. If your system was misconfigured you may need to reset values in the [Settings area](https://github.com/eau-claire-energy-cooperative/simple-inventory/wiki/Settings) of the site. 