# Lesson 07 — Understanding ROS 2 Launch Files

> Environment: Ubuntu 24.04 LTS · ROS 2 Jazzy · Python launch introduction

## Learning objectives
- Explain the purpose of a ROS 2 launch file.
- Identify `generate_launch_description()`, `LaunchDescription`, and `Node`.
- Start multiple nodes with a single command.
- Pass node parameters and understand package-based launch file discovery.

## 1. Why use a launch file?
Imagine a robot that requires a LiDAR driver, controller, localization node, and visualization tool. Running each node manually means opening many terminals and remembering all settings. A **launch file** describes which processes/nodes to start, with their configuration, so you can bring up the system with one command.

```text
                launch file
                    |
            +-------+-------+
            |       |       |
         talker  listener  other node
```

Launch files can configure **parameters**, **remappings**, **namespaces**, and launch arguments. ROS 2 supports Python, XML, and YAML launch formats. Python launch files are commonly named `something.launch.py`.

## 2. Try an installed demo launch file
Open a terminal:

```bash
source /opt/ros/jazzy/setup.bash
ros2 pkg executables demo_nodes_cpp
```

If the package is missing, install it:

```bash
sudo apt update
sudo apt install ros-jazzy-demo-nodes-cpp
```

Try the demo launch command if the installed package provides it:

```bash
ros2 launch demo_nodes_cpp talker_listener.launch.py
```

**If it says launch file not found:** package contents differ across installs. Use the self-contained launch example below instead; it illustrates the same concept without depending on that filename.

Open a second terminal to inspect running nodes:

```bash
source /opt/ros/jazzy/setup.bash
ros2 node list
ros2 topic echo /chatter
```

Press `Ctrl+C` in the launch terminal to stop its processes.

## 3. Read a Python launch file
A minimal Python launch file looks like this:

```python
from launch import LaunchDescription
from launch_ros.actions import Node


def generate_launch_description():
    return LaunchDescription([
        Node(
            package='demo_nodes_cpp',
            executable='talker',
            name='my_talker',
            output='screen',
        ),
        Node(
            package='demo_nodes_cpp',
            executable='listener',
            name='my_listener',
            output='screen',
        ),
    ])
```

**Explanation:**
- `generate_launch_description()` is the entry-point function that the launch system calls.
- `LaunchDescription([...])` groups the actions to execute.
- `Node(package=..., executable=...)` specifies a ROS 2 executable to launch.
- `name` assigns a node name; `output='screen'` displays console output.

## 4. Hands-on: run your own launch file
Create a launch file in your home directory:

```bash
mkdir -p ~/ros2_launch_practice
nano ~/ros2_launch_practice/talker_listener.launch.py
```

Paste the Python launch file from section 3; save with `Ctrl+O`, Enter, then exit with `Ctrl+X`.

Run the local file by **path**:

```bash
source /opt/ros/jazzy/setup.bash
ros2 launch ~/ros2_launch_practice/talker_listener.launch.py
```

This launches both demo nodes. In another terminal, try `ros2 node list` and `ros2 topic echo /chatter`. If your system lacks the demo package, install it using the command in section 2.

> To launch a file by **package name** (`ros2 launch <package> <file>`), the launch file must be installed and discoverable through that package. A future lesson covers creating ROS 2 packages and installing launch files properly.

## 5. Parameters in launch files
Example: launch Turtlesim with an initial red background value.

```python
from launch import LaunchDescription
from launch_ros.actions import Node


def generate_launch_description():
    return LaunchDescription([
        Node(
            package='turtlesim',
            executable='turtlesim_node',
            name='turtlesim',
            parameters=[{'background_r': 150}],
            output='screen',
        ),
    ])
```

Save as `~/ros2_launch_practice/turtlesim.launch.py` and run:

```bash
ros2 launch ~/ros2_launch_practice/turtlesim.launch.py
```

Verify from another terminal:

```bash
source /opt/ros/jazzy/setup.bash
ros2 param get /turtlesim background_r
```

You can also load a YAML parameter file with `parameters=['/absolute/path/to/config.yaml']`, provided its node name matches the launched node.

## 6. Launch vs run
| Command | Purpose |
| --- | --- |
| `ros2 run <package> <executable>` | Start one executable |
| `ros2 launch <package> <file>` | Run a launch description installed in a package |
| `ros2 launch /path/to/file.launch.py` | Run a local launch file by path |

## 7. Real robot connection
For a TurtleBot3 simulation, a launch file can start the simulation and robot-related nodes with configured settings. Separate launch files may also bring up SLAM, Nav2, RViz, or sensor drivers. This is why larger ROS 2 projects rely heavily on launch files.

## 8. Exercises
1. Run a talker and listener with one launch file.
2. Identify the `Node` objects and the `generate_launch_description()` function.
3. Change a node name in the launch file and verify with `ros2 node list`.
4. Launch Turtlesim with `background_r=150` and verify it using `ros2 param get`.
5. Explain the difference between `ros2 run` and `ros2 launch`.

## Further reading
- [ROS 2 Jazzy documentation — Launch tutorials](https://docs.ros.org/en/jazzy/Tutorials/Intermediate/Launch/Launch-Main.html)
- [ROS 2 Jazzy documentation — Creating a launch file](https://docs.ros.org/en/jazzy/Tutorials/Intermediate/Launch/Creating-Launch-Files.html)
