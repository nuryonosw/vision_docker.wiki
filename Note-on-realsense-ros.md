i think you have to clone this into your catkin workspace:
https://github.com/pal-robotics/ddynamic_reconfigure

This is similar to dynamic reconfigure, but allows you to modify parameters without a cfg file.

**Install realsense SDK**

[https://github.com/IntelRealSense/librealsense](https://github.com/IntelRealSense/librealsense)

how to

[https://github.com/IntelRealSense/librealsense/blob/master/doc/distribution_linux.md#installing-the-packages](https://github.com/IntelRealSense/librealsense/blob/master/doc/distribution_linux.md#installing-the-packages)

**Clone and Compile realsense ROS**

[https://github.com/IntelRealSense/realsense-ros/tree/ros1-legacy](https://github.com/IntelRealSense/realsense-ros/tree/ros1-legacy)

`git clone -b ros1-legacy https://github.com/IntelRealSense/realsense-ros.git`

**Clone and Compile rgb-d launch**

[https://github.com/ros-drivers/rgbd_launch.git](https://github.com/ros-drivers/rgbd_launch.git)

```git clone -b noetic-devel https://github.com/ros-drivers/rgbd_launch.git```