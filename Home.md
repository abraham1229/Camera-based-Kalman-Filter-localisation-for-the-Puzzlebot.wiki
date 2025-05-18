Welcome to the Camera-based-Kalman-Filter-localisation-for-the-Puzzlebot wiki!


# 🤖 Useful ROS 2 & Robotics Commands
A quick reference for common commands in your projects (Puzzlebot, RPLIDAR, camera setup, networking, etc). Each entry includes a short explanation and the command to copy/paste.

---

## 📦 Create a new ROS 2 Python package

Creates a new Python-based ROS 2 package with a node scaffolded.

```bash
ros2 pkg create --build-type ament_python --license Apache-2.0 --node-name my_node my_package
```
---

## 🧱 Build a specific package

Builds only the selected package (faster for big workspaces).

```bash
colcon build --packages-select package_name
```
---

## ✅ Source the install workspace

Allows you to use built packages (needed before running nodes).

```bash
source install/setup.bash
```
---

## 🔨 Build the whole workspace

Standard build for all packages in your ROS 2 workspace.

```bash
colcon build
```
---

## 🌐 SSH into Puzzlebot

Connect to your robot over the network. Replace 'puzzlebot' with your robot’s user and '10.42.0.1' with its IP.

```bash
ssh puzzlebot@10.42.0.1
```

🧠 Make sure you're on the same network (via Ethernet or Wi-Fi hotspot).

---

## 🧭 Launch RPLIDAR visualization

Starts the RPLIDAR node and opens RViz for A1 model.

```bash
ros2 launch rplidar_ros view_rplidar_a1_launch.py
```

🧠 Use this to test if LiDAR is publishing to /scan topic correctly.

---

## 📷 Launch Jetson camera

Starts the onboard Jetson camera node for image processing.

```bash
ros2 launch puzzlebot_ros camera_jetson.launch.py
```

🧠 Useful for image feeds, OpenCV pipelines, or SLAM.

---

## 🛰️ Launch micro-ROS agent

Starts the agent that bridges your microcontroller (e.g., STM32) with ROS 2.
```bash
ros2 launch puzzlebot_ros micro_ros_agent.launch.py
```
🧠 Make sure the microcontroller is connected via USB and firmware is flashed.

---

Happy hacking! 🚀


