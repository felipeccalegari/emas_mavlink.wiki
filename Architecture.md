## Overview

Jason plans dispatch actions and react to beliefs. Embedded-MAS provides the device configuration and connects the agent's actions and perceptions to an external interface. `Mavlink4EmbeddedMas` implements that interface for MAVLink over serial, using DroneFleet 1.1.11 for packet encoding and decoding. The direct MAVLink path runs independently of ROS and MAVROS.

```text
Actions      Jason plan → Embedded-MAS device → MAVLink bridge → autopilot
Perceptions  Jason beliefs ← Embedded-MAS monitor ← MAVLink bridge ← autopilot
```

In the PX4 simulation, the agent opens a virtual serial port. A `socat` process relays bytes between that port and PX4's UDP endpoint. The agent still uses its serial interface in this setup.

## Embedded-MAS extensions

| Component | Role |
| --- | --- |
| `Mavlink4EmbeddedMas` | Extends `NRJ4EmbeddedMas` and handles serial MAVLink traffic, telemetry requests, navigation state, and protocol operations such as mission upload. |
| `MavlinkSerialDevice` | Resolves an agent action through its device configuration and formats the MAVLink operation name and arguments for the bridge. |
| `MavlinkJSONWatcherDevice` | Reuses the same action formatting and retains the latest pending Jason literal for each perception name. |
| `MavlinkMicrocontrollerMonitor` | Reads JSON from the bridge, converts it to Jason literals, and passes the literals to the watcher. |
| `MavlinkEmbeddedAgArch` | Subscribes to device notifications and calls Jason's `wakeUpSense()` when new perceptions are available. |

`PerceptNotificationSource` and `PerceptNotification` carry the notification from the watcher to the agent architecture. The base `JSONWatcherDevice` constructor lets the MAVLink watcher skip the legacy monitor so only the MAVLink monitor reads that interface. The example retains `CyberPhysicalAgent` as the agent class and selects `MavlinkEmbeddedAgArch` in its JaCaMo configuration.

[Home](https://github.com/felipeccalegari/emas_mavlink/wiki/Home) · [MAVLink Message Flow](https://github.com/felipeccalegari/emas_mavlink/wiki/MAVLink-Message-Flow)
