# ROS Mobile Manipulator & Gazebo Simulation Framework

> **Note on Source Code:** This repository contains the ROS Noetic package for a 5-DOF robotic arm integrated with a mobile base. It highlights custom URDF modeling, Gazebo physics simulation, and joint trajectory controller configurations. I am fully available to discuss the hardware porting process, kinematics, and ROS node orchestration during an interview.

## Project Overview
This project demonstrates a complete `catkin` workspace setup for a mobile manipulator, focusing on modular robot description, hardware interface configurations, and simulation environment launch files.

### Core Stack
* **Middleware:** ROS Noetic
* **Simulation Engine:** Gazebo
* **Robot Description:** XML (URDF), custom STL meshes
* **Control Interfaces:** `ros-control`, `ros-controllers`, YAML

## Package Structure
* `/meshes`: Contains the custom 3D STL files for the physical robot links (base, bicep, elbow, wrist).
* `/urdf`: Contains the XML-based unified robot description formats (`robot_arm.urdf`, `mobile_manipulator.urdf`).
* `/config`: Defines the hardware controllers, including `arm_control.yaml` and the `joint_state_controller.yaml`.
* `/launch`: Contains the XML launch files to spawn the robot in Gazebo and initialize the `ros-control` nodes (e.g., `arm_gazebo_control.launch`).

## Installation & Setup
To deploy this package within a ROS workspace, ensure the necessary control dependencies are installed:

```bash
sudo apt-get install ros-noetic-ros-control
sudo apt-get install ros-noetic-ros-controllers
sudo apt-get install ros-noetic-gazebo-ros-control
