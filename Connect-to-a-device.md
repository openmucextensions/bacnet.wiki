The BACnet driver allows to connect to one or more remote devices (BACnet servers).

## Device address
The BACnet device instance number is used as device address. According to the BTL device implementation guidelines, the device instance number is an integer between 0 and 4194302. Optionally, the device address may also contain the host ip address of the device separated from the device instance number by a semicolon:
```
address := <device instance number>[;<host ip address>]
```
If the host ip address is not specified, the remote device will be searched using a BACnet `WhoIsRequest` that will be sent as broadcast. Since this method isn't reliable (devices may not be found) it is recommended to specify the host ip address too.

## Settings
The following settings may be applied when connecting to a device:

| Property key | Description | Default value |
|:--------------|:----------------------------|:-----------------|
| broadcastIP |  |  |
| localBindAddress |  |  |
| localDevicePort | UDP network port of the local device instance | 0xBAC0 |
| remoteDevicePort |  |  |
| localInstanceNumber | the instance number of the local device between 0 and 4194302* |  |
| isServer |  | false |

\* if a local device for the specified local device port already exists, the local device instance number configured in the settings string will be ignored