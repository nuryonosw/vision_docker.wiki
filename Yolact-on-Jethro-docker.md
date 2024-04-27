** **Install Conda on container****[https://docs.conda.io/projects/miniconda/en/latest/](https://docs.conda.io/projects/miniconda/en/latest/)

These four commands quickly and quietly install the latest 64-bit version of the installer and then clean up after themselves. To install a different version or architecture of Miniconda for Linux, change the name of the .sh installer in the wget command.


`mkdir -p ~/miniconda3`

`wget https://repo.anaconda.com/miniconda/Miniconda3-latest-Linux-x86_64.sh -O ~/miniconda3/miniconda.sh`

`bash ~/miniconda3/miniconda.sh -b -u -p ~/miniconda3`

`rm -rf ~/miniconda3/miniconda.sh`

After installing, initialize your newly-installed Miniconda. The following commands initialize for bash and zsh shells:

`~/miniconda3/bin/conda init bash`

`~/miniconda3/bin/conda init zsh`

**Follow Yolact ROS guide**

`conda create -n yolact python=3.6`

`conda install pytorch==1.10.1 torchvision==0.11.2 torchaudio==0.10.1 cudatoolkit=11.2 -c pytorch -c conda-forge`


alternatives worked on jt_mikata041233

`conda install pytorch==1.8.0 torchvision==0.9.0 torchaudio==0.8.0 cudatoolkit=11.1 -c pytorch -c conda-forge`


run this on terminal

`pip install torchvision==0.5.0`

`pip install cython`
`pip install opencv-python pillow pycocotools matplotlib`

dont forget symbolic link

`cp ~/miniconda3/envs/yolact/lib/libopenh264.so ~/miniconda3/envs/yolact/lib/libopenh264.so.5`

`conda install cython`

`conda install pycocotools`

`pip install pyrealsense2`


`