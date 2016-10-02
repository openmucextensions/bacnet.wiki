After a remote device has been connected, all supported channels (BACnet objects) of the device may be obtained using BACnet's discovery functionality.

**Scanning for channels currently is not supported for local BACnet servers (isServer property in device configuration is `true`).**

Each of the supported BACnet objects provides an object name that will be used as channel address as well as a shot description of the object, that will be taken as channel description.

## Supported BACnet objects
The following BACnet object types are supported:

Access Door, Accumulator, Analog Input, Analog Output, Analog Value, Averaging, Binary Input, Binary Output, Binary Value, Calendar, Command, Event Enrollment, Event Log, File, Group, Life Safety Point, Life Safety Zone, Load Control, Loop, Multistate Input, Multistate Output, Multistate Value, Notification Class, Program, Pulse Converter, Schedule, Structured View, Trend log, Trend log multiple

## Settings
Currently, no settings are supported when performing a channel scan.
