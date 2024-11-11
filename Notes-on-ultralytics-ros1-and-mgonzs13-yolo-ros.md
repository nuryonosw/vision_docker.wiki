# ultralytics ros1 



# mgzon yolo ros2 ---test_yolo_ros2

`ros2 launch realsense2_camera rs_launch.py enable_rgbd:=true enable_sync:=true align_depth.enable:=true enable_color:=true enable_depth:=true rgb_camera.color_profile:=640x480x30 pointcloud_enable:=true align_depth.enable:=true
`

`ros2 launch yolo_bringup yolov8.launch.py model:=yolov8m-seg.pt input_image_topic:="/camera/camera/color/image_raw"`


`ros2 run rviz2 rviz2`