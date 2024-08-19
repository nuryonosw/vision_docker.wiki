Another head up to check

[How to resolve Torch not compiled with CUDA enabled](https://www.educative.io/answers/how-to-resolve-torch-not-compiled-with-cuda-enabled)

[How to check pytorch version](https://phoenixnap.com/kb/check-pytorch-version)

Activate python3

`python3`

Check CUDA availability in PyTorch

`import torch`

`print(torch.cuda.is_available())`

Check pytorch version
```torch.__version__```

Check CUDA version in PyTorch
  
`print(torch.version.cuda)`
 
Get number of available GPUs in PyTorch
  
`print(torch.cuda.device_count())`
 
Get properties of CUDA device in PyTorch
  
`print(torch.cuda.get_device_properties("cuda:0"))`
 
In case you more than one GPUs than you can check their properties by changing "cuda:0" to "cuda:1', "cuda:2" and so on.

Get CUDA device name in PyTorch
  
`print(torch.cuda.get_device_name("cuda:0"))`
 
In case you more than one GPUs than you can check their names by changing "cuda:0" to "cuda:1', "cuda:2" and so on.

Get cudnn version in pytorch

`print(torch.backends.cudnn.version())`

`print(torch.backends.cudnn.enabled)`
`

Another method

On Ubuntu Cuda V8:

`$ cat /usr/local/cuda/version.txt`
  
You can also get some insights into which CUDA versions are installed with:

`$ ls -l /usr/local | grep cuda`


which will give you something like this:

`lrwxrwxrwx  1 root root    9 Mar  5  2020 cuda -> cuda-10.2`

`drwxr-xr-x 16 root root 4096 Mar  5  2020 cuda-10.2`

`drwxr-xr-x 16 root root 4096 Mar  5  2020 cuda-8.0.61`

Given a sane PATH, the version cuda points to should be the active one (10.2 in this case).

NOTE: This only works if you are willing to assume CUDA is installed under /usr/local/cuda (which is true for the independent installer with the default location, but not true e.g. for distributions with CUDA integrated as a package). 


For CUDA version:

`nvcc --version`

Or use,

`nvidia-smi`

For cuDNN version:

For Linux:

Use following to find path for cuDNN:

`$ whereis cuda`
`cuda: /usr/local/cuda`

Then use this to get version from header file,

`$ cat /usr/local/cuda/include/cudnn.h | grep CUDNN_MAJOR -A 2`



[How to get the CUDA version?](https://stackoverflow.com/questions/9727688/how-to-get-the-cuda-version)
