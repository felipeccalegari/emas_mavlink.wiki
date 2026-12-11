## Startup

1. JaCaMo loads the agent from `perception_action.jcm`. Embedded-MAS reads the agent's YAML, creates the watcher and interface, and opens the configured serial port.
2. `initMavlinkMode()` initializes the telemetry cache, navigation state, local mission buffer, and mission-protocol queue. It prepares the DroneFleet transmit and receive connections.
3. A background thread reads incoming packets. A second thread sends ground-control-station heartbeats about every 250 ms. Those heartbeats announce the bridge's presence. Incoming autopilot heartbeats provide vehicle-state information.
4. The bridge requests attitude, local position, global position, system status, and battery status at 2 Hz, the GPS global origin at 1 Hz, and home position once. These are requested rates. While local position is missing, the read path periodically requests local position and attitude at a higher rate.
5. The MAVLink monitor calls `read()` independently of Jason's reasoning cycle and sleeps for 5 ms when the bridge returns no data.

## Encoding agent actions

1. An internal action such as `.arming(1)` resolves to the `actionName` entry in the agent YAML. Its `actuationName` identifies the wire operation, in this case `MAV_CMD_COMPONENT_ARM_DISARM`.
2. The device formats the action as `MAV_CMD_COMPONENT_ARM_DISARM(1)` and passes it to `Mavlink4EmbeddedMas.write()`. The bridge parses the operation and its arguments, then chooses the appropriate payload.
3. General `MAV_CMD_*` operations resolve through DroneFleet's `MavCmd` enum. The bridge normally sends `COMMAND_LONG`, which carries seven floating-point parameters. For selected navigation commands with location arguments, it sends `COMMAND_INT` with a coordinate frame and integer latitude and longitude fields. The receiving autopilot determines which commands, frames, and parameters it supports.
4. Dedicated handlers build message types such as `PARAM_SET`, `PARAM_REQUEST_READ`, and `SET_POSITION_TARGET_LOCAL_NED`. Mission operations can buffer items or exchange several messages per action.
5. DroneFleet serializes the payload into a MAVLink 2 packet. The bridge writes it to serial with source system and component IDs `255/190`. The default destination for addressed operations is system and component `1/1`.

A successful serial write confirms transmission by the bridge. The autopilot reports its command result separately through `COMMAND_ACK`, where applicable. [MAVLink Command Protocol](https://mavlink.io/en/services/command.html)

### Mission upload

`.mission_clear` clears the local mission buffer. `.mission_item(Lat,Lon,Alt)` adds an item using decimal degrees and relative altitude in metres. The first buffered item becomes a takeoff item, and subsequent items become waypoints.

`.mission_start(0,-1)` uploads the buffer and requests that the mission start from item zero through the last buffered item. The upload sends a clear request followed by `MISSION_COUNT` and responds to requests with `MISSION_ITEM_INT` items. The bridge waits for `MISSION_ACK` during the upload handshake and has a bulk-send fallback if the handshake fails. These mission-protocol messages are processed through a dedicated queue. [MAVLink Mission Protocol](https://mavlink.io/en/services/mission.html)

## Decoding telemetry and acknowledgements

1. DroneFleet decodes incoming packets into Java payload objects. The reader updates navigation state from position, attitude, home, and origin messages. Mission requests and acknowledgements go to the upload queue.
2. For generic telemetry, the bridge lowercases the Java payload class name to form the perception name. For example, `LocalPositionNed` becomes `localpositionned`. The generic encoder omits static and synthetic fields, null values, byte arrays, and non-finite floating-point values.
3. The bridge caches the latest accepted update per key. Most keys have a 100 ms minimum interval between cache updates. `paramvalue`, `command_ack`, and `nav_pose_local` are exempt. The cache is drained in batches as JSON.
4. The monitor converts each JSON entry to a Jason literal. The watcher stores one pending literal per name and notifies Jason. The agent collects and clears pending literals during sensing. A batch can contain values received at different times.

| Perception | Arguments and units |
| --- | --- |
| `heartbeat(Type,Autopilot,BaseMode,CustomMode,SystemStatus,Version)` | Vehicle type, autopilot type, base mode, custom mode, system status, and MAVLink version. |
| `localpositionned(BootMs,X,Y,Zned,Vx,Vy,Vz)` | Boot time in milliseconds, North-East-Down position in metres, and velocity in metres per second. |
| `attitude(BootMs,Roll,Pitch,Yaw,RollRate,PitchRate,YawRate)` | Angles in radians and angular rates in radians per second. |
| `globalpositionint(BootMs,Lat,Lon,Alt,RelAlt,Vx,Vy,Vz,Heading)` | Raw protocol units. Divide latitude and longitude by 10^7 for degrees and altitudes by 1,000 for metres. |
| `battery(Fraction,Percent,VoltageV,CurrentA)` | A derived perception from `SYS_STATUS` or `BATTERY_STATUS`. The fraction is the percentage divided by 100. Missing voltage or current is represented as `-1`. |
| `nav_pose_local(X,Y,Zned,Yaw)` | A derived local pose in metres and radians. It uses the latest local position when available. Otherwise, it can estimate local position from global position, a stored origin, and yaw. |
| `paramvalue(Id,Value,Type,Count,Index)` | A parameter value and its protocol metadata. |
| `command_ack(Command,Result,Stamp,SourceSystem,SourceComponent)` | Numeric command and result IDs, a local reception timestamp from `System.nanoTime()`, and the sender IDs. The timestamp is suitable for local elapsed-time comparisons. |

The generic signatures above describe the expected payload layout when all listed fields are retained. See the [MAVLink common message definitions](https://mavlink.io/en/messages/common.html) for wire units and field meanings.

[Home](https://github.com/felipeccalegari/emas_mavlink/wiki/Home) · [Current Limitations](https://github.com/felipeccalegari/emas_mavlink/wiki/Current-Limitations)
