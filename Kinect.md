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
- `roslaunch kinect2_bridge kinect2_bridge.launch`
- Use the [sirsiit_vision](https://github.com/SIRSIIT/sirsiit_vision) repository