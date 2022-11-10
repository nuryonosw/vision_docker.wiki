`git clone https://github.com/ROBOTIS-GIT/open_manipulator_friends`

`cd open_manipulator_friends/`

`git clone https://github.com/zang09/open_manipulator_6dof_simulations`

`git clone https://github.com/zang09/open_manipulator_6dof_application`

*Edit teleop cpp and comment wait() on line 46*



`cd /catkin_ws/src/open_manipulator_friends/open_manipulator_6dof_application`

**To enable TTYUSB**


`docker run -it --privileged -v /dev/bus/usb:/dev/bus/usb --net=host --gpus all --env="NVIDIA_DRIVER_CAPABILITIES=all" --env="DISPLAY" --env="QT_X11_NO_MITSHM=1" --volume="/tmp/.X11-unix:/tmp/.X11-unix:rw" yolo_ros_noetic_conda_yolact_eruvae_omx`

**RUN roscore**


**Launch OMX 6DOF Controller**

`roslaunch open_manipulator_6dof_controller open_manipulator_6dof_controller.launch dynamixel_usb_port:=/dev/ttyUSB0`

**Launch OMX 6DOF GUI**

`roslaunch open_manipulator_6dof_control_gui open_manipulator_6dof_control_gui.launch`

**Launch OMX 6DOF Controller with moveit**

`roslaunch open_manipulator_6dof_controller open_manipulator_6dof_controller.launch use_moveit:=true dynamixel_usb_port:=/dev/ttyUSB0`

**Update AR track**
`git clone https://github.com/machinekoder/ar_track_alvar.git -b noetic-devel`


