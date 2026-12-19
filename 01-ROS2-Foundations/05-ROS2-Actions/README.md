# Lesson 05: Understanding ROS 2 Actions

> **Track:** ROS 2 Foundations | **Platform:** Ubuntu 24.04 + ROS 2 Jazzy | **Level:** Beginner

## Learning objectives

By the end of this lesson, you should be able to:

1. Explain when to use an action instead of a topic or service.
2. Identify the action client, action server, goal, feedback, and result.
3. Inspect the `turtlesim` action interface and discover action servers.
4. Send an action goal and observe feedback from the terminal.
5. Explain absolute rotation and why a goal angle differs from angular displacement.

## 1. Why do we need actions?

ROS 2 services implement **request-response** communication and work well for relatively short operations such as resetting a simulator. Service calls may be asynchronous, but standard services do **not** have built-in progress feedback or goal cancellation.

Long-running robotics tasks need more:

- **Navigation:** move a mobile robot to a destination while reporting remaining distance.
- **Manipulation:** move a robot arm to a target pose while tracking progress.
- **Rotation:** turn a simulated turtle toward a specified heading.

An **action** supports sending a goal, receiving feedback while execution is ongoing, obtaining a final result, and requesting cancellation. The server decides whether to accept the goal and whether to honor a cancellation request.

```text
        ACTION CLIENT                         ACTION SERVER
              |                                   |
              | -------- Goal (target) --------> |
              | <------- Goal acceptance ------- |
              | <----- Feedback (progress) ----- |
              | <----- Feedback (progress) ----- |
              | <------- Result / status ------- |
              |                                   |
              | -- Cancel request (optional) --> |
```

The result can indicate success, failure/abort, or cancellation. Feedback is only sent while the goal is being executed and if the server provides it.

## 2. Topic vs service vs action

| Mechanism | Communication pattern | Typical use | Built-in task feedback? | Built-in goal cancellation? |
|---|---|---|---|---|
| Topic | Publish-subscribe | LiDAR measurements on `/scan` | No | No |
| Service | Request-response | Reset Turtlesim with `/reset` | No | No |
| Action | Goal-feedback-result | Navigate to a goal or rotate a turtle | Yes | Yes (server-dependent) |

> A topic is not necessarily continuous: it can also carry occasional event messages. The distinction is the communication pattern and task-management features.

## 3. Turtlesim: our first action server

Turtlesim offers `/turtle1/rotate_absolute` using the action type `turtlesim/action/RotateAbsolute`.

**Absolute** means the requested `theta` is the *final heading*, not an increment to the current heading.

For example, if the turtle currently faces 30 degrees and receives a goal of 90 degrees, it should turn about 60 degrees (taking the appropriate direction) to face 90 degrees.

### Action interface

```bash
ros2 interface show turtlesim/action/RotateAbsolute
```

Expected definition:

```text
float32 theta
---
float32 delta
---
float32 remaining
```

| Section | Field | Meaning |
|---|---|---|
| Goal | `theta` | Desired **absolute heading** in radians |
| Result | `delta` | Angular displacement during execution in radians |
| Feedback | `remaining` | Signed angle still to rotate, in radians |

`---` separates **goal**, **result**, and **feedback** (in that order). Compare this with a service interface, which contains **request** and **response** only.

Useful conversions: `1.57 rad` is approximately `90 degrees`; `3.14 rad` is approximately `180 degrees`.

## 4. Hands-on practical (ROS 2 Jazzy)

### Prerequisites

These commands assume ROS 2 Jazzy is installed on Ubuntu 24.04 with a working graphical desktop. If Turtlesim is missing:

```bash
sudo apt update
sudo apt install ros-jazzy-turtlesim
```

If using Docker instead of a host ROS install, GUI forwarding and ROS discovery networking require additional setup; the instructions below are for a host terminal.

### Terminal 1: start Turtlesim

```bash
source /opt/ros/jazzy/setup.bash
ros2 run turtlesim turtlesim_node
```

