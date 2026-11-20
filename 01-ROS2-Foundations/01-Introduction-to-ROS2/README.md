# 🤖 Lesson 01: Introduction to ROS 2

> **ROS 2 Robotics: Zero to Advanced**  
> Learn ROS 2 from scratch. Build robots. Master autonomous navigation.

**Level:** Absolute Beginner  
**Platform:** Ubuntu 24.04 LTS  
**ROS Distribution:** ROS 2 Jazzy  
**Programming Language:** Python (C++ will be introduced later)  
**Estimated Learning Time:** 20–30 minutes

---

## 📖 1. What Will You Learn?

Welcome to your first ROS 2 lesson!

In this tutorial, you will learn:

- What a robot is and how it works.
- What ROS 2 is.
- Why ROS 2 is used in robotics.
- Whether robots can work without ROS 2.
- How ROS 2 helps different robot components communicate.
- What ROS 2 nodes are.
- How Ubuntu, Python, and ROS 2 work together.
- How to verify your ROS 2 installation.

**Prerequisites:** No previous robotics or programming experience is required to understand the theory. The practical section assumes Ubuntu 24.04 and ROS 2 Jazzy are already installed.

---

## 🦾 2. What Is a Robot?

Before learning ROS 2, let's understand how robots work.

A robot is a programmable machine that can sense its environment, process information, and perform actions.

Consider a simple obstacle-avoidance robot.

Imagine a small robot moving around a room.

When the robot detects a wall, it stops, turns, and continues moving in another direction.

How does it do this?

Most robots follow three basic steps:

### Step 1: Sense

The robot collects information using sensors.

Common examples include:

| Sensor | Purpose |
|---|---|
| LiDAR | Measures distances to surrounding objects |
| Camera | Captures images of the environment |
| Ultrasonic Sensor | Measures distance using sound waves |
| IMU | Measures acceleration and angular motion |
| Wheel Encoder | Measures wheel rotation |

### Step 2: Process

The robot processes sensor information and decides what to do.

For example:

```python
distance = 0.3

if distance < 0.5:
    print("Obstacle detected! Stop and turn.")
else:
    print("Move forward.")
```

In this example:

- `distance` represents the distance to an obstacle in meters.
- `0.5` is the safety threshold.
- If an obstacle is closer than 0.5 meters, the robot should stop and turn.
- Otherwise, it can continue moving forward.

**Note:** This is a basic Python example. It does not read a real sensor or control a motor.

### Step 3: Act

The robot performs an action using actuators.

Examples include:

- Motors rotating wheels.
- Robotic arms picking up objects.
- Servo motors moving joints.

### Basic Robot Architecture

```text
┌──────────────────────┐
│       SENSORS        │
│                      │
│  LiDAR / Camera / IMU│
└──────────┬───────────┘
           │
           │ Sensor Data
           ▼
┌──────────────────────┐
│      PROCESSING      │
│                      │
│  Analyze Information │
│    Make Decisions    │
└──────────┬───────────┘
           │
           │ Control Commands
           ▼
┌──────────────────────┐
│      ACTUATORS       │
│                      │
│    Motors / Servos   │
└──────────────────────┘
```

This is the basic idea behind many robotic systems.

---

## 🚀 3. What Is ROS 2?

**ROS 2 stands for Robot Operating System 2.**

Despite its name, ROS 2 is not a complete operating system like Ubuntu or Windows.

Instead, ROS 2 is a collection of software libraries, tools, and communication mechanisms that help developers build robotic applications.

### Simple Definition

> ROS 2 is a robotics software framework that helps different parts of a robot's software communicate and work together.

Imagine building a robot with:

- A LiDAR sensor.
- A camera.
- Two motors.
- An obstacle detection program.
- A navigation program.

Each component performs a different task.

The LiDAR provides distance measurements.

The camera provides images.

The navigation program determines where the robot should move.

The motor controller executes movement commands.

These components need to exchange information.

**ROS 2 provides the communication infrastructure that makes this possible.**

