Ensure your host machine has NVidia driver installed. 

Better if cuda also installed.

FYI CUDA on right top of nvidia-smi is not what installed but what is recommended for the NVidia Driver installed.

Installing CUDA on Docker Container

1. Start your container

2. For CUDA 11.5 folllow [CUDA Toolkit 11.5 Downloads](https://developer.nvidia.com/cuda-11-5-0-download-archive?target_os=Linux&target_arch=x86_64&Distribution=Ubuntu&target_version=20.04&target_type=deb_local)

in detail in can be shown here

`wget https://developer.download.nvidia.com/compute/cuda/repos/ubuntu2004/x86_64/cuda-ubuntu2004.pin`

`sudo mv cuda-ubuntu2004.pin /etc/apt/preferences.d/cuda-repository-pin-600`

`wget https://developer.download.nvidia.com/compute/cuda/11.5.0/local_installers/cuda-repo-ubuntu2004-11-5-local_11.5.0-495.29.05-1_amd64.deb`

`sudo dpkg -i cuda-repo-ubuntu2004-11-5-local_11.5.0-495.29.05-1_amd64.deb`

`sudo apt-key add /var/cuda-repo-ubuntu2004-11-5-local/7fa2af80.pub`

`sudo apt-get update`

`sudo apt-get -y install cuda`


Configure the server to work with the CUDA toolkit. Move the CUDA path to the system’s PATH, then add the CUDA Toolkit library path to the LD_LIBRARY_PATH so that the CUDA toolkit link loader will be updated with the location of shared libraries.

3. Installing CUDNN

Goto [https://docs.nvidia.com/deeplearning/cudnn/archives/index.html](https://docs.nvidia.com/deeplearning/cudnn/archives/index.html)

Ensure the compatibilty Matrix [https://docs.nvidia.com/deeplearning/cudnn/archives/cudnn-841/support-matrix/index.html](https://docs.nvidia.com/deeplearning/cudnn/archives/cudnn-841/support-matrix/index.html)

Follow [https://docs.nvidia.com/deeplearning/cudnn/archives/cudnn-841/install-guide/index.html](https://docs.nvidia.com/deeplearning/cudnn/archives/cudnn-841/install-guide/index.html)

but if

E: Version ‘8.3.1.22-1+cuda10.2’ for ‘libcudnn8’ was not found show up

`sudo apt-get install libcudnn8`

or

![cudnn install error](https://github.com/nuryonosw/vision_docker/assets/44266017/7bb0a41a-75d2-4dd3-89f5-94d3ecb99ca3)


For suitable Pytorch version go to [https://pytorch.org/get-started/previous-versions/](https://pytorch.org/get-started/previous-versions/)

as for Pytorch 1.10.0 for CUDA 11.1 can be found in [https://pytorch.org/get-started/previous-versions/#linux-and-windows-25](https://pytorch.org/get-started/previous-versions/#linux-and-windows-25)

`pip install torch==1.10.0+cu111 torchvision==0.11.0+cu111 torchaudio==0.10.0 -f https://download.pytorch.org/whl/torch_stable.html`
