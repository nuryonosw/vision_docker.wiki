nsw@nsw-focal2:~$ nvidia-smi
Tue Feb 27 11:01:16 2024       
+-----------------------------------------------------------------------------------------+
| NVIDIA-SMI 550.54.14              Driver Version: 550.54.14      CUDA Version: 12.4     |
|-----------------------------------------+------------------------+----------------------+
| GPU  Name                 Persistence-M | Bus-Id          Disp.A | Volatile Uncorr. ECC |
| Fan  Temp   Perf          Pwr:Usage/Cap |           Memory-Usage | GPU-Util  Compute M. |
|                                         |                        |               MIG M. |
|=========================================+========================+======================|
|   0  NVIDIA GeForce RTX 3080 Ti     Off |   00000000:01:00.0  On |                  N/A |
|  0%   56C    P8             43W /  350W |     231MiB /  12288MiB |      7%      Default |
|                                         |                        |                  N/A |
+-----------------------------------------+------------------------+----------------------+
                                                                                         
+-----------------------------------------------------------------------------------------+
| Processes:                                                                              |
|  GPU   GI   CI        PID   Type   Process name                              GPU Memory |
|        ID   ID                                                               Usage      |
|=========================================================================================|
|    0   N/A  N/A      1329      G   /usr/lib/xorg/Xorg                            114MiB |
|    0   N/A  N/A      1567      G   /usr/bin/gnome-shell                           54MiB |
|    0   N/A  N/A     14128      G   ...sion,SpareRendererForSitePerProcess         30MiB |
|    0   N/A  N/A     59156      G   /opt/teamviewer/tv_bin/TeamViewer              12MiB |
+-----------------------------------------------------------------------------------------+
nsw@nsw-focal2:~$ nvcc --version
nvcc: NVIDIA (R) Cuda compiler driver
Copyright (c) 2005-2019 NVIDIA Corporation
Built on Sun_Jul_28_19:07:16_PDT_2019
Cuda compilation tools, release 10.1, V10.1.243

On the Host

