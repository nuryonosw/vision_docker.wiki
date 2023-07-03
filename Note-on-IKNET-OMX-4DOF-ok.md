Start with a Conda and Cuda installed docker image
Install ROS2, follow the official ROS2 guide and combine with robotis guide
Install 
conda install pytorch cudatoolkit=11.0 -c pytorch

Create conda environment with the matching python version with the ROS2 used

From 
[https://stackoverflow.com/questions/54843067/no-module-named-torch](https://stackoverflow.com/questions/54843067/no-module-named-torch)
`conda create -n env_pytorch python=3.6`

`conda activate env_pytorch`

`pip install torchvision` 

Follow 
[https://github.com/youtalk/iknet](https://github.com/youtalk/iknet)


How to run

source ~/ros2_ws/install/setup.bash

source ~/ros2_ws/install/local_setup.bash


ros2 launch open_manipulator_x_controller open_manipulator_x_controller.launch.py

~/iknet# conda activate my_iknet


python3 iknet_inference.py --x 0.1 --z 0.1





source your original openmanipulator workspace before compile

Activate conda env, go to IKNET directory, source IKNET OMX version
Run IKNET OMX version