# Lesson 04 — ROS 2 Foundations: Quiz Revision

This chapter summarizes concepts from the Packt *ROS 2 Foundations: Architecture, Programming & Core Concepts* learning module in original wording for revision.

| # | Topic | Key concept |
|---|---|---|
| 1 | Nodes | Perform particular tasks and communicate with other nodes. |
| 2 | Packages | Organize ROS 2 software, metadata, configuration and other resources. |
| 3 | Topics | Asynchronous publish/subscribe, with multiple publishers and subscribers (N-to-M). |
| 4 | Docker containers | Offer a lightweight isolated environment for ROS 2. |
| 5 | Bind mounts | Expose host directories to the container. |
| 6 | Sourcing ROS 2 | Configures the current terminal's environment for ROS 2 tools and packages. |
| 7 | Robot computing hardware | Single-board computers (SBCs), e.g. Raspberry Pi or NVIDIA Jetson, are common onboard computers. |
| 8 | Docker benefits | Allows isolated testing of different ROS 2 distributions on one development machine. |

## Quick mental model

```text
Package --> contains code, launch files, configuration and metadata
Node --> performs a task
Topic --> streams messages
Service --> request and response
Action --> goal, feedback, result, cancellation
Image --> template for Docker container
Bind mount --> shares host files with container
source setup.bash --> makes ROS 2 environment available in current shell
```

## Self-test

1. If multiple nodes need the same sensor stream, which communication mechanism is appropriate?
2. Why do developers create ROS 2 packages?
3. What does a bind mount do to the relationship between a container and host files?
4. What happens to the shell environment when you run `source /opt/ros/jazzy/setup.bash`?
5. Why might a small onboard robot use an SBC instead of a full desktop PC?

**See also:** [Services lesson](../02-Nodes-Topics-and-Services/README.md) · [Turtlesim practical](../03-Turtlesim-Services-Practical/README.md)
