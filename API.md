__This version refers to changes pending in version 7.0 and newer__

The Simple Inventory system uses a REST Application Programming Interface for sending data from the PowerShell Updater script to the web interface. This API can be utilized by other programs wishing to get information out of the system, or insert information in to the system. 

## Using the API

Before the API can be used by the Updater script, or any other program, the _Auth Key_ must be set in the [settings area](Settings). Once this is done it can be used to make calls to the API. The key must be set in the header of each request using the `X-Auth-Key` header name. 

Data is sent and returned to the API in Javascript Object Notation (JSON). The header content type must also be set to `application/json`. Examples are given below. 


## Endpoints

## Log `/api/add_log`

__/api/add_log [POST]__

Adds an entry to the system's log, viewable on the logs page in the web interface. 

__Example__
```
curl http://localhost/inventory/api/add_log -d '{"date": "YYYY-MM-DD HH:mm:ss", "logger": "Component Name", "message":"log this message", "level": "INFO|WARNING|ERROR"}' -X POST -H "X-Auth-Key: auth_key" -H "Content-Type: application/json"

{
  "type": "success",
}
```

## Applications `/api/applications`

__/api/applictions [GET]__

Get a list of applications assigned to a specific device. 

__Example__
```
curl http://localhost/inventory/api/applications?id=XX -X GET -H "X-Auth-Key: auth_key" -H "Content-Type: application/json"

{
  "type": "success",
  "result": [
  {
    "id": 3119,
    "name": "Teams Machine-Wide Installer",
    "version": "1.6.0.111666"
  }
  ]
}
```

__/api/applications [DELETE]__

Deletes all applications belonging to a specific device. Useful when you want to re-populate a device's application list using the POST method. 

__Example__
```
curl http://localhost/inventory/api/applications -d '{"id": XX}' -X DELETE -H "X-Auth-Key: auth_key" -H "Content-Type: application/json"

{
  "type": "success",
  "result": "Applications deleted for computer id XX"
}
```
__/api/applications [POST]__

Attaches one, or more, applications to a specific device. If the application does not exist in the database with the version given, it is added. The response contains the result of attempting to add each application, in the order they were sent. Each application needs the following attributes:

* Application - the name of the application
* Version - it's current version

__Example__
```
curl http://localhost/inventory/api/applications -d '{"id": XX, "applications": [{"application": "App Name", "version": "1.0"]}}' -X POST -H "X-Auth-Key: auth_key" -H "Content-Type: application/json"

{
  "type": "success",
  "result": [
  {
    "type": "success",
    "message": "Application added for computer id XX"
  }
  ]
}
```

### Device Type /api/device_type

__/api/device_type/ [GET]__

Returns a list of all device types and their settings values. 

__Example__

```
curl http://localhost/inventory/api/device_type -X GET -H "X-Auth-Key: auth_key" -H "Content-Type: application/json"

{
  "type":"success",
  "result": [
  {
    "id":"1",
    "name":"Computer",
    "slug": "computer",
    "icon":"desktop-classic",
    "attributes":"CurrentUser, SerialNumber,Manufacturer,Model,OS,CPU,Memory,DriveSpace,IPAddress",
    "check_running":"true",
    "allow_decom":"true",
    "exclude_ad_sync":"false"
  }
  ]
}

```

### Disk `/api/disk`

__/api/disk/ [GET]__

Retrieve the disk information for a specific device. Not that disk space sizes are in bytes. 

__Example__
```
curl http://localhost/inventory/api/disk?comp_id=XX -X GET -H "X-Auth-Key: auth_key" -H "Content-Type: application/json"

{
  "type":"success",
  "result":[
  {
    "id":447,
    "comp_id": XX,
    "label": "C:",
    "total_space": 964328796,
    "space_free": 836545820,
    "type": "Local"
  }
  ]
}
```

### Inventory `/api/inventory`

__/api/inventory/ [GET]__

Checks if a given device exists by passing in the name of the device. Attributes returned will be specific to the type of the device. 

__Example__
```
curl http://localhost/inventory/api/inventory?computer=DEVICENAME -X GET -H "X-Auth-Key: auth_key" -H "Content-Type: application/json"

{
  "type":"success",
  "result":
  {
    "id":"223",
    "DeviceType":"computer",
    "ComputerName":"DEVICENAME",
    "SerialNumber":"serialnumber",
    "ComputerLocation":"3",
    "Manufacturer":"HP",
    "Model":"HP EliteBook x360 1020 G2",
    "MACaddress":"00:00:00:00:00:00",
    "LastUpdated":"2021-09-16 13:45:13",
    "SupplicantUsername":"",
    "SupplicantPassword":"",
    "notes":""
  }
}
```

__/api/inventory/ [PUT]__

Updates a given device, identified with it's ID, with the sent attributes. Only attributes sent are update, and only attributes which match the allowed attributes for a given device type are set. For example, sending the Serial Number for a device type that doesn't have that attribute allowed will simply discard it. For a list of valid attributes use the `/api/inventory/exists` call above. 

__Example__
```
curl http://localhost/inventory/api/inventory -d '{"id": 222, "SerialNumber":"xxxxx", "Model": "Model Name"}' -X PUT -H "X-Auth-Key: auth_key" -H "Content-Type: application/json"

{
  "type": "success",
  "message": "computer DEVICE NAME has been updated"
}
```

__/api/inventory/ [POST]__

Similar to the PUT method above, but adds a new device to the database. This will only set the following attributes, which are required for all devices: 

* Device Type
* Device Name
* Device Location

To get the device location identifier use the `/api/location/` endpoint below. 
