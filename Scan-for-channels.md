After a remote device has been connected, all supported channels (BACnet objects) of the device may be obtained using BACnet's discovery functionality.

**Scanning for channels currently is not supported for local BACnet servers (isServer property in device configuration is `true`).**

Each of the supported BACnet objects provides an object name that will be used as channel address as well as a shot description of the object, that will be taken as channel description.

## Supported BACnet objects
The following BACnet object types are supported:

Access Door, Accumulator, Analog Input, Analog Output, Analog Value, Averaging, Binary Input, Binary Output, Binary Value, Calendar, Command, Event Enrollment, Event Log, File, Group, Life Safety Point, Life Safety Zone, Load Control, Loop, Multistate Input, Multistate Output, Multistate Value, Notification Class, Program, Pulse Converter, Schedule, Structured View, Trend log, Trend log multiple

## Settings
When performing a channel scan without any settings specified, the scan returns the BACnet objects that match the BACnet object types listed above. Additionaly, other channel lists may be retrieved by specifiying the settings string.

### parameterlist
When passing the string `parameterlist` as setting, the channel scan returns a list of all BACnet parameters. The meta field of the channel scan result also contains additional information like the current value of the parameter and the related unit.
