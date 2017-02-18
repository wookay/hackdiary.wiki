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
### cuDNN 5.1
```
cuDNN v5.1 Library for Linux
```

* .zshrc
```
export LD_LIBRARY_PATH=$LD_LIBRARY_PATH:/usr/local/cuda-8.0/targets/x86_64-linux/lib
export CUDA_HOME=$HOME/ipap/cuda
```

### python3
```
$ sudo apt install python3-pip
$ virtualenv -p $(which python3) --system-site-packages virtualpython3
```

### tf 1.0
```
$ source ~/ipap/virtualpython3/bin/activate
(virtualpython3) aduc% pip3 install --upgrade tensorflow-gpu
```

```python3
(virtualpython3) aduc% python3
Python 3.5.2 (default, Nov 17 2016, 17:05:23) 
[GCC 5.4.0 20160609] on linux
Type "help", "copyright", "credits" or "license" for more information.
>>> import tensorflow
I tensorflow/stream_executor/dso_loader.cc:135] successfully opened CUDA library libcublas.so.8.0 locally
I tensorflow/stream_executor/dso_loader.cc:135] successfully opened CUDA library libcudnn.so.5 locally
I tensorflow/stream_executor/dso_loader.cc:135] successfully opened CUDA library libcufft.so.8.0 locally
I tensorflow/stream_executor/dso_loader.cc:135] successfully opened CUDA library libcuda.so.1 locally
I tensorflow/stream_executor/dso_loader.cc:135] successfully opened CUDA library libcurand.so.8.0 locally
```

### arrayfire
* https://github.com/arrayfire/arrayfire/wiki/Build-Instructions-for-Linux
```
$ sudo apt-get install libopenblas-dev libfftw3-dev liblapacke-dev libfontconfig1-dev
$ git clone https://github.com/arrayfire/arrayfire.git
$ cd arrayfire
$ git submodule init
$ git submodule update
$ mkdir build
$ cd build
$ cmake .. -DCMAKE_BUILD_TYPE=Release -DBUILD_CUDA=ON
$ make install
```