### drivers
```sh
sudo add-apt-repository ppa:graphics-drivers/ppa
sudo apt-get update
sudo apt-get install nvidia-375
```
* reboot

### cuda 8.0
```
cuda@aduc:~$ lspci | grep -i nvidia
01:00.0 VGA compatible controller: NVIDIA Corporation GM200 [GeForce GTX 980 Ti] (rev a1)
01:00.1 Audio device: NVIDIA Corporation Device 0fb0 (rev a1)
```

* https://developer.nvidia.com/cuda-downloads
```sh
sudo dpkg -i cuda-repo-ubuntu1604_8.0.61-1_amd64.deb
sudo apt-get update
sudo apt-get install cuda
```
### cuDNN
```
cuDNN v5.1 Library for Linux
```

### tf 1.0