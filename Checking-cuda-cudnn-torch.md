Activate python3

`python3`

Check CUDA availability in PyTorch

`import torch`

`print(torch.cuda.is_available())`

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