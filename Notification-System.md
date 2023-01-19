# This page will introduce you to the NotificationSystem that is bundled with the core

The NotificationSystem allows you to send data (serialized to Strings) from one "Core instance" to another. Please keep in mind that a Core Instance is running on every Velocity and Paper server and on the Master. So it is possible to send notifications from each of them to specific or all others.

## Structure of a Notification
A Notification is designed to be easily used without a deep dive into Hazelcast. It should be used for the simple transfer of data or distribution of information, updated via "pushes" and not stored to be queried. If you want to distribute data that can be requested and updated by the cores, then please use the HazelDataAPI (example below)
```java
Map<String,String> name_of_your_distributed_map = API.get().getHazelDataApi().getMap("name_of_your_distributed_map");
```
It is also possible to set custom Types for Key and Value, but then you need to make sure that they can be serialized and deserialized by hazelcast.
For further information about this, please check out the [Hazelcast Serialization Documentation](https://docs.hazelcast.com/hazelcast/5.2/serialization/implementing-java-serializable#hide-nav)
