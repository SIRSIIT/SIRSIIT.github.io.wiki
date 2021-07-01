# Franka Emika Panda

***
### Settings
**IP**: 172.31.1.51  
**Web**: https://172.31.1.51/  (certificate error is normal)  
**User**: admin
**Password**: sirsgenova  


***

### Installation:
Follow [https://frankaemika.github.io/docs](https://frankaemika.github.io/docs)

***

### Procedural steps
```
roslaunch franka_control franka_control.launch robot_ip:=172.31.1.51

roslaunch franka_gripper franka_gripper.launch robot_ip:=172.31.1.51

roslaunch panda_moveit_config panda_moveit.launch 
```
How to:

- recover from an error:
 
```
rostopic pub /franka_control/error_recovery/goal franka_control/ErrorRecoveryActionGoal "header:
  seq: 0
  stamp:
    secs: 0
    nsecs: 0
  frame_id: ''
goal_id:
  stamp:
    secs: 0
    nsecs: 0
  id: ''
goal: {}"
```
- send a command to the gripper
```
rostopic pub /franka_gripper/gripper_action/goal control_msgs/GripperCommandActionGoal "header:
  seq: 0
  stamp:
    secs: 0
    nsecs: 0
  frame_id: ''
goal_id:
  stamp:
    secs: 0
    nsecs: 0
  id: ''
goal:
  command:
    position: 0.006
    max_effort: 0.0"
```