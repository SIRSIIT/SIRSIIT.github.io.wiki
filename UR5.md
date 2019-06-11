# Universal Robots UR5

## Requirements:
```
git clone https://github.com/ros-industrial/universal_robot.git
git clone https://github.com/ros-industrial/ur_modern_driver.git
```
## Usage:
If you would like to run this package to connect to the hardware, you only need to run the following launch file.
```
roslaunch ur_modern_driver ur5_bringup.launch robot_ip:=ROBOT_IP_ADDRESS [172.31.1.87]
```
The above launch file makes calls to both roscore and the launch file to the ur5_description so that ROS's parameter server has information on your robot arm. If you do not have your ur_description installed please do so via:
```
sudo apt install ros-<distro>-ur-description
```
Where is the ROS distribution your machine is running on. You may want to run MoveIt to plan and execute actions on the arm. You can do so by simply entering the following commands after launching ur_modern_driver:
```
roslaunch ur5_moveit_config ur5_moveit_planning_execution.launch
roslaunch ur5_moveit_config moveit_rviz.launch config:=true
```
If you would like to use the ros_control-based approach, use the launch file ur5_ros_control.launch instead of ur5_bringup.launch.

Note: If you are using the ros_control-based approach you will need 2 packages that can be found in the ur_driver package. If you do not have the ur_driver package in your workspace simply copy these packages into your workspace /src folder:
```
ur5_moveit_config
ur_description
```