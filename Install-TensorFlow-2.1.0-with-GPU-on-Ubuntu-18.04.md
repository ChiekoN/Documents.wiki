# Install TensorFlow 2.1.0
This is a note I wrote when I installed **TensorFlow 2.1.0 with GPU** in my Ubuntu 18.04.

History:

I previously installed TensorFlow 1.14 with GPU on my Ubuntu, which originally was with kernel 5.0.0. However, TensorFlow 1.14 GPU requires CUDA 10.0, which works on kernel 4.15 on Ubuntu 18.04([Document about this](https://github.com/ChiekoN/Documents/wiki/Install-TensorFlow-GPU-and-other-packages-in-Ubuntu-18.04)). So I had to install:
- Kernel 5.0.0 -> 4.15
- CUDA 10.0 & cuDNN
- TensorFlow 1.14

This time, TensorFlow 2.1.0, which I wanted to install, required CUDA 10.1, which worked with kernel 5.0.0. (Sigh...) And this note describes all about what I needed to do to install TensorFlow 2.1.0 with GPU.


Basic guide: https://www.tensorflow.org/install/gpu

## Requirements
- NVIDIA GPU drivers = **CUDA 10.1** requires **418.x** or higher
- CUDA Toolkit = TensorFlow **>= 2.1.0** supports **CUDA 10.1**
- CUPTI (ships with the CUDA Toolkit)
- **cuDNN SDK 7.6**
- TensorRT6.0 (optional)

## Procedure
### 1. Kernel on Ubuntu 18.04

  For CUDA 10.1, kernel version **5.0.0** is supported (See the requirements and install guide: https://docs.nvidia.com/cuda/archive/10.1/cuda-installation-guide-linux/index.html)

  If my Ubuntu is working on the different version of kernel, I have to setup kernel 5.0.0. (In this case, yes I have to)

  About how to install the specific version of kernel in Ubuntu 18.04, see [this doc](https://github.com/ChiekoN/Documents/wiki/Install-TensorFlow-GPU-and-other-packages-in-Ubuntu-18.04#11-kernel-installation).

### 2. (Check and install NVIDIA GPU driver)

   **NOTE** : When I installed kernel 5.0.0 and switched to that from kernel 4.15, NVIDIA driver which was used in kernel 4.15 wasn't available anymore.
   CUDA 10.1 includes NVIDIA driver 418 and it is automatically installed on kernel 5.0.0 when CUDA Toolkit is installed in the next step. So I didn't need this section to simply accomplish the whole installation. However I'll leave this section as a reminder of some commands and operations that relate to NVIDIA driver. If I already have a NVIDIA driver installed, I need to uninstall it first (see the bottom of this section to know how to do it), then go to the CUDA installation.

  - To check the current NVIDIA driver in use:
  ```
  $ nvidia-smi
  ```

  - To see GPU name,
  ```
  $ nvidia-smi --query-gpu=name --format=csv,noheader
  
  GeForce GTX 1050 Ti
  ```

  - To know the recommended driver,
  ```
  $ ubuntu-drivers devices

  == /sys/devices/pci0000:00/0000:00:01.0/0000:01:00.0 ==
  modalias : pci:v000010DEd00001C82sv00001458sd00003746bc03sc00i00
  vendor   : NVIDIA Corporation
  model    : GP107 [GeForce GTX 1050 Ti]
  driver   : nvidia-driver-418-server - distro non-free
  driver   : nvidia-driver-390 - distro non-free
  driver   : nvidia-driver-440-server - distro non-free recommended
  driver   : nvidia-driver-435 - distro non-free
  driver   : nvidia-driver-440 - distro non-free
  driver   : xserver-xorg-video-nouveau - distro free builtin
  ```

  - To install the recommended driver:
  ```
  $ sudo ubuntu-drivers autoinstall
  ```

  - To uninstall the installed nvidia driver:
  ```
  $ sudo apt purge nvidia*
  ```

### 3. Install CUDA 10.1 and cuDNN SDK 7.6
Follow the instruction in https://www.tensorflow.org/install/gpu

OR:

#### CUDA 10.1


1. Download CUDA Toolkit 10.1 Runfile from https://developer.nvidia.com/cuda-10.1-download-archive-base
2. In the downloaded directory, `sudo sh cuda_<version>_linux.run` (an interactive menu starts and requires some response)
3. `sudo nvidia-xconfig`
4. reboot

**NOTE:** If I want to remove the previous CUDA installation,
```
$ sudo /usr/local/cuda-10.1/bin/cuda-uninstaller
```

For further information, refer to this official "Quick Start Guide": https://docs.nvidia.com/cuda/cuda-quick-start-guide/index.html#ubuntu-x86_64-run


#### cuDNN SDK 7.6

1. Access to :https://developer.nvidia.com/rdp/cudnn-archive
2. Choose & Download: `cuDNN Runtime Library for Ubuntu 18.04(Deb)` & `cuDNN Developer Library for Ubuntu18.04 (Deb)`
3. Install libraries. Execute the following commands in the directory where the deb files were downloaded:
  ```
  $ sudo dpkg -i libcudnn7_x.x.x-1+cudax.x_amd64.deb
  $ sudo dpkg -i libcudnn7-dev_7.x.x.x-1+cudax.x_amd64.deb
  ```
Reference: https://docs.nvidia.com/deeplearning/cudnn/install-guide/index.html#installlinux-deb

### 4. Install TensorFlow 2.1.0

   Using conda:
   ```
   $ conda install tensorflow-gpu
   ```


## Check the TensorFlow installation

```
$ Python
Python 3.7.3 (default, Mar 27 2019, 22:11:17)
[GCC 7.3.0] :: Anaconda, Inc. on linux
Type "help", "copyright", "credits" or "license" for more information.
>>> import tensorflow as tf
>>> tf.__version__
'2.1.0'
>>> tf.config.list_physical_devices('GPU')
[PhysicalDevice(name='/physical_device:GPU:0', device_type='GPU')]
```
