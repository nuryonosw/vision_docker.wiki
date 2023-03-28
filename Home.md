**Welcome to the vision_docker wiki!**

**Grant superuser**

`sudo chmod 666 /var/run/docker.sock`

**Using GUI's with Docker**

`xhost +local:docker`

**New Terminal from same container**

Check the running container

`sudo docker ps`

Look out for container ID.

`docker exec -it <container ID> bash`


**Commit changes to container**

Check the running container

`sudo docker ps`

Look out for container ID.

Commit to new IMAGE

`docker commit <container ID> IMAGENAME`

**Save Docker image as file**

You will need to save the Docker image as a tar file:

`docker save -o <path for generated tar file> <image name>` 

Then copy your image to a new system with regular file transfer tools such as cp, scp or rsync(preferred for big files). After that you will have to load the image into Docker:

`docker load -i <path to image tar file>`
PS: You may need to sudo all commands.

EDIT: You should add filename (not just directory) with -o, for example:

`docker save -o c:/myfile.tar centos:16`

**Stop All Container**

`docker kill $(docker ps -q)`

**Remove All Docker Containers**

`docker rm $(docker ps -a -q)`

**List All Container and size**

`docker ps -a -s`

**Run Docker Image-complete version**

`docker run -it --privileged --net=host --gpus all     --env="NVIDIA_DRIVER_CAPABILITIES=all"     --env="DISPLAY"     --env="QT_X11_NO_MITSHM=1"     --volume="/tmp/.X11-unix:/tmp/.X11-unix:rw" ${image_name}`

**with full usb support**

`docker run -it --privileged -v /dev/bus/usb:/dev/bus/usb --net=host --gpus all --env="NVIDIA_DRIVER_CAPABILITIES=all" --env="DISPLAY" --env="QT_X11_NO_MITSHM=1" --volume="/tmp/.X11-unix:/tmp/.X11-unix:rw" yolo_ros_noetic_conda_yolact_eruvae_omx`

**Set Container Name **
`docker run --name foo foo:latest`

`docker run --name iknet -it --privileged -v /dev/bus/usb:/dev/bus/usb --net=host --gpus all --env="NVIDIA_DRIVER_CAPABILITIES=all" --env="DISPLAY" --env="QT_X11_NO_MITSHM=1" --volume="/tmp/.X11-unix:/tmp/.X11-unix:rw" osrf/ros:foxy-desktop-omx`

**More guides**

[https://christitus.com/docker-guide/](https://christitus.com/docker-guide/)

[https://www.deepanseeralan.com/tech/changing-shmem-size-of-docker-container/](https://www.deepanseeralan.com/tech/changing-shmem-size-of-docker-container/)

[https://bobcares.com/blog/docker-shm-size/](https://bobcares.com/blog/docker-shm-size/)