---

## ❓ 4. Why Do We Need ROS 2?

Let's imagine developing a robot without ROS 2.

You could write separate programs for:

1. Reading LiDAR measurements.
2. Processing camera images.
3. Detecting obstacles.
4. Planning a path.
5. Controlling motors.

However, these programs must communicate.

Without ROS 2, you would need to implement or integrate communication mechanisms yourself.

You would also need to manage how information is exchanged between different programs and computers.

ROS 2 simplifies these tasks by providing standardized communication tools.

### Benefits of ROS 2

| Feature | Benefit |
|---|---|
| Communication | Allows different robot software components to exchange information |
| Modularity | Helps divide a complex application into smaller components |
| Reusability | Allows developers to reuse existing robotics packages |
| Distributed Systems | Supports communication between computers |
| Simulation | Integrates with robotics simulation tools |
| Visualization | Provides tools for inspecting robot data |
| Community | Offers access to open-source robotics software |

### Real-World Example

Consider an autonomous mobile robot.

```text
                 AUTONOMOUS ROBOT
                        |
       ┌────────────────┼────────────────┐
       │                │                │
       ▼                ▼                ▼
  LiDAR Sensor      Camera Sensor     Wheel Encoders
       │                │                │
       ▼                ▼                ▼
   LiDAR Node       Camera Node     Odometry Node
       │                │                │
       └────────────────┼────────────────┘
                        │
                        ▼
                Navigation System
                        │
                        ▼
                Motor Controller
                        │
                        ▼
                    Robot Moves
```

This is a simplified conceptual architecture.

ROS 2 helps these software components exchange the data required for navigation.

**Important:** ROS 2 does not automatically make a robot intelligent. Developers must still implement or configure the algorithms that determine robot behavior.

---

## 🤔 5. Can We Build Robots Without ROS 2?

**Yes!**

ROS 2 is not required to build a robot.

For example, a simple robot can be programmed using:

- Python.
- C++.
- Arduino.
- Microcontroller firmware.

A basic obstacle-avoidance robot may only need a sensor, a microcontroller, and motor-control code.

However, as robotic systems become more complex, software integration becomes more challenging.

ROS 2 becomes especially useful when a robot contains multiple sensors, software components, and computers.

### When Should You Use ROS 2?

ROS 2 is particularly useful for projects involving:

- Autonomous mobile robots.
- Robot navigation.
- Mapping and localization.
- Robotic arms.
- Computer vision.
- Multi-robot systems.
- Robotics research.

For very simple embedded applications, ROS 2 may not be necessary.

---

## 🧩 6. Introduction to ROS 2 Nodes

One of the most important concepts in ROS 2 is the **node**.

### What Is a Node?

A ROS 2 node is a software component responsible for performing a particular computational task.

For example:

| Node | Responsibility |
|---|---|
| LiDAR Node | Collects distance measurements |
| Camera Node | Publishes camera images |
| Obstacle Avoidance Node | Determines how to avoid obstacles |
| Navigation Node | Plans and manages robot movement |
| Motor Controller Node | Sends commands to motors |

### Example: Obstacle Avoidance Robot

```text
┌───────────────────────┐
│      LiDAR Node       │
│                       │
│  Reads Sensor Data    │
└───────────┬───────────┘
            │
            │ Distance Measurements
            ▼
┌───────────────────────┐
│  Obstacle Avoidance   │
│         Node          │
│                       │
│  Makes Decisions      │
└───────────┬───────────┘
            │
            │ Velocity Commands
            ▼
┌───────────────────────┐
│  Motor Controller     │
│         Node          │
│                       │
│  Controls Motors      │
└───────────────────────┘
```

In this example:

1. The LiDAR node provides distance measurements.
2. The obstacle avoidance node analyzes the measurements.
3. The motor controller node receives movement commands.
4. The robot moves according to those commands.

### Important Concept

A node is not necessarily the same thing as an operating-system process.

