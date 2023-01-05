## Location Tracking

You can send to Optimove location updates and use this to trigger events such as push notifications when an install enters a GeoFence.


TODO: usage example


Once you have set up location updates from the OS, you can send them to Optimove like so:


```java
Optimove.getInstance().sendLocationUpdate(location);
```

## Beacon Detection

You can send to Optimove beacon proximity updates and use these to trigger a campaign when an install is in proximity to a beacon.

### Eddystone Beacon Detection

The Optimove SDK provides a helper method to notify our services of proximity to a detected Eddystone beacon.

```java
Optimove.getInstance().trackEddystoneBeaconProximity(hexNamespace, hexInstance, distanceMeters);
```

Beacon monitoring on Android typically requires a device with BLE, and API level 18+. You can read more about detecting beacons in the [Android Nearby](https://developers.google.com/nearby/) reference.

### iBeacon Detection

You can also manually notify our services of proximity to a detected iBeacon as follows.

```java
Optimove.getInstance().trackIBeaconProximity(iBeaconUuid, iBeaconMajorId, iBeaconMinorId, iBeaconProximity);
```

