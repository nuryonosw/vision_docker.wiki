# ultralytics ros1 -- ultra_ros1


```bash
xhost +local:docker
```
```bash
cd ~/catkin_ws/
source devel/setup.bash
```



```bash
roslaunch ultralytics_ros tracker.launch debug:=true
```
![](https://github.com/nuryonosw/vision_docker/blob/main/docker_wiki_images/alpaca_ultra_ros1.png)



# mgzon yolo ros2 ---test_yolo_ros2

```bash
ros2 launch realsense2_camera rs_launch.py enable_rgbd:=true enable_sync:=true align_depth.enable:=true enable_color:=true enable_depth:=true rgb_camera.color_profile:=640x480x30 pointcloud_enable:=true align_depth.enable:=true
```
```bash
ros2 launch yolo_bringup yolov8.launch.py model:=yolov8m-seg.pt input_image_topic:="/camera/camera/color/image_raw"
```

```bash
ros2 run rviz2 rviz2
```

![](https://github.com/nuryonosw/vision_docker/blob/main/docker_wiki_images/mgzon13_yolo_ros2.png)
