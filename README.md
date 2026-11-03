# ABU Robocon 2026 — Autonomous Robot

ROS 2 workspace for the autonomous robot developed by the Robotics Club of Pulchowk Campus for **ABU Robocon 2026**.

The workspace consists of five interconnected packages, maintained as Git submodules.

## Software Architecture

| Package | Responsibility |
|---|---|
| `martial_tree` | Autonomous decision-making and task execution |
| `server` | Feedback-based movement and PID control |
| `serial_bridge_2026` | ROS 2 and embedded hardware communication |
| `ar_interfaces` | Custom ROS 2 messages and actions |
| `launch_pkg` | System initialization and bringup |

## Submodules

### 1. martial_tree — Autonomous Decision Making

The primary autonomy package, built using **BehaviorTree.CPP** and ROS 2.

- XML-based behavior trees for autonomous task execution.
- Navigation, movement, and alignment coordination.
- Gripper and actuator control.
- Perception integration for object detection and localization.
- Custom BT nodes for robot-specific tasks.

**Main executable:** `tree_ticker`

### 2. server — Motion Control

ROS 2 C++ servers responsible for feedback-based robot movement.

- `sick_server_node` — LiDAR-based distance control.
- `odom_server_node` — Odometry-based movement.
- `yaw_server_node` — IMU-based angular control.
- `align_server_node` — Sensor-based alignment.
- `sick_tuning` — PID tuning utilities.

Supports configurable PID control through `config/pid.yaml`.

### 3. serial_bridge_2026 — Hardware Communication

The communication layer between ROS 2 and embedded controllers.

- Serial communication for command transmission and sensor acquisition.
- CRC-8 packet validation.
- Encoder and odometry processing.
- IMU and LiDAR data handling.
- Velocity command multiplexing.
- GPIO and hardware utilities.

### 4. ar_interfaces — Custom ROS 2 Interfaces

Defines shared messages and actions for communication between packages.

**Actions:**
- `Movement.action`
- `MoveTwist.action`
- `RotateExec.action`
- `Bool.action`

**Messages:**
- `GripperCommand.msg`
- `GripperStatus.msg`

### 5. launch_pkg — System Bringup

Contains launch files and TMUX scripts for initializing and monitoring robot processes.

- `launch.py` — ROS 2 launch configuration.
- `bringup_tmux_1.sh` — Multi-process bringup.
- `bringup_tmux_2.sh` — Alternative hardware and control bringup.

## Repository Structure

```text
2026_ros2_ws/
├── ar_interfaces/
├── martial_tree/
│   └── include/robotlibpc/
├── server/
│   └── include/robotlibpc/
├── serial_bridge_2026/
├── launch_pkg/
└── pid_log.csv
```

`robotlibpc` is included as a nested submodule in both `martial_tree` and `server`.

## Build & Setup

```bash
git clone --recurse-submodules <repository-url>
cd 2026_ros2_ws

source /opt/ros/jazzy/setup.bash

rosdep install --from-paths . --ignore-src -r -y

colcon build --symlink-install
source install/setup.bash
```

**Note:** Some external hardware and perception dependencies may need to be installed separately.
