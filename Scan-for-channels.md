After a remote device has been connected, all provided channels (BACnet objects) of the device may be obtained using BACnet's discovery functionality. The driver filters a list of supported BACnet objects as shown in the list below.

**Scanning for channels currently is not supported for local BACnet servers (isServer property in device configuration is `true`).**

Each of the supported BACnet objects provides an object name that will be used as channel address as well as a shot description of the object, that will be taken as channel description.

## Supported BACnet objects
The following BACnet object types are supported:

| Object | OpenMUC value type | value length | readable | writeable* |
| :---- | :---- | :---- | :---- | :---- |
| Analog Input | float | not specified | yes | no |
| Analog Output | float | not specified | yes | yes |
| Analog Value | float | not specified | yes | yes |
| Binary Input | boolean | not specified | yes | no |
| Binary Output | boolean | not specified | yes | yes |
| Binary Value | boolean | not specified | yes | yes |
| Multistate Input | integer | not specified | yes | no |
| Multistate Output | integer | not specified | yes | yes |
| Multistate Value | integer | not specified | yes | yes |

_\* the BACnet write priority can be set globally per remote device_

## Settings
Currently, no settings are supported when performing a channel scan.