![image](https://github.com/nuryonosw/vision_docker/assets/44266017/16bbc5be-3c37-4e40-a45a-ece302b47817)



![image](https://github.com/nuryonosw/vision_docker/assets/44266017/387ab09e-3019-4dbf-aeb9-0944d9f3bd11)


On the container

![image](https://github.com/nuryonosw/vision_docker/assets/44266017/bfacf510-4d9c-4c4f-bac3-ec089d2e0ca9)



root@nsw-focal2:/catkin_ros# python3
Python 3.8.10 (default, May 26 2023, 14:05:08) 
[GCC 9.4.0] on linux
Type "help", "copyright", "credits" or "license" for more information.
>>> import torch
>>> print(torch.cuda.is_available())
True
>>> 
>>> print(torch.version.cuda)
11.1
>>> print(torch.backends.cudnn.version())
8005
>>> 




root@nsw-focal2:/catkin_ros# pip list
Package                       Version             
----------------------------- --------------------
absl-py                       1.4.0               
actionlib                     1.14.0              
angles                        1.9.13              
astunparse                    1.6.3               
attrs                         19.3.0              
autobahn                      17.10.1             
Automat                       0.8.0               
bcrypt                        3.1.7               
beautifulsoup4                4.8.2               
blinker                       1.4                 
bondpy                        1.8.6               
breezy                        3.0.2               
cachetools                    5.3.1               
camera-calibration            1.17.0              
camera-calibration-parsers    1.12.0              
catkin                        0.8.10              
catkin-pkg                    0.5.2               
catkin-pkg-modules            0.5.2               
cbor                          1.0.0               
certifi                       2019.11.28          
chardet                       3.0.4               
Click                         7.0                 
cloudpickle                   2.2.1               
colorama                      0.4.3               
configobj                     5.0.6               
constantly                    15.1.0              
controller-manager            0.19.6              
controller-manager-msgs       0.19.6              
cryptography                  2.8                 
cupshelpers                   1.0                 
cv-bridge                     1.16.2              
cycler                        0.11.0              
Cython                        0.29.35             
dbus-python                   1.2.16              
defer                         1.0.6               
defusedxml                    0.6.0               
Deprecated                    1.2.7               
diagnostic-analysis           1.11.0              
diagnostic-common-diagnostics 1.11.0              
diagnostic-updater            1.11.0              
distro                        1.4.0               
docutils                      0.16                
dulwich                       0.19.15             
dynamic-reconfigure           1.7.3               
empy                          3.3.2               
entrypoints                   0.3                 
fastimport                    0.9.8               
gast                          0.3.3               
gazebo-plugins                2.9.2               
gazebo-ros                    2.9.2               
gencpp                        0.7.0               
geneus                        3.0.0               
genlisp                       0.4.18              
genmsg                        0.6.0               
gennodejs                     2.0.2               
genpy                         0.6.15              
google-auth                   2.20.0              
google-auth-oauthlib          1.0.0               
google-pasta                  0.2.0               
gpg                           1.13.1-unknown      
grpcio                        1.54.2              
h5py                          2.10.0              
html5lib                      1.0.1               
httplib2                      0.14.0              
hyperlink                     19.0.0              
idna                          2.8                 
image-geometry                1.16.2              
importlib-metadata            6.6.0               
incremental                   16.10.1             
interactive-markers           1.12.0              
joint-state-publisher         1.15.1              
joint-state-publisher-gui     1.15.1              
Keras-Preprocessing           1.1.2               
keyring                       18.0.1              
kiwisolver                    1.4.4               
language-selector             0.1                 
laser-geometry                1.6.7               
launchpadlib                  1.10.13             
lazr.restfulclient            0.14.2              
lazr.uri                      1.0.3               
lxml                          4.5.0               
lz4                           3.0.2+dfsg          
macaroonbakery                1.3.1               
Markdown                      3.4.3               
MarkupSafe                    2.1.3               
matplotlib                    2.2.5               
message-filters               1.16.0              
moveit-core                   1.1.12              
moveit-ros-planning-interface 1.1.12              
moveit-ros-visualization      1.1.12              
mpi4py                        3.0.3               
netifaces                     0.10.4              
networkx                      3.1                 
nose                          1.3.7               
numpy                         1.23.0              
oauthlib                      3.1.0               
olefile                       0.46                
opt-einsum                    3.3.0               
paramiko                      2.6.0               
Pillow                        6.2.2               
pip                           20.0.2              
protobuf                      4.23.3              
psutil                        5.5.1               
py-ubjson                     0.14.0              
pyasn1                        0.5.0               
pyasn1-modules                0.3.0               
pycairo                       1.16.2              
pycryptodomex                 3.6.1               
pycups                        1.9.73              
pydot                         1.4.1               
PyGithub                      1.43.7              
Pygments                      2.3.1               
PyGObject                     3.36.0              
PyHamcrest                    1.9.0               
PyJWT                         1.7.1               
pymacaroons                   0.13.0              
PyNaCl                        1.3.0               
PyOpenGL                      3.1.0               
pyOpenSSL                     19.0.0              
pyparsing                     3.0.9               
pypng                         0.0.20              
PyQRCode                      1.2.1               
PyQt5                         5.14.1              
pyRFC3339                     1.1                 
python-apt                    2.0.1+ubuntu0.20.4.1
python-dateutil               2.8.2               
python-gitlab                 2.0.1               
python-gnupg                  0.4.5               
python-qt-binding             0.4.4               
python-snappy                 0.5.3               
PyTrie                        0.2                 
pytz                          2019.3              
PyWavelets                    1.4.1               
PyYAML                        5.3.1               
qt-dotgraph                   0.4.2               
qt-gui                        0.4.2               
qt-gui-cpp                    0.4.2               
qt-gui-py-common              0.4.2               
requests                      2.22.0              
requests-oauthlib             1.3.1               
requests-unixsocket           0.2.0               
resource-retriever            1.12.7              
roman                         2.0.0               
rosbag                        1.16.0              
rosboost-cfg                  1.15.8              
rosclean                      1.15.8              
roscreate                     1.15.8              
rosdep                        0.22.2              
rosdep-modules                0.22.2              
rosdistro                     0.9.0               
rosdistro-modules             0.9.0               
rosgraph                      1.16.0              
rosinstall                    0.7.8               
rosinstall-generator          0.1.23              
roslaunch                     1.16.0              
roslib                        1.15.8              
roslint                       0.12.0              
roslz4                        1.16.0              
rosmake                       1.15.8              
rosmaster                     1.16.0              
rosmsg                        1.16.0              
rosnode                       1.16.0              
rosparam                      1.16.0              
rospkg                        1.5.0               
rospkg-modules                1.5.0               
rospy                         1.16.0              
rosservice                    1.16.0              
rostest                       1.16.0              
rostopic                      1.16.0              
rosunit                       1.15.8              
roswtf                        1.16.0              
rqt-action                    0.4.9               
rqt-bag                       0.5.1               
rqt-bag-plugins               0.5.1               
rqt-console                   0.4.11              
rqt-dep                       0.4.12              
rqt-graph                     0.4.14              
rqt-gui                       0.5.3               
rqt-gui-py                    0.5.3               
rqt-image-view                0.4.17              
rqt-launch                    0.4.9               
rqt-logger-level              0.4.11              
rqt-moveit                    0.5.10              
rqt-msg                       0.4.10              
rqt-nav-view                  0.5.7               
rqt-plot                      0.4.13              
rqt-pose-view                 0.5.11              
rqt-publisher                 0.4.10              
rqt-py-common                 0.5.3               
rqt-py-console                0.4.10              
rqt-reconfigure               0.5.5               
rqt-robot-dashboard           0.5.8               
rqt-robot-monitor             0.5.14              
rqt-robot-steering            0.5.12              
rqt-runtime-monitor           0.5.9               
rqt-rviz                      0.7.0               
rqt-service-caller            0.4.10              
rqt-shell                     0.4.11              
rqt-srv                       0.4.9               
rqt-tf-tree                   0.6.3               
rqt-top                       0.4.10              
rqt-topic                     0.4.13              
rqt-web                       0.4.10              
rsa                           4.9                 
rviz                          1.14.20             
scikit-image                  0.14.5              
scipy                         1.4.1               
SecretStorage                 2.3.1               
sensor-msgs                   1.13.1              
service-identity              18.1.0              
setuptools                    45.2.0              
simplejson                    3.16.0              
sip                           4.19.21             
six                           1.16.0              
smach                         2.5.1               
smach-ros                     2.5.1               
smclib                        1.8.6               
soupsieve                     1.9.5               
srdfdom                       0.6.4               
systemd-python                234                 
tensorboard                   2.13.0              
tensorboard-data-server       0.7.1               
tensorflow                    2.3.0               
tensorflow-estimator          2.3.0               
termcolor                     2.3.0               
tf                            1.13.2              
tf-conversions                1.13.2              
tf2-geometry-msgs             0.7.6               
tf2-kdl                       0.7.6               
tf2-py                        0.7.6               
tf2-ros                       0.7.6               
topic-tools                   1.16.0              
torch                         1.10.0+cu111        
torchaudio                    0.10.0+rocm4.1      
torchvision                   0.11.0+cu111        
Twisted                       18.9.0              
txaio                         2.10.0              
typing-extensions             4.10.0              
u-msgpack-python              2.1                 
urdfdom-py                    0.4.6               
urllib3                       1.25.8              
vcstools                      0.1.42              
wadllib                       1.3.3               
webencodings                  0.5.1               
Werkzeug                      2.3.6               
wheel                         0.34.2              
wrapt                         1.15.0              
wsaccel                       0.6.2               
wstool                        0.1.18              
xacro                         1.14.16             
zipp                          3.15.0              
zope.interface                4.7.1             