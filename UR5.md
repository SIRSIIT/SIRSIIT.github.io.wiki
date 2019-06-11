# Universal Robots UR5

## Requirements:
```
git clone https://github.com/ros-industrial/universal_robot.git
git clone https://github.com/ros-industrial/ur_modern_driver.git
```
## Usage:
If you would like to run this package to connect to the hardware, you only need to run the following launch file.
```
roslaunch ur_modern_driver urXX_bringup.launch robot_ip:=ROBOT_IP_ADDRESS [172.31.1.87]
```