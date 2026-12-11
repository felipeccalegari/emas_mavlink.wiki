The [example directory](https://github.com/felipeccalegari/emas_mavlink/tree/master/examples/jacamo/serial_device/perception_action) contains the launcher (`perception_action.jcm`), plans (`src/agt/sample_agent.asl`), and configuration (`src/agt/sample_agent.yaml`). The YAML's `serialActions` list maps agent actions to MAVLink operations. The Gradle task generates wrappers for new mappings and preserves existing wrappers, including custom ones such as `sp_local` and `param_set`.

For example, the following entries sit under the device's `serialActions` key in `sample_agent.yaml`.

```yaml
serialActions:
  - actionName: arming
    actuationName: MAV_CMD_COMPONENT_ARM_DISARM
  - actionName: param_request_read
    actuationName: PARAM_REQUEST_READ
```

## React to a local-position perception

```asl
+localpositionned(_,X,Y,Zned,_,_,_) <-
    Height = -Zned;
    .print("North=", X, ", east=", Y, ", height above local origin=", Height).
```

The leading wildcard skips the timestamp. Negating the Down coordinate expresses height relative to the local origin. To see actions and perceptions drive the same plan, restore `!reposition.` and relaunch in SITL. The bundled plan advances through altitude targets using `localpositionned`.

## Read a parameter and handle the returned value

With the telemetry-only setup active, add this goal and both plans. The `-1` index requests a lookup by name.

```asl
!read_climb_limit.

+!read_climb_limit <-
    .param_request_read(1,1,"MPC_Z_VEL_MAX_UP",-1).

+paramvalue("MPC_Z_VEL_MAX_UP",Value,_,_,_) <-
    .print("PX4 climb-speed limit: ", Value).
```

## Run a bundled scenario

Enable one scenario's initial goal and associated plans in `sample_agent.asl`. Disable the currently active initial goal first.

| Scenario | What it exercises |
| --- | --- |
| `!demo_takeoff_land.` | Vehicle commands for arming, takeoff, and landing. |
| `!demo_mission.` | Local waypoint buffering, mission upload, and mission start. |
| `!demo_offboard_body_relative_position.` | `.sp_local(Forward,Right,Up)` in metres relative to a reference pose. The plan waits for `nav_pose_local`, then streams setpoints before requesting Offboard mode. |
| `!demo_param_counter.` | Parameter writes and subsequent `paramvalue` perceptions. |

For repeated calls with the same offset, the three-argument `.sp_local` wrapper reuses its captured reference pose. Changing the offset captures a new reference. The wrapper rotates forward and right into North and East using the reference yaw, then subtracts the Up offset from the reference Down coordinate. PX4 expects a continuous setpoint stream before and during Offboard control. [PX4 Offboard mode](https://docs.px4.io/v1.16/en/flight_modes/offboard)

[Home](https://github.com/felipeccalegari/emas_mavlink/wiki/Home) · [Setup and Testing](https://github.com/felipeccalegari/emas_mavlink/wiki/Setup-and-Testing)