Leave Terminal 1 running. A window with a turtle should appear.

### Terminal 2: discover actions

```bash
source /opt/ros/jazzy/setup.bash
ros2 action list
ros2 action list -t
```

Expected action:

```text
/turtle1/rotate_absolute [turtlesim/action/RotateAbsolute]
```

Inspect its type and fields:

```bash
ros2 action info /turtle1/rotate_absolute
ros2 interface show turtlesim/action/RotateAbsolute
```

`ros2 action info` lists the currently discovered action clients and servers. The `/turtlesim` node should appear as an action server.

### Send a goal: face 90 degrees

```bash
ros2 action send_goal /turtle1/rotate_absolute turtlesim/action/RotateAbsolute "{theta: 1.57}"
```

What happens:

1. The command-line tool acts as an **action client**.
2. It sends the goal `theta = 1.57 rad` to the Turtlesim **action server**.
3. The turtle rotates toward an absolute heading of about 90 degrees.
4. The terminal eventually displays a result and goal status, typically `SUCCEEDED`.

If the turtle was already facing about 90 degrees, it may barely move; that is expected.

### Observe live feedback

Send a different goal and request feedback output:

```bash
ros2 action send_goal /turtle1/rotate_absolute turtlesim/action/RotateAbsolute "{theta: -1.57}" --feedback
```

During execution, look for `remaining` values that approach zero. The values may be negative depending on rotation direction; the exact output will vary. The **result** field `delta` describes the actual angular displacement and need not equal the requested absolute heading `theta`.

### Inspect action connections again

```bash
ros2 action info /turtle1/rotate_absolute
```

If you execute the command when the short-lived CLI client has already exited, it may show `Action clients: 0`. The action server should still be listed.

## 5. Cancellation and goal states

Actions support cancellation requests, which are useful if the robot must abandon a long navigation task. A **cancel request is not a guarantee**: the server must support and accept cancellation. The Turtlesim rotation completes quickly, so it is not an ideal demonstration of interactive cancellation; a longer navigation or custom action example is better suited.

Common statuses include **SUCCEEDED**, **ABORTED**, and **CANCELED**. A rejected goal may never enter the execution phase.

## 6. Relating this to real robots

For a TurtleBot3 using Nav2:

- `/scan` is a **topic** for LiDAR measurements.
- A map-save operation can be exposed as a **service**, depending on which map-saver node is running.
- `/navigate_to_pose` is an **action** for long-running navigation; its feedback can include distance remaining.

This is why actions are central to autonomous navigation and robotic manipulation.

## 7. Exercises

1. Run `ros2 action list -t`. Write down the action name and action type.
2. Display `turtlesim/action/RotateAbsolute` and identify each field.
3. Send goals of `0.0`, `1.57`, and `3.14` radians. Observe the final heading after each.
4. Start at about `1.57` radians, then send a goal of `0.0`. Why is the displacement not `0.0`?
5. Use `--feedback` to observe `remaining` while the turtle rotates.
6. Run `ros2 action info /turtle1/rotate_absolute`. Identify the server node.

### Quick self-check

**Q1:** Which mechanism supports goals and feedback for long-running work? **A:** Action.

**Q2:** Is `theta` an incremental rotation? **A:** No, it is an absolute target orientation.

**Q3:** What does `remaining` mean? **A:** Signed angle left to reach the goal.

**Q4:** Can every cancellation request be assumed to succeed? **A:** No, the server must accept it.

## 8. What comes next?

The next lessons introduce ROS 2 **parameters**, **launch files**, and **C++ client libraries** (`rclcpp` and `rclcpp_action`) before building custom nodes.

## References

- [ROS 2 Jazzy documentation — Understanding ROS 2 actions](https://docs.ros.org/en/jazzy/Tutorials/Beginner-CLI-Tools/Understanding-ROS2-Actions/Understanding-ROS2-Actions.html)
- [ROS 2 Jazzy documentation — Actions concept](https://docs.ros.org/en/jazzy/Concepts/Basic/About-Actions.html)
