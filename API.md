__This version refers to changes pending in version 7.0 and newer__

The Simple Inventory system uses a REST Application Programming Interface for sending data from the PowerShell Updater script to the web interface. This API can be utilized by other programs wishing to get information out of the system, or insert information in to the system. 

## Using the API

Before the API can be used by the Updater script, or any other program, the _Auth Key_ must be set in the [settings area](Settings). Once this is done it can be used to make calls to the API. The key must be set in the header of each request using the `X-Auth-Key` header name. 

Data is sent and returned to the API in Javascript Object Notation (JSON). The header content type must also be set to `application/json`. Examples are given below. 


## Endpoints

### Inventory `/api/inventory`

__/api/inventory/ [GET] __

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
curl http://localhost/inventory/api/inventory/update -d '{"id": 222, "SerialNumber":"xxxxx", "Model": "Model Name"}' -X PUT -H "X-Auth-Key: auth_key" -H "Content-Type: application/json"

{
  "result": "success",
  "message": "computer DEVICE NAME has been updated"
}
```

__/api/inventory/ [POST]__

Similar to the PUT method above, but adds a new device to the database. This will only set the following attributes, which are required for all devices: 

* Device Type
* Device Name
* Device Location

To get the device location identifier use the `/api/location/` endpoint below. 

### Device Type /api/device_type

__/api/device_type/ [GET]__

Returns a list of all device types and their settings values. 

__Example__

```
curl http://localhost/inventory/api/device_type -X GET -H "X-Auth-Key: auth_key" -H "Content-Type: application/json"

```