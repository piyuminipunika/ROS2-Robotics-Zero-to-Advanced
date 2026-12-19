# Lesson 08 — Building a ROS 2 Package and Workspace

**Track:** ROS 2 Robotics: Zero to Advanced  
**Environment:** Ubuntu 24.04 LTS · ROS 2 Jazzy  
**Prerequisites:** ROS 2 installed, basic familiarity with nodes, topics, services, and actions.

## Learning outcomes

By the end of this tutorial, you should be able to distinguish a node, package, and workspace; explain underlays and overlays; use `rosdep` for declared dependencies; build with `colcon`; and source a workspace to make its packages discoverable.

## 1. Nodes, packages, and workspaces

- **Node:** a running ROS 2 software component that performs a particular task.
- **Package:** a unit for organizing ROS 2 code, package metadata, dependencies, launch files, and configuration. One package can contain multiple nodes.
- **Workspace:** a directory that groups packages so they can be built and installed together.

Example structure after a build:

```text
ros2_learning_ws/
├── src/
│   ├── lidar_processing/
│   └── robot_controller/
├── build/
├── install/
└── log/
```

`src/` contains package source code, `build/` contains intermediate build artifacts, `install/` holds installed packages and environment scripts, and `log/` holds colcon build/test logs. Runtime ROS logging may also be written to `~/.ros/log`.

## 2. Underlay and overlay

An **underlay** is an already installed ROS 2 environment, such as `/opt/ros/jazzy`. An **overlay** is a workspace built on top of that environment.

```text
Your overlay: ~/ros2_learning_ws/install/
                   ↑
ROS 2 underlay: /opt/ros/jazzy/
```

Source Jazzy to make its tools and packages available in your current shell:

```bash
source /opt/ros/jazzy/setup.bash
```

Sourcing does **not** install ROS 2. It configures environment variables for the current shell.

## 3. Create a separate learning workspace

The commands below create a new workspace and do not modify an existing `~/master_ros2_ws`.

```bash
source /opt/ros/jazzy/setup.bash
mkdir -p ~/ros2_learning_ws/src
cd ~/ros2_learning_ws
pwd
ls
```

The initial `ls` should show `src`. It is normal for `src` to be empty at this point.

## 4. Add a minimal Python package

To make the build meaningful, create a small package:

```bash
cd ~/ros2_learning_ws/src
ros2 pkg create --build-type ament_python --license Apache-2.0 --node-name hello_node hello_ros2
```

This creates a `hello_ros2` Python package with a generated node executable. You can inspect the files using:

```bash
find ~/ros2_learning_ws/src/hello_ros2 -maxdepth 2 -type f
```

A Python package commonly contains `package.xml`, `setup.py`, `setup.cfg`, a `resource/` marker, and a Python module directory. C++ packages commonly use `ament_cmake` and `CMakeLists.txt` instead.

## 5. Install dependencies with rosdep

`rosdep` reads the dependency declarations in `package.xml` and resolves system packages needed for the source packages. It is different from `colcon`, which performs the build.

Install build tools if missing:

```bash
sudo apt update
sudo apt install python3-colcon-common-extensions python3-rosdep
```

Initialize `rosdep` **only if not previously initialized**:

```bash
sudo rosdep init
```

Then update its index and install dependencies:

```bash
rosdep update
cd ~/ros2_learning_ws
rosdep install --from-paths src --ignore-src -r -y
```

- `--from-paths src`: scan package manifests under `src`.
- `--ignore-src`: do not separately install packages provided in source form in this workspace.
- `-r`: continue checking other dependencies if some fail.
- `-y`: accept package-manager confirmations.

If the `src` directory is empty, there may be no dependencies to install.

## 6. Build with colcon

From the **workspace root**, run:

```bash
cd ~/ros2_learning_ws
colcon build --symlink-install
```

Expected summary includes a successfully finished package. Afterward, check:

```bash
ls
# build  install  log  src
```

Other useful build commands:

```bash
colcon build                          # all available packages
colcon build --packages-select hello_ros2  # selected package only
colcon build --packages-up-to hello_ros2   # package and dependencies
```

**About `--symlink-install`:** It links supported resources (particularly useful for Python files), making many edits visible without rebuilding. C++ edits, packaging metadata, installed entry points, and certain resource changes may still require another build.

## 7. Source the built overlay and run a node

Open a **new terminal** rather than building in a shell that already sourced the same overlay:

```bash
source /opt/ros/jazzy/setup.bash
source ~/ros2_learning_ws/install/local_setup.bash
ros2 pkg list | grep hello_ros2
ros2 run hello_ros2 hello_node
```

Press `Ctrl+C` to stop the node. If the generated executable name differs, inspect `setup.py` under `entry_points` and use that name.

`install/local_setup.bash` adds only the current overlay to an already sourced underlay. `install/setup.bash` generally sources the underlay chain as well as the overlay.

## 8. Apply this to a robot project

For a LiDAR-based obstacle-avoidance robot, you could organize:

```text
master_ros2_ws/
└── src/
    ├── lidar_processing/
    ├── obstacle_avoidance/
    └── robot_description/
```

Each package remains independently maintainable, while `colcon` builds them together.

## 9. Common problems

| Symptom | Likely cause | Check |
|---|---|---|
| `ros2: command not found` | Underlay not sourced | `source /opt/ros/jazzy/setup.bash` |
| `colcon: command not found` | Build tool missing | `sudo apt install python3-colcon-common-extensions` |
| `Package 'hello_ros2' not found` | Overlay not built or sourced | Build, then source `install/local_setup.bash` in a new terminal |
| `rosdep init` says already initialized | First-time setup already completed | Continue with `rosdep update` |
| Python edits do not appear | Copied install or process still running | Rebuild with `--symlink-install`, restart node |

## 10. Review questions

1. How is a workspace different from a package?
2. What is the purpose of the `src` directory?
3. What does `rosdep` do that `colcon` does not?
4. Why source an underlay before building an overlay?
5. When is `colcon build --packages-select` useful?
6. Why might `--symlink-install` reduce rebuilds for Python development?

## References

- [ROS 2 Jazzy — Creating a workspace](https://docs.ros.org/en/jazzy/Tutorials/Beginner-Client-Libraries/Creating-A-Workspace/Creating-A-Workspace.html)
- [ROS 2 Jazzy — Using colcon to build packages](https://docs.ros.org/en/jazzy/Tutorials/Beginner-Client-Libraries/Colcon-Tutorial.html)
- [ROS 2 Jazzy — Creating your first ROS 2 package](https://docs.ros.org/en/jazzy/Tutorials/Beginner-Client-Libraries/Creating-Your-First-ROS2-Package.html)

---
**Next:** creating and programming a ROS 2 node with `rclcpp` (C++).
