BACnet provides functionality to register a listener that will be informed in case of changes of a certain value. This mechanism is called **change-of-value** (COV). The bacnet4J library contains an interface called `DeviceEventListener()` that has a callback method for COV subscriptions called `covNotificationReceived()`. To add an implementation of the callback listener, use the following command line (the DeviceEventListenerImplementation in the example is not part of bacnet4J and must be implemented):

```java
localDevice.getEventHandler().addListener(new DeviceEventListenerImplementation());
```

After the listener has been registered at the local device instance, a subscription must be sent to the monitored objetcs. The following example shows how to send such a subscription:

```java
UnsignedInteger subscriberProcessIdentifier = new UnsignedInteger(0);
UnsignedInteger lifetime = new UnsignedInteger(0);
        
SubscribeCOVRequest request = new SubscribeCOVRequest(subscriberProcessIdentifier, object, new Boolean(true), lifetime);
localDevice.send(remoteDevice, request);
```
The consturctor of the `SubscribeCOVRequest` class gets a process identifier number of the subscriber that can be used to route notifications internally (e.g. if different local applications send subscriptions to remote objects). It is also possible to define a lifetime of the subscription. Setting the lifetime to 0 means the subscription has no lifetime limit.

To remove a subscription, send a new `SubscribeCOVRequest` with `issueConfirmedNotifications` and `lifetime` set to `null`:

```java
localDevice.send(remoteDevice, new SubscribeCOVRequest(subscriberProcessIdentifier, object, null, null));
```
Back to [bacnet4J](bacnet4J) page