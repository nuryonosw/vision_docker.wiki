**Welcome to the vision_docker wiki!**

**Grant superuser**

`sudo chmod 666 /var/run/docker.sock`

**Using GUI's with Docker**

```bash
xhost +local:docker
```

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

`docker kill $(docker ps -q)`????

**Remove All Docker Containers**

`docker rm $(docker ps -a -q)`????

**List All Container and size**

`docker ps -a -s`

**Run Docker Image-complete version**

`docker run -it --privileged --net=host --gpus all     --env="NVIDIA_DRIVER_CAPABILITIES=all"     --env="DISPLAY"     --env="QT_X11_NO_MITSHM=1"     --volume="/tmp/.X11-unix:/tmp/.X11-unix:rw" ${image_name}`

**with full usb support**

`docker run -it --privileged -v /dev/bus/usb:/dev/bus/usb --net=host --gpus all --env="NVIDIA_DRIVER_CAPABILITIES=all" --env="DISPLAY" --env="QT_X11_NO_MITSHM=1" --volume="/tmp/.X11-unix:/tmp/.X11-unix:rw" yolo_ros_noetic_conda_yolact_eruvae_omx`

****Set Container Name ****

`docker run --name foo foo:latest`

`docker run --name iknet -it --privileged -v /dev/bus/usb:/dev/bus/usb --net=host --gpus all --env="NVIDIA_DRIVER_CAPABILITIES=all" --env="DISPLAY" --env="QT_X11_NO_MITSHM=1" --volume="/tmp/.X11-unix:/tmp/.X11-unix:rw" osrf/ros:foxy-desktop-omx`


**SHM Size**

```docker run --name zact_ud -it --shm-size=512m --privileged -v /dev/bus/usb:/dev/bus/usb --net=host --gpus all --env="NVIDIA_DRIVER_CAPABILITIES=all" --env="DISPLAY" --env="QT_X11_NO_MITSHM=1" --volume="/tmp/.X11-unix:/tmp/.X11-unix:rw" 120824_zact```

** **Mount host directory****

`docker run --name jt_train -it --privileged -v /dev/bus/usb:/dev/bus/usb -v ~/grasping_dataset/archive:/home --net=host --gpus all --env="NVIDIA_DRIVER_CAPABILITIES=all" --env="DISPLAY" --env="QT_X11_NO_MITSHM=1" --volume="/tmp/.X11-unix:/tmp/.X11-unix:rw" jt_ggcnn_mikata_041233`



**Building Images**

`docker build -f docker/Dockerfile --force-rm -t graspkpnet .`



The way Visual Studio does it is a little bit odd.

Instead of launching docker build in the folder with the Dockerfile, it launches in the parent folder and specifies the Dockerfile with the -f option.

I was using the demo project (trying to create a minimal solution for another question) and struck the same situation.

Setup for my demo project is

\WorkerService2  ("solution" folder)

   +- WorkerService2.sln

   +- WorkserService2  ("project" folder)

       +- DockerFile

       +- WorkerService2.csproj

       +- ... other program files

So I would expect to go

`cd \Workerservice2\WorkerService2`

`docker build .`

But I get your error message.

Instead, go to the parent directory, with the .sln file and use the docker -f option to specify the Dockerfile to use in the subfolder:

`cd \Workerservice2`

`docker build -f WorkerService2\Dockerfile --force-rm -t worker2/try7 .`

`docker run -it worker2/try7`    

Note the final dot on the docker build command.

For docker the final part of the command is the location of the files that Docker will work with. Usually this is the folder with the Dockerfile in, but that's what's different about how VS does it. In this case the dockerfile is specified with the -f. Any paths (such as with the COPY instruction in the dockerfile) are relative to the location specified. The . means "current directory", which in my example is \WorkerService2.

**More guides**

[https://christitus.com/docker-guide/](https://christitus.com/docker-guide/)

**Shared Memory Sizing**

[https://www.deepanseeralan.com/tech/changing-shmem-size-of-docker-container/](https://www.deepanseeralan.com/tech/changing-shmem-size-of-docker-container/)

[https://bobcares.com/blog/docker-shm-size/](https://bobcares.com/blog/docker-shm-size/)

**Copy File from Host**

`docker cp cam_sixmika_ws.tar.xz jg2mikata:home/Documents`

https://www.hackster.io/shahizat/lidar-integration-with-ros-noetic-on-the-nvidia-jetson-sbcs-d1ee37

**Note on docker libcuda problem**

[https://ubuntu.pkgs.org/20.04/ubuntu-multiverse-amd64/libcudart10.1_10.1.243-3_amd64.deb.html](https://ubuntu.pkgs.org/20.04/ubuntu-multiverse-amd64/libcudart10.1_10.1.243-3_amd64.deb.html)


### Dealing with keep exiting container
```bash
docker run --name yolov7ros -it --shm-size=512m --privileged -v /dev/bus/usb:/dev/bus/usb --net=host --gpus all --env="NVIDIA_DRIVER_CAPABILITIES=all" --env="DISPLAY" --env="QT_X11_NO_MITSHM=1" --volume="/tmp/.X11-unix:/tmp/.X11-unix:rw" yolov7_ros tail -f /dev/null
```
