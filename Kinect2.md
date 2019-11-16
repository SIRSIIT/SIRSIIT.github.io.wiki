## Install libfreenect2 

from [here](https://github.com/OpenKinect/libfreenect2#protonect-complains-about-no-device-connected-or-failure-opening-device).

## Install cuda

from [here](https://docs.nvidia.com/cuda/cuda-installation-guide-linux/index.html).

## Procedural steps 

- Plug the Kinect into a USB 3.0 port
- check that everything is working 
 ```
cd ~/ros_git/src/libfreenect2/build/bin/
./Protonect
 ```
- Clone the [repository](https://github.com/SIRSIIT/iai_kinect2_iit/tree/iit_workspace) for using the Kinect One (Kinect v2) in ROS.
- If you need to calibrate the Kinect use this [tutorial](https://github.com/code-iai/iai_kinect2/tree/master/kinect2_calibration).
- Open a terminal and type `roslaunch kinect2_bridge kinect2_bridge.launch` to launch the Kinect on a ROS node.
- Use the [sirsiit_vision](https://github.com/SIRSIIT/sirsiit_vision) repository to start playing ;) 