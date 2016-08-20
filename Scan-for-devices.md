The BACnet driver supports to scan for BACnet devices within the current network broadcast domain. During the scan, all ports between 0xBAC0 and 0xBACF will be scanned (if the scanPort property is not set).

## Settings
The following (optional) settings may be applied when performing a devices scan. Multiple settings may be separated using the ";" char.

| Property key | Description | Default value |
|:--------------|:----------------------------|:-----------------|
| discoverySleepTime  | Sleep time to wait for discovery responses during scan (in ms) | 2000 |
| scanPort | Single UDP port for scanning | (default all ports between 0xBAC0 and 0xBACF will be scanned) |
| broadcastIP | IP address that will be used for sending broadcast messages | 255.255.255.255 |

If the `scanPort` property is set, only the specified port will be scanned.

## Settings example
discoverySleepTime=3000;scanPort=0xBAC0