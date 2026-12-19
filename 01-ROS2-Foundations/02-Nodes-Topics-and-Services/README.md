# Lesson 02 — ROS 2 Nodes, Topics and Services

> **Environment:** Ubuntu 24.04 LTS · ROS 2 Jazzy  
> **Goal:** Understand ROS 2 communication before building a robot application.

## 1. The ROS 2 computation graph

A **node** is a running program that performs a particular function (e.g. sensing, control or mapping). A **package** groups ROS 2 source code, configuration, launch files and metadata so software can be built and shared.

```text
 LiDAR node --- publishes ---> /scan topic ---> SLAM node
                                        \-----> Avoidance node
 Controller --- publishes ---> /cmd_vel topic ---> Motor controller
```

## 2. Topics: publish/subscribe

- Publishers send typed messages to a **topic**.
- Subscribers receive those messages without directly calling publishers.
- Communication is **asynchronous** and supports multiple publishers and multiple subscribers (N-to-M).
- Common examples: `/scan` (`sensor_msgs/msg/LaserScan`) and `/cmd_vel` (`geometry_msgs/msg/Twist`).

```bash
source /opt/ros/jazzy/setup.bash
ros2 topic list -t
ros2 topic info /scan
```

> `/scan` exists only when a node is publishing or subscribing to that topic.

## 3. Services: request/response

A **service client** sends a request to a **service server**. The server processes it and returns a response. Service calls can be made asynchronously by the client.

```text
 Client -- request --> Server
 Client <-- response -- Server
```

Example: turtlesim offers `/spawn` to create another turtle.

Service definitions have request fields above `---` and response fields below it:

```text
float32 x
float32 y
float32 theta
string name
---
string name
```

`theta` is orientation in **radians**. The response contains the created turtle's name.

## 4. Actions: goals, feedback and results

**Actions** are suited to longer-running, cancelable tasks such as navigating to a destination. They accept a goal, can provide ongoing feedback, and return a result.

| Mechanism | Pattern | Typical use |
|---|---|---|
| Topic | Publish/subscribe | LiDAR readings or velocity commands |
| Service | Request/response | Spawn a turtle, save a map |
| Action | Goal/feedback/result | Navigate to a pose |

## 5. Docker and the ROS 2 environment

- **Docker image:** blueprint for an environment.
- **Docker container:** running isolated environment created from an image.
- **Bind mount:** makes a host folder accessible inside the container; changes to mounted files can affect the host.
- **Sourcing:** `source /opt/ros/jazzy/setup.bash` configures the *current shell* so ROS 2 commands and packages can be found.

Example of a bind mount (requires a locally available `ros:jazzy` image):

```bash
mkdir -p ~/ros2_ws
# Example: share host workspace with the container
docker run --rm -it -v "$HOME/ros2_ws:/workspace" ros:jazzy bash
```

The container does not replace the host operating system. Different ROS 2 versions can be tested in separate containers.

## Check your understanding

1. Why is `/scan` usually a topic rather than a service?
2. Which side initiates a service request: client or server?
3. What separates the request and response in a `.srv` definition?
4. Why might `NavigateToPose` be implemented as an action?

**Next:** [Lesson 03 — Turtlesim practical](../03-Turtlesim-Services-Practical/README.md)
