BACnet objects provided by the local or remote device instances are identified with object instances of the `ObjectIdentifier` class. To retrieve a list of all objects provided by a remote device, the following code line can be used:

```java
List<ObjectIdentifier> oids = ((SequenceOf<ObjectIdentifier>) RequestUtils.sendReadPropertyAllowNull(localDevice, remoteDevice, remoteDevice.getObjectIdentifier(), PropertyIdentifier.objectList)).getValues();
```

Back to [bacnet4J](bacnet4J) page