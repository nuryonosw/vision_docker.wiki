## This note describe how to get Yolact and GGCNN running concurently

### First Docker Container


Start by running **jtact_gg_230124** (a163f4994bdb) to run the GGCNN

Open up 5 (five terminals) using this command

```bash
xhost +local:docker
```

```bash
docker exec -it container_name bash
```

On the **first terminal** run (ensure the u2d2, realsense connected to USB port and dynamixel power is apllied)

`cd d435_sixmika_ws`

```bash
source devel/setup.bash
```

```bash
roslaunch open_manipulator_controllers cam_tj.launch sim:=false
```

Go to the **second terminal**. run

`cd catkin_ros/`

`source devel/setup.bash`

```bash
roslaunch mvp_grasping wrist_realsense.launch
```

On the **third terminal**

`cd catkin_ros/`

`source devel/setup.bash`

```bash
rosrun ggrasp ggrasp_predict_rt.py 
```


On the **fourth terminal**

`cd catkin_ros/`

`source devel/setup.bash`

`rqt`

On the **fifth terminal**

`cd d435_sixmika_ws`

`source devel/setup.bash`

```bash
rosrun om_moveit_examples wpick_ggcnn.py
```

### Second Docker Container


Run another container from **yolo_ros_noetic_conda_yolact_eruvae_omx_201122** (2b2450c960ef), it was named **pickplace**

Open two terminal, on the **first terminal**

`xhost +local:docker`

`docker exec -it container_name bash`

`cd opencv_ws`

`source devel/setup.bash`

`conda activate yolact`

```bash
roslaunch yolact_ros d435_yolact_ros.launch
```

On the **second terminal** 

`docker exec -it container_name bash`

`rqt`


### Note
It is worth to remember that the gripping action based on

`target_pose=tfh.convert_pose(gp,'camera_depth_optical_frame','world')` in the script

whereas camera_depth_optical_frame was defined using statif tf from this launch

`<include file="$(find open_manipulator_ar_markers)/launch/rs_omx_ar_pose.launch"/>`

which initiates

` <node pkg="tf" type="static_transform_publisher" name="camera_frame_to_realsense_frame"
      args="0.036 -0.0115 0.07 0 0 0 link7 camera_link 10" />`
