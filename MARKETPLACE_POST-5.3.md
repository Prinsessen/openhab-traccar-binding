![traccar_icon|500x500](upload://6v10qUzY5J4zBlG6OAGd7f389Fj.png)

**This is the beta for openHAB 5.3.** On openHAB 5.0 - 5.2 use the [stable version](https://community.openhab.org/t/168757) instead.

This binding connects a [Traccar](https://www.traccar.org/) server to openHAB: live position, speed and address for every tracked vehicle or phone, geofence events for your rules, alarms from the tracker, and the car's own data where the hardware provides it (Teltonika CAN adapter, OBD-II dongle, BLE beacons).

openHAB 5.3 moved to Jetty 12 / Jakarta EE 10, and a binding built for 5.2 does not start there. In this version the webhook receiver and the Traccar client are rewritten for Jetty 12. It has the same features as 1.3.2.

> **Beta:** the code passes all its unit tests against openHAB 5.3.0, but it has not yet been confirmed on a running 5.3 system. Please tell me how it goes, here or [on GitHub](https://github.com/Prinsessen/openhab-traccar-binding/issues).

## Supported things

| Thing type | Description |
|----|----|
| `server` (Bridge) | A Traccar server, cloud or self-hosted |
| `device` | One tracked vehicle, phone or asset on that server |

All channels, parameters and examples are in the [README](https://github.com/Prinsessen/openhab-traccar-binding/blob/openhab-5.3/README.md).

## Quick start

```java
Bridge traccar:server:gpsserver "Traccar Server" [
    url="https://your-traccar-server",
    username="you@example.com",
    password="...",
    refreshInterval=30,
    webhookPort=8088
] {
    Thing device car "Car" [ deviceId=4 ]
}
```

```java
Location      Car_Position        "Position"             { channel="traccar:device:gpsserver:car:position" }
Number:Speed  Car_Speed           "Speed [%.0f %unit%]"  { channel="traccar:device:gpsserver:car:speed" }
String        Car_Address         "Address [%s]"         { channel="traccar:device:gpsserver:car:address" }
String        Car_Geofence_Event  "Geofence [%s]"        { channel="traccar:device:gpsserver:car:geofenceEvent" }
```

`deviceId` is Traccar's own numeric id, a small number, not the tracker's IMEI. Log in to Traccar and open `/api/devices` to see it.

Without a webhook the binding asks Traccar at the interval you set. For immediate updates and geofence events, let Traccar forward to the `webhookPort`; the README shows how.

## Coming from 5.2

Remove the old version first; do not have both installed. Things and items stay as they are.

## Resources

* **Download JAR:** [org.openhab.binding.traccar-2.0.0-beta.1.jar](https://github.com/Prinsessen/openhab-traccar-binding/releases/download/v2.0.0-beta.1/org.openhab.binding.traccar-2.0.0-beta.1.jar)
* **Release notes:** [2.0.0-beta.1](https://github.com/Prinsessen/openhab-traccar-binding/releases/tag/v2.0.0-beta.1)
* **Source code:** [github.com/Prinsessen/openhab-traccar-binding](https://github.com/Prinsessen/openhab-traccar-binding/tree/openhab-5.3)
* **License:** EPL-2.0
