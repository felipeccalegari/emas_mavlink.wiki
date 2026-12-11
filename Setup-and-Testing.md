## Local PX4 and Gazebo

Use JDK 21, `socat`, and a PX4 1.16.x checkout with Gazebo. Start the virtual serial bridge in one terminal.

```sh
sudo socat -d -d pty,raw,echo=0,link=/dev/ttyV1,wait-slave,user="$(id -un)",mode=660 udp:127.0.0.1:14560,sourceport=14561
```

In a second terminal, from the PX4 checkout, start the simulated x500.

```sh
make px4_sitl gz_x500
```

Once PX4 is ready, enter the following in the **PX4 shell**.

```text
mavlink start -u 14560 -o 14561 -t 127.0.0.1 -m onboard -r 40000
```

In a third terminal, clone the agent repository.

```sh
git clone https://github.com/felipeccalegari/emas_mavlink.git
cd emas_mavlink
```

## Docker alternative

The companion environment configures the PX4 endpoint and the virtual serial bridge. On startup, it clones this repository into `/root/Agents/Mavlink` when that directory is empty. Follow its README to build the image, start the container, and launch PX4 SITL. [PX4, Gazebo, and MAVROS 2 Docker environment](https://github.com/felipeccalegari/mavros2_px4_docker)

```sh
docker exec -it px4_ros2 bash
cd /root/Agents/Mavlink
```

## Build and launch the example

In either setup, run the wrappers as the same user. The first wrapper publishes the extension locally so the example can resolve `embedded-mas:embedded-mas:0.061-SNAPSHOT`. Repeat publication after editing the bridge Java code.

```sh
./gradlew publishToMavenLocal
cd examples/jacamo/serial_device/perception_action
```

For a telemetry-only check, comment out `!reposition.` in `src/agt/sample_agent.asl` and add this plan.

```asl
+heartbeat(_,_,_,_,_,_) <-
    .print("Received a MAVLink heartbeat.").
```

```sh
./gradlew run
```

A heartbeat print confirms that a packet travelled from PX4 through the bridge to a Jason plan. If it does not appear, check the PX4 endpoint, `socat`, and access to the serial device. The example sets `/dev/ttyV1` in YAML and lists `/dev/ttyV0` and `/dev/ttyV1` in the Gradle launcher via `gnu.io.rxtx.SerialPorts`. Check both settings if you change the port.

[Home](https://github.com/felipeccalegari/emas_mavlink/wiki/Home) · [Agent Examples](https://github.com/felipeccalegari/emas_mavlink/wiki/Agent-Examples)
