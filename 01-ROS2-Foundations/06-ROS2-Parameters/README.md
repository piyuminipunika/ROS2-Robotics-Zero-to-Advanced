# Lesson 06 — Understanding ROS 2 Parameters

> Environment: Ubuntu 24.04 LTS · ROS 2 Jazzy · Beginner practical

## Learning objectives
- Explain why nodes use parameters and which data types are supported.
- Inspect, get, set, and save parameters with the ROS 2 CLI.
- Initialize parameters at startup or load them from a YAML file.
- Distinguish node parameters from messages sent over topics.

## 1. What is a parameter?
A **parameter** is a named configuration value **owned by a ROS 2 node**. A node can read its parameters to decide how it behaves. Typical examples include sensor update frequency, controller gains, and visualization colors. ROS 2 supports Boolean, integer, floating-point, string, and array parameter types (and byte arrays).

```text
    ROS 2 node: /turtlesim
           |
           +-- background_r = 69
           +-- background_g = 86
           +-- background_b = 255
           |
           +-- uses values to render background
```

Unlike topics (data exchange between nodes), parameters primarily configure the behavior of a node. A node must declare/allow the parameter and may reject changes; not every parameter is dynamically editable.

## 2. Start Turtlesim
Open **Terminal 1**:

```bash
source /opt/ros/jazzy/setup.bash
ros2 run turtlesim turtlesim_node
```

Keep this window open. In **Terminal 2**:

```bash
source /opt/ros/jazzy/setup.bash
ros2 node list
ros2 param list /turtlesim
```

Look for `background_r`, `background_g`, and `background_b` in the output (alongside ROS 2 system parameters).

## 3. Read a parameter

```bash
ros2 param get /turtlesim background_r
```

General syntax:

```bash
ros2 param get <node_name> <parameter_name>
```

## 4. Change a parameter at runtime

```bash
ros2 param set /turtlesim background_r 150
ros2 param get /turtlesim background_r
```

The background color should change when Turtlesim applies the new value. Change it back if desired:

```bash
ros2 param set /turtlesim background_r 69
```

**Why this works:** the Turtlesim node exposes background color parameters and uses their values in its rendering logic. This is an example of dynamic configuration without editing and rebuilding source code.

## 5. Set a parameter when starting a node
Stop the Turtlesim process in Terminal 1 using `Ctrl+C`. Relaunch it using:

```bash
ros2 run turtlesim turtlesim_node --ros-args -p background_r:=150
```

`--ros-args` introduces arguments handled by ROS 2. `-p name:=value` supplies a parameter override when the node starts. This is not the same as calling `ros2 param set` after startup.

## 6. Save and reuse configuration in YAML
With Turtlesim running, save its parameters:

```bash
ros2 param dump /turtlesim > turtlesim_params.yaml
cat turtlesim_params.yaml
```

A typical ROS 2 parameter YAML format is:

```yaml
/turtlesim:
  ros__parameters:
    background_r: 150
    background_g: 86
    background_b: 255
```

To load a YAML file into a **running** node (only parameters the node permits to change will update):

```bash
ros2 param load /turtlesim turtlesim_params.yaml
```

To supply the file when **starting** a node, stop the simulator and run:

```bash
ros2 run turtlesim turtlesim_node --ros-args --params-file turtlesim_params.yaml
```

YAML files are useful because a robot can have dozens of parameters across many nodes. Files make configurations reproducible and easier to track in Git.

## 7. Parameters in real robotics
| Node | Example parameter | Purpose |
| --- | --- | --- |
| Camera driver | frame rate | Rate of images |
| Obstacle avoider | minimum safe distance | When to turn away |
| Controller | proportional gain | Control response |
| Turtlesim | `background_r` | Screen background color |

> **Practical distinction:** `/scan` is sensor data on a topic; `minimum_safe_distance` is a configuration parameter for an avoidance node (if implemented as such).

## 8. Common mistakes
- **`Node not found`:** launch the node first; source ROS 2 in each terminal.
- **`Parameter not declared`:** verify the name with `ros2 param list /turtlesim`.
- **Value rejected:** the parameter may be read-only, undeclared, or of a different type.
- **Changes disappear after restart:** save the configuration in YAML and load it at startup.

## 9. Exercises
1. List `/turtlesim` parameters and identify the three background color parameters.
2. Change `background_g`, then retrieve its new value.
3. Export a YAML file, stop Turtlesim, and relaunch it using that file.
4. Explain the difference between a parameter and a topic in one sentence.

## Further reading
- [ROS 2 Jazzy documentation — Understanding parameters](https://docs.ros.org/en/jazzy/Tutorials/Beginner-CLI-Tools/Understanding-ROS2-Parameters/Understanding-ROS2-Parameters.html)
- [ROS 2 Jazzy documentation — Using parameters in a class (C++)](https://docs.ros.org/en/jazzy/Tutorials/Beginner-Client-Libraries/Using-Parameters-In-A-Class-CPP.html)
