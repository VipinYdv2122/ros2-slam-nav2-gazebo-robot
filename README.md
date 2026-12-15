# Autonomous Differential-Drive Robot Navigation & SLAM (`diff_drive_autonomy`)

A Dockerized ROS 2 Jazzy + Gazebo Sim simulation of a 4-wheel differential-drive mobile robot equipped with a 2D LiDAR, RGB-D camera, and IMU. Supports real-time 2D occupancy-grid mapping with **SLAM Toolbox**, autonomous waypoint navigation with **Nav2**, and live visualization in **RViz2**.

## Architecture

- **Robot Model (`urdf/`)**: 4-wheel differential-drive chassis (`base_footprint` -> `base_link`), 360° 2D GPU LiDAR (`/scan`), RGB-D camera (`/camera/image_raw`, `/camera/depth/image_raw`, `/camera/points`), and 100 Hz IMU (`/imu`) controlled via `gz-sim-diff-drive-system`.
- **World (`worlds/obstacle_course.sdf`)**: 12 m × 10 m indoor obstacle arena with perimeter walls, interior partitions, and colored obstacles.
- **Bridge (`config/gz_bridge.yaml`)**: `ros_gz_bridge` mapping `/clock`, `/cmd_vel`, `/odom`, `/tf`, `/joint_states`, `/scan`, `/imu`, and `/camera/*`.
- **SLAM & Navigation (`config/slam_params.yaml`, `config/nav2_params.yaml`)**: Online asynchronous SLAM Toolbox mapping and tuned Nav2 stack (DWB local controller, NavFn global planner, local/global costmaps, collision monitor).

## Quick Start (Docker Compose)

1. Allow local X11 connections for Gazebo and RViz2 GUIs:
   ```bash
   xhost +local:docker
   ```

2. Build and launch SLAM simulation:
   ```bash
   docker compose up --build
   ```

3. Drive the robot manually via keyboard teleop in another terminal:
   ```bash
   docker exec -it diff_drive_autonomy bash -c "source /opt/ros/jazzy/setup.bash && ros2 run teleop_twist_keyboard teleop_twist_keyboard"
   ```

4. Save the generated map to `src/diff_drive_bot/maps/`:
   ```bash
   docker exec -it diff_drive_autonomy bash -c "source /opt/ros/jazzy/setup.bash && ros2 run nav2_map_server map_saver_cli -f /ws/src/diff_drive_bot/maps/obstacle_course"
   ```

## Launch Modes

- **Simulation only** (Gazebo + URDF + `ros_gz_bridge`):
  ```bash
  ros2 launch diff_drive_bot sim.launch.py
  ```
- **SLAM mapping** (Simulation + SLAM Toolbox + RViz2):
  ```bash
  ros2 launch diff_drive_bot slam.launch.py
  ```
- **Autonomous Navigation with online SLAM**:
  ```bash
  ros2 launch diff_drive_bot nav.launch.py slam:=True
  ```
- **Autonomous Navigation with a saved map**:
  ```bash
  ros2 launch diff_drive_bot nav.launch.py slam:=False map:=/ws/src/diff_drive_bot/maps/obstacle_course.yaml
  ```
  Use RViz2's **2D Pose Estimate** (if `slam:=False`) and **2D Goal Pose** tools to send navigation goals.

## Local Build (Without Docker, ROS 2 Jazzy)

```bash
colcon build --symlink-install
source install/setup.bash
ros2 launch diff_drive_bot slam.launch.py
```
