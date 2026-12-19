# Lesson 03 — Turtlesim: ROS 2 Services in Practice

> **Environment:** Ubuntu 24.04 · ROS 2 Jazzy, running on the host desktop.  
> If ROS 2 is running inside Docker, GUI forwarding must be configured separately.

## What you will learn

Launch turtlesim, inspect its node, find available services, inspect a service's request/response type, call services and compare services with topics.

## Terminal 1 — Start turtlesim

```bash
source /opt/ros/jazzy/setup.bash
sudo apt update
sudo apt install ros-jazzy-turtlesim
ros2 run turtlesim turtlesim_node
```

Leave this terminal open. A 2D turtle window should appear.

## Terminal 2 — Inspect the graph

```bash
source /opt/ros/jazzy/setup.bash
ros2 node list
ros2 node info /turtlesim
ros2 service list
ros2 service list -t
ros2 service type /spawn
ros2 interface show turtlesim/srv/Spawn
```

Look for these services:

| Service | Type | Purpose |
|---|---|---|
| `/spawn` | `turtlesim/srv/Spawn` | Create a new turtle |
| `/kill` | `turtlesim/srv/Kill` | Remove a turtle |
| `/clear` | `std_srvs/srv/Empty` | Erase drawings |
| `/reset` | `std_srvs/srv/Empty` | Reset the simulation |
| `/turtle1/set_pen` | `turtlesim/srv/SetPen` | Change pen settings |

### Inspect `/spawn`

```text
float32 x
float32 y
float32 theta
string name
---
string name
```

The first four fields are the **request**; the last field is the **response**. Values for `theta` are in radians.

## Exercise 1 — Spawn turtle2

```bash
ros2 service call /spawn turtlesim/srv/Spawn "{x: 5.0, y: 3.0, theta: 0.0, name: 'turtle2'}"
```

Expected: a new turtle appears and a response returns `name='turtle2'`.

## Exercise 2 — Move turtle1 using a topic

In **Terminal 3**:

```bash
source /opt/ros/jazzy/setup.bash
ros2 run turtlesim turtle_teleop_key
```

Keep Terminal 3 focused and use arrow keys. The teleoperation node publishes velocity commands to `/turtle1/cmd_vel` using `geometry_msgs/msg/Twist`. Turtlesim subscribes to the topic.

Alternatively, publish a single command from another terminal:

```bash
ros2 topic pub --once /turtle1/cmd_vel geometry_msgs/msg/Twist "{linear: {x: 2.0}, angular: {z: 0.0}}"
```

A single command may cause a short movement. Do not confuse this **topic publication** with a service call.

## Exercise 3 — Change turtle1's pen

```bash
ros2 interface show turtlesim/srv/SetPen
ros2 service call /turtle1/set_pen turtlesim/srv/SetPen "{r: 255, g: 0, b: 0, width: 3, off: 0}"
```

Move the turtle again to draw a red path.

Turn drawing off:

```bash
ros2 service call /turtle1/set_pen turtlesim/srv/SetPen "{r: 0, g: 0, b: 0, width: 3, off: 1}"
```

## Exercise 4 — Clear vs reset

```bash
# Removes pen drawings without moving the turtles
ros2 service call /clear std_srvs/srv/Empty "{}"

# Resets the simulation to its initial state
ros2 service call /reset std_srvs/srv/Empty "{}"
```

`std_srvs/srv/Empty` has no request or response fields, but the service call still completes with a response.

## Reflect

```text
Keyboard node -- publishes Twist --> /turtle1/cmd_vel --> turtlesim node
CLI client    -- requests spawn --> /spawn server     --> turtlesim node
```

**Try independently:** Find the `/kill` interface, then remove a turtle by name. Predict what will happen before running the command.

## Troubleshooting

- `ros2: command not found`: source `/opt/ros/jazzy/setup.bash` in that terminal.
- `Package 'turtlesim' not found`: install `ros-jazzy-turtlesim` on the environment where you run it.
- No GUI window from Docker: a container normally needs GUI display forwarding; the host-based instructions above are simpler.
- Service not available: confirm `ros2 run turtlesim turtlesim_node` is still running.

**Previous:** [Lesson 02 — Nodes, Topics and Services](../02-Nodes-Topics-and-Services/README.md)