A single process can contain multiple ROS 2 nodes.

We will explore nodes in more detail in a later lesson.

---

## 🔄 7. How Do ROS 2 Nodes Communicate?

ROS 2 provides several communication mechanisms.

The three most important are:

### 1. Topics

Topics allow nodes to exchange messages using a publish–subscribe model.

Example:

A LiDAR node continuously publishes distance measurements.

An obstacle avoidance node subscribes to those measurements.

### 2. Services

Services use a request–response communication model.

Example:

A client requests that a robot enable a particular feature.

The server processes the request and returns a response.

### 3. Actions

Actions are useful for tasks that take time to complete.

Example:

A navigation client asks a robot to move to a destination.

The action server can provide progress feedback and report the final result.

### Communication Comparison

| Mechanism | Communication Pattern | Example |
|---|---|---|
| Topic | Publish–Subscribe | Streaming LiDAR data |
| Service | Request–Response | Resetting a sensor |
| Action | Goal–Feedback–Result | Navigating to a destination |

Don't worry if these concepts seem unfamiliar.

We will learn each one through practical examples in future lessons.

---

## 💻 8. Ubuntu vs. Python vs. ROS 2

Beginners often confuse these three technologies.

Let's understand the difference.

### Ubuntu

Ubuntu is an operating system.

It manages computer hardware, files, processes, and applications.

### Python

Python is a programming language.

We use Python to write instructions that define robot behavior.

### ROS 2

ROS 2 provides robotics libraries, tools, and communication infrastructure.

It helps us build and connect robotics applications.

### How They Work Together

```text
┌───────────────────────────────┐
│       Robot Application       │
│                               │
│       Python / C++ Code       │
├───────────────────────────────┤
│                               │
│            ROS 2              │
│                               │
├───────────────────────────────┤
│                               │
│        Ubuntu 24.04 LTS       │
│                               │
├───────────────────────────────┤
│                               │
│       Computer Hardware       │
│                               │
└───────────────────────────────┘
```

For this learning series, our main development environment is:

| Component | Technology |
|---|---|
| Operating System | Ubuntu 24.04 LTS |
| ROS Distribution | ROS 2 Jazzy |
| Primary Language | Python |
| Secondary Language | C++ |
| Visualization | RViz2 |
| Simulation | Gazebo |

---

## 🛠️ 9. Hands-On Practice: Verify ROS 2 Jazzy

Now let's perform our first practical exercise.

### Prerequisites

You need:

- Ubuntu 24.04 LTS.
- ROS 2 Jazzy installed.
- Access to a terminal.

If ROS 2 is not installed, complete the installation tutorial before continuing.

### Step 1: Open a Terminal

Press:

**Ctrl + Alt + T**

This opens a terminal on a typical Ubuntu desktop.

### Step 2: Source ROS 2

Run:

```bash
source /opt/ros/jazzy/setup.bash
```

#### What Does This Command Mean?

| Part | Explanation |
|---|---|
| `source` | Executes a shell script in the current shell |
| `/opt/ros/` | Standard installation directory for ROS |
| `jazzy` | ROS 2 distribution name |
| `setup.bash` | Script that configures the ROS 2 environment |

This command prepares the current terminal session to use ROS 2 Jazzy.

### Step 3: Check the ROS 2 CLI

Run:

```bash
ros2 --help
```

You should see a list of available ROS 2 commands.

Some examples include:

```text
action
bag
daemon
doctor
interface
launch
node
param
pkg
run
service
topic
```

The exact output may vary depending on your installation.

### Step 4: Check the ROS Distribution

Run:

```bash
echo $ROS_DISTRO
```

Expected output:

```text
jazzy
```

If you see `jazzy`, your current terminal is configured to use ROS 2 Jazzy.

### Step 5: Find the ROS 2 Executable

Run:

```bash
which ros2
```

Expected output for a standard installation:

```text
/opt/ros/jazzy/bin/ros2
```

**Congratulations!** You have completed your first ROS 2 environment check.

