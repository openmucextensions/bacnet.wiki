### Overview

Since version 0.0.8 of the driver, BACnet objects may also be served by OpenMUC. A separate `Connection` implementation handles this "server connection".

All BACnet objects which are configured at the start of the driver will be created during initialization. If the configuration of a single channel (=object) is not correct, the other channels will be created anyways.

### Features
#### Device reuse
If a local device with the same port already exists (e.g. `0xBAC0`), this BACnet device will be reused. Thus using the driver as driver and server simultaneously is possible.

#### Read/Listening
Read and listening operations of the driver are implemented. So the read operation as well as sampling from the channel works.

In addition listeners may be registered to be notified on value change.

#### Write
The created BACnet objects are automatically configured for write access. So write operation from the OpenMUC driver/application as well as from external systems is possible.

#### ObjectTypes
At the moment, the following BACnet ObjectTypes are supported:

| BACnet ObjectType | OpenMUC mapping | Initial value |
|-------------------|-----------------|---------------|
| analog input      | FLOAT           | 0.0           |
| analog output     | FLOAT           | 0.0           |
| analog value      | FLOAT           | 0.0           |
| binary input      | BOOLEAN         | false         |
| binary output     | BOOLEAN         | false         |
| binary value      | BOOLEAN         | false         |

#### Change Of Value
Change-of-value subscription by other BACnet clients is supported. The thresholds for notification are currently hard-coded and set to `1.0` for floating-point types. Boolean-types send a notification on every state change.

#### Scan
Scan for channels is not supported at the moment.

### Configuration
#### Device configuration
To create a BACnet object server, the device must have set the setting `isServer=true`. For further details on the device configuration see [[Device management]].

#### Channel configuration
The channel address is used as BACnet object name.

At the moment the object property is set to `presentValue`. So all values written to the channel are presented in the `presentValue` property.

The unit and the object type an be configured using the `unit` tag in the channels configuration. The syntax is `objectType;unit`. Misconfiguration will be reported in the log (including possible values for configuration).

#### Example
```xml
<driver id="bacnet">
    <device id="localserver">
        <deviceAddress>12345</deviceAddress>
        <settings>localDevicePort=0xBAC0;broadcastIP=172.16.162.255;isServer=true</settings>
        <connectRetryInterval>5m</connectRetryInterval>
        <channel id="FloatWert1">
            <channelAddress>L'Float1</channelAddress>
            <listening>true</listening>
            <unit>analogValue;degreesCelsius</unit>
        </channel>
        <channel id="FloatWert2">
            <channelAddress>L'Float2</channelAddress>
            <listening>true</listening>
            <unit>analogValue;degreesCelsius</unit>
        </channel>
        <channel id="BoolWert1">
            <channelAddress>L'Bool1</channelAddress>
            <unit>binaryValue;noUnits</unit>
        </channel>
    </device>
</driver>
```