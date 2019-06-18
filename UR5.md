# Universal Robots UR5

## Requirements:
```
git clone https://github.com/ros-industrial/universal_robot.git
git clone https://github.com/ros-industrial/ur_modern_driver.git
```
## Usage:
If you would like to run this package to connect to the hardware, you only need to run the following launch file.
```
roslaunch ur_modern_driver ur5_bringup.launch robot_ip:=172.31.1.87
```
or
```
roslaunch ur_modern_driver ur5_ros_control.launch robot_ip:=172.31.1.87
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

**Note**: If you are using the ros_control-based approach you will need 2 packages that can be found in the ur_driver package. If you do not have the ur_driver package in your workspace simply copy these packages into your workspace /src folder:
```
ur5_moveit_config
ur_description
```
The driver currently supports two position trajectory controllers; a position based and a velocity based. They are both loaded via the launch file, but only one of them can be running at the same time. By default the velocity based controller is started. You can switch controller by calling the appropriate service:
```
rosservice call /universal_robot/controller_manager/switch_controller "start_controllers:
- 'vel_based_pos_traj_controller'
stop_controllers:
- 'pos_based_pos_traj_controller'
strictness: 1"
```
Be sure to stop the currently running controller either before or in the same call as you start a new one, otherwise it will fail.

The position based controller should stay closer to the commanded path, while the velocity based react faster (trajectory execution start within 50-70 ms, while it is in the 150-180ms range for the position_based. Usage without ros_control as well as the old driver is also in the 170ms range).

**Note** that the PID values are not optimally tweaked as of this moment.

To use ros_control together with MoveIt, be sure to add the desired controller to the controllers.yaml in the ur5_moveit_config/config folder. Add the following:
```
controller_list:
 - name: /vel_based_pos_traj_controller #or /pos_based_pos_traj_controller
   action_ns: follow_joint_trajectory
   type: FollowJointTrajectory
   default: true
   joints:
      - shoulder_pan_joint
      - shoulder_lift_joint
      - elbow_joint
      - wrist_1_joint
      - wrist_2_joint
      - wrist_3_joint
```
## rqt_plot
Command:
```
/vel_based_pos_traj_controller/state/desired/velocities[i]
/vel_based_pos_traj_controller/state/actual/velocities[i]
```
## joint_group_vel_controller/command

Command:
```
rostopic pub -1 /joint_group_vel_controller/command std_msgs/Float64MultiArray "layout: 
  dim:
  - label: ''
    size: 0
    stride: 0
  data_offset: 0
data: [0.1, 0.0,0.0,0.0,0.0,0.0]"
```