---

## ⚠️ 10. Common Problems and Solutions

### Problem 1: `ros2: command not found`

**Possible cause:** The ROS 2 environment has not been sourced, or ROS 2 is not installed correctly.

Try:

```bash
source /opt/ros/jazzy/setup.bash
```

Then:

```bash
ros2 --help
```

If the setup script does not exist, verify your ROS 2 installation.

### Problem 2: `ROS_DISTRO` Is Empty

Run:

```bash
source /opt/ros/jazzy/setup.bash
```

Then:

```bash
echo $ROS_DISTRO
```

Expected output:

```text
jazzy
```

### Problem 3: ROS 2 Works in One Terminal but Not Another

Each new terminal needs the ROS 2 environment to be configured.

You can source it manually or configure your shell to source it automatically.

For Bash users, after confirming that ROS 2 Jazzy is correctly installed:

```bash
echo "source /opt/ros/jazzy/setup.bash" >> ~/.bashrc
```

Then reload the shell configuration:

```bash
source ~/.bashrc
```

**Note:** Avoid automatically sourcing multiple ROS distributions in the same shell unless you intentionally manage their environments.

---

## 🧠 11. Knowledge Check

Try answering these questions without looking at the explanations.

**Question 1:** What does ROS 2 stand for?

**Question 2:** Is ROS 2 a complete operating system?

**Question 3:** Can robots be developed without ROS 2?

**Question 4:** What is the main purpose of a ROS 2 node?

**Question 5:** Why is communication between robot components important?

**Question 6:** What is the difference between Ubuntu, Python, and ROS 2?

**Question 7:** Which communication mechanism is useful for continuously streaming sensor measurements?

**Question 8:** What does the following command display?

```bash
echo $ROS_DISTRO
```

---

## 🎯 12. Mini Challenge

Complete the following tasks on your Ubuntu computer.

**Task 1:** Open a terminal and source ROS 2 Jazzy.

**Task 2:** Display the ROS 2 CLI help menu.

**Task 3:** Identify the active ROS 2 distribution.

**Task 4:** Find the location of the ROS 2 executable.

**Task 5:** Draw a simple diagram showing how a LiDAR node, obstacle avoidance node, and motor controller node could work together.

### Expected Learning Outcome

After completing this challenge, you should be able to:

- Explain what ROS 2 is.
- Describe why ROS 2 is useful.
- Identify the basic components of a ROS 2 application.
- Explain the purpose of ROS 2 nodes.
- Verify a ROS 2 Jazzy environment.

---

## 📚 13. Additional Learning Resources

For further learning, explore these official resources:

**ROS 2 Documentation**

https://docs.ros.org/en/jazzy/

**ROS 2 Beginner Tutorials**

https://docs.ros.org/en/jazzy/Tutorials/Beginner-CLI-Tools.html

**ROS 2 Concepts**

https://docs.ros.org/en/jazzy/Concepts.html

---

## 📝 14. Lesson Summary

In this lesson, we learned:

- A robot can sense, process, and act.
- ROS 2 is a robotics software framework, not a complete operating system.
- ROS 2 helps software components communicate.
- Robots can be built without ROS 2.
- ROS 2 nodes perform computational tasks.
- Nodes communicate through topics, services, and actions.
- Ubuntu, Python, and ROS 2 serve different purposes.
- The ROS 2 CLI helps us interact with the ROS 2 environment.

### Key Takeaway

> **ROS 2 provides the tools and communication infrastructure needed to build modular, reusable, and scalable robotics software.**

---

## ⏭️ Next Lesson

### Lesson 02: Understanding ROS 2 Architecture

In the next lesson, we will explore:

- What happens when a ROS 2 node starts.
- How ROS 2 nodes discover one another.
- What DDS is.
- How ROS 2 communication works.
- How ROS 2 applications are organized.

---

**ROS2-Robotics-Zero-to-Advanced**

*Learn ROS 2 from scratch. Build robots. Master autonomous navigation.*
