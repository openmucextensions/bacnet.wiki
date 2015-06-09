### Priority array
When writing a value to a commandable BACnet object, this value doesn't affect the present value property directly, but it is written to the object's priority array. The actual present value of the object is the value with the highest priority in the array. Priorities are between 1 and 16, where 1 is the highest priority. If non value is written in the priority array, the present value property is set to Relinquish_Default. Some priorities have defined applications:

| Priority | Application
|----------|------------
| 1 	   | Manual-Life Safety
| 2 	   | Automatic-Life Safety
| 3 	   | Available
| 4 	   | Available
| 5 	   | Critical Equipment Control
| 6 	   | Minimum On/Off
| 7 	   | Available
| 8 	   | Manual Operator
| 9 	   | Available
| 10 	   | Available
| 11 	   | Available
| 12 	   | Available
| 13 	   | Available
| 14 	   | Available
| 15 	   | Available
| 16 	   | Available