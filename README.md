# Cam Rover

A ROS 2 package for simulating and launching the **Cam Rover** robot in Gazebo.  
This project provides a ready-to-use launch system to bring up the robot’s description and start simulation.

---

## Features
- ROS 2 launch system for robot bringup  
- Gazebo simulation integration  
- Organized package structure for future development  

---

## Requirements
- [ROS 2 Humble](https://docs.ros.org/en/humble/index.html) (or later)  
- [Gazebo](https://gazebosim.org/home)  
- `colcon` build tool  

---

## Installation
Clone the package into your ROS 2 workspace:

```bash
cd ~/ros2_ws/src
git clone <your-repo-url> cam_rover
```

Build the workspace

```bash
cd ~/ros2_ws
colcon build --symlink-install
source install/setup.bash
```

---
## Usage
You can open a new terminal and launch the xml file that brings up everything:

```bash
ros2 launch my_robot_bringup my_robot_gazebo.launch.xml
```

In another terminal you can run:
```bash
ros2 run teleop_twist_keyboard teleop_twist_keyboard 
```
and control the robot with your keyboards as instructed in the terminal.
Note:
You can also edit the launch file in case you need a different startup configuration. Also, you can control the robotic arm as well if you like by publishing messages to the respective topics with commands following the structure below:
```bash
ros2 topic pub -1 /joint0/cmd_pos std_msgs/msg/Float64 "{data: 1.2}"
ros2 topic pub -1 /joint1/cmd_pos std_msgs/msg/Float64 "{data: 2.0}"
```

## Project Structure

```bash
cam_rover/                         # repo root (this is NOT a ROS2 package)
├── .gitignore                      # Repo's gitignore setup file
├── LICENSE                         # Repo's license file
├── my_robot_bringup                # package: launch & runtime bringup
│   ├── CMakeLists.txt
│   ├── config
│   │   └── gazebo_bridge.yaml
│   ├── launch
│   │   └── my_robot_gazebo.launch.xml  # launches Gazebo, spawns robot, load rviz configs etc
│   ├── package.xml
│   └── worlds
│       └── test_world.sdf
├── my_robot_description        # package that includes the robot's URDF model, configs, etc
│   ├── CMakeLists.txt
│   ├── launch
│   │   ├── display.launch.py   # Launch files in py and xml that spawn model in Gazebo, and load 
│   │   └── display.launch.xml  # the robot_state_publisher and the joint_state_publisher_gui nodes
│   ├── package.xml
│   ├── rviz                    # Robot's rviz configuration
│   │   ├── arm_config.rviz
│   │   └── urdf_config.rviz
│   └── urdf                    # Robot's URDF model
│       ├── 2wd_patrol_bot.urdf.xacro
│       ├── 2wd_patrol_robot_description.txt
│       ├── arm_gazebo.xacro
│       ├── common_properties.xacro
│       ├── mobile_base_gazebo.xacro
│       ├── mobile_base.xacro
│       ├── my_2dof_robot_arm.urdf.xacro
│       ├── my_robot.urdf.xacro
│       ├── sensor_camera.xacro
│       └── standalone_arm.urdf.xacro
└── README.md                       # Repo's project description file

8 directories, 24 files
```