The BACnet driver supports to scan for BACnet devices within the current network broadcast domain.
## Settings
The following (optional) settings may be applied when performing a devices scan. Multiple settings may be separated using the ";" char.

### discoverySleepTime
Defines the time span that will be waited for responses of BACnet devices after sending a _WhoIsRequest_ in milliseconds. If not specified, the default value is 2000ms.
### scanPort
Defines the network port that will be searched for devices. The values may be defined in decimal or hex digits. If no or an invalid network port is configured, the device scan will be performed using the ports from 0xBAC0 to 0xBACF.
## Settings example
discoverySleepTime=3000;scanPort=0xBAC0