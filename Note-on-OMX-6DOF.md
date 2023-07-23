**Follow robotis user manual on openmanipulatorx and catkin_make it before proceed to OMX6**

**Install dependent packages**

`source ~/.bashrc`

`sudo apt-get install ros-noetic-ros-controllers ros-noetic-gazebo* ros-noetic-moveit* ros-noetic-industrial-core`

`sudo apt install ros-noetic-dynamixel-sdk ros-noetic-dynamixel-workbench*`

`sudo apt install ros-noetic-robotis-manipulator`

**Download and build OpenMANIPULATOR-X packages**

`cd ~/catkin_ws/src/`

`git clone -b noetic-devel https://github.com/ROBOTIS-GIT/open_manipulator.git`

`git clone -b noetic-devel https://github.com/ROBOTIS-GIT/open_manipulator_msgs.git`

`git clone -b noetic-devel https://github.com/ROBOTIS-GIT/open_manipulator_simulations.git`

`git clone https://github.com/ROBOTIS-GIT/open_manipulator_dependencies.git`

`cd ~/catkin_ws && catkin_make`

**OMX6**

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

**Launch OMX 6DOF Controller with moveit on Gazebo**

`roslaunch open_manipulator_6dof_controller open_manipulator_6dof_controller.launch use_moveit:=true use_platform:=false`

`roslaunch open_manipulator_6dof_gazebo open_manipulator_6dof_gazebo.launch`

**Update AR track**
`git clone https://github.com/machinekoder/ar_track_alvar.git -b noetic-devel`

**TELEOP JOYSTICK**

`export ROS_NAMESPACE=/open_manipulator_6dof`

`roslaunch teleop_twist_joy teleop.launch`

`roslaunch open_manipulator_6dof_teleop open_manipulator_6dof_teleop_joystick.launch`


