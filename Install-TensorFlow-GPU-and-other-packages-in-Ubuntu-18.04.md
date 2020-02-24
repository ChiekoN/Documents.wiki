
I recently got Linux (Ubuntu 18.04) with GPU (GTX 1050 ti) for myself, and set up so I can work on my Deep Learning projects. This is my first time to own Linux privately. I'm going to describe what kind of packages I installed and how I installed them as a note.

On this machine, I am going to use:
- C++
- Python
- Machine Learning packages (numpy, Pandas, scikit-learn etc)
- Deep Learning packages (Tensorflow GPU, Keras)
- OpenCV


## Problems
Most things went without serious problems during installation. However, I struggled to install tensorflow GPU especially because of dependency. After all, I realised the fact that:

To install **Tensorflow-gpu 1.14** (the newest stable version at the moment),
  - I need **CUDA Toolkit 10.0** (tensorflow-gpu 1.14 supports CUDA 10.0)
  - I need **cuDNN v7.6.3 for CUDA 10.0**
  - I need **linux kernel version 4.15** (CUDA 10.0 supports kernel v4.15 on Ubuntu 18.04)

My problem started where my **Ubuntu 18.04** came with **kernel 5.0.0-25-generic** by default (also **4.18.0-15-generic** had been installed already, but **NOT 4.15**). At first I just installed the newest version of CUDA Toolkit 10.1 (that supports linux kernel 5.0.0), cuDNN for CUDA 10.1, and TensorFlow for GPU 1.14 ......then I got an error. After a lot of search, I realised the dependency of packages listed above.

Other problem which was hard to solve was kernel installation. To meet dependency of TensorFlow GPU, I decided to install older version of kernel(4.15). To do that I tried:
```
$ sudo apt-get install linux-image-4.15.0-55-generic
$ sudo apt-get install linux-headers-4.15.0-55-generic
```
as most information I found online pointed out. However, I found I couldn't use **wifi connection** on that kernel installed by `apt-get`(Wifi worked when I switched to other kernels installed by default such as 5.0.0). After some (actually a lot of) examination, I discovered that wireless module was not installed by `apt-get`, I still don't know why though. By downloading kernel source and compiling, I successfully installed kernel 4.15 which was able to have wireless connection. If you would like to know how to do this exclusively, please go to [Use Supported Linux kernel Version](#kernel) section.

Below, I am going to describe how I installed those packages as well as other necessary packages in my new Ubuntu 18.04.


## General Packages
First I install some packages that are necessary and useful for the setup.

### build-essential
```
$ sudo apt-get install build-essential
```

### git
```
$ sudo apt-get install git
```

### openssl

Apparently the latest version is not available by `apt-get` ([source](https://askubuntu.com/questions/1102803/how-to-upgrade-openssl-1-1-0-to-1-1-1-in-ubuntu-18-04)), I get the latest version(1.1.1) from [github](https://github.com/openssl/openssl), build and install. ([OpenSSL official page](https://www.openssl.org/source/) for more information)

In a directory (e.g. I created `~/install/` for my convenience),
```
$ git clone https://github.com/openssl/openssl.git
$ cd  openssl
$ ./config
$ make
$ make test
$ sudo make install
```
**NOTE:** Later I install `cmake` by compiling, and it will fail because it can't find `libssl.so` in `/usr/lib`. To avoid it, do this:
```
$ cd /usr/local/lib
$ sudo cp libcrypto.so.3 libcrypto.a libssl.so.3 /usr/lib/.
$ cd /usr/lib
$ sudo ln -s libcrypto.so.3 libcrypto.so
$ sudo ln -s libssl.so.3 libssl.so
```

### cmake
**NOTE:** I need **3.13.4** for one of my projects, but it's not available in `apt-get`. Therefore I download source and make.

In a directory (e.g. `~/install/`),
```
$ git clone https://gitlab.kitware.com/cmake/cmake.git
```
or, download source from https://gitlab.kitware.com/cmake/cmake with zip file and then unzip the downloaded file. Then run the following command.
```
$ cd cmake
$ ./bootstrap && make && sudo make install
```

### openssh-server
```
$ sudo apt-get install openssh-server
```

## OpenCV for C++
I followed this OpenCV official tutorial "[Installation in linux](https://docs.opencv.org/master/d7/d9f/tutorial_linux_install.html)".

#### 1. Install packages required by OpenCV

Install required packages. It might change based on what you need and already installed. For details see the tutorial linked above.
  ```
  $ sudo apt-get install libgtk2.0-dev pkg-config libavcodec-dev libavformat-dev libswscale-dev
  $ sudo apt-get install libtbb2 libtbb-dev libjpeg-dev libpng-dev libtiff-dev libjasper-dev libdc1394-22-dev
  ```
  **NOTE:** I am going to install python and numpy by anaconda, so didn't install `python-dev` and `python-numpy` here.


#### 2. Get the latest OpenCV source and make

The latest version at the moment is **4.1.1**. I heard that I need OpenCV >= 4 to use some DNN features.

  In a directory (e.g. `~/install/`)
  ```
  $ git clone https://github.com/opencv/opencv.git
  $ cd opencv
  $ mkdir build
  $ cd build
  $ cmake -D CMAKE_BUILD_TYPE=Release -D CMAKE_INSTALL_PREFIX=/usr/local ..
  $ make -j7
  $ sudo make install
  ```

## Python

#### 1. Install anaconda
Download **anaconda** installer for linux from [this page](https://www.anaconda.com/distribution/#download-section). Open the link in a browser, and choose "Linux" -> "Python 3.7" -> "Download".

After finishing downloading the installer (e.g. `Anaconda3-2019.07-Linux-x86_64.sh`), go to `~/Downloads/` directory in a terminal, and execute `sh`.
```
$ sudo sh ./Anaconda3-2019.07-Linux-x86_64.sh
```

#### 2. Install openCV for python
```
$ pip install opencv-python
```

By this, I can use Python3.7, numpy, Pandas, scikit-learn, jupyter notebook, matplotlib, etc. from anaconda.


## TensorFlow GPU
As I mentioned earlier, I need to care about the dependency in order to install TensorFlow GPU without problems.

The requirement and the procedure for TensorFlow GPU installation is well explained in [TensorFlow Object Detection API tutorial:Installation](https://tensorflow-object-detection-api-tutorial.readthedocs.io/en/latest/install.html). I basically followed this instruction. However, versions had to be swapped so that it matches my own situation.

I found that currently **CUDA Toolkit 10.0** is supported by the latest TensorFlow GPU (version **1.14**). So what I have to prepare at the moment are:

- Anaconda Python 3.7 (already installed earlier)
- NVIDIA GPU (GTX 650 or newer)
- CUDA Toolkit 10.0
- cuDNN v7.6.3 for CUDA 10.0
- linux kernel version 4.15

<a name="kernel"></a>
### 1. Assign Supported Kernel Version
As mentioned earlier, I need to have CUDA 10.0 for TensorFlow GPU 1.14, and for that I have to be on linux kernel 4.15.

Firstly, I can check which version kernel is working by this command:
```
$ uname -r
```
Also I can check which kernel versions are in my linux machine by this:
```
$ dpkg --list | grep linux-image
```

In my case, the kernel currently working is 5.0, and I also have 4.18 in my machine. I need to install 4.15 then specify it as default kernel. If you already have the target version of kernel and it's not the one currently working, skip "Kernel Installation" and go to [Set a specific kernel as default](#grub).

#### 1.1 Kernel Installation
1. In a browser, open [this page owned by 'kernel.org'](https://mirrors.edge.kernel.org/pub/linux/kernel/), go to the version I want (in this case it's 4.15, so click `v4.x/` then look for `linux-4.15.tar.gz`). Download tar.gz file.

2. In a terminal, go to `~/Downloads`, and extract files from the downloaded tar.gz file.
   ```
   $ tar xvf linux-4.15.tar.gz
   ```

3. Before starting kernel installation, install other necessary packages.
   ```
   $ sudo apt-get install libncurses-dev bison flex libssl-dev libelf-dev
   ```

4. Go to `linux-4.15/`, then setup `.config` file.
   ```
   $ cd linux-4.15
   $ cp -v /boot/config-$(uname -r) .config
   $ make menuconfig
   ```
   `make menuconfig` launches ncurse configuration program.
   Set necessary parameters (or just as default), save and exit.

5. Make.
   ```
   $ make -j4
   ```

6. Install modules.
   ```
   $ sudo make modules_install
   ```

7. Install kernel.
   ```
   $ sudo make install
   ```


<a name="grub"></a>
#### 1.2 Set a specific kernel as default
Currently, kernel 5.0.0 is set to be used always when the machine reboots. To make kernel 4.15 in use, I should change the setting.

1. Open `/etc/default/grub` file (text file) to edit as super user (e.g. using `vi`).

2. In the file, find the following line:
   ```
   DEFAULT_GRUB=0
   ```
   This means the newest kernel is always used. I need to change this line like `DEFAULT_GRUB="1>N"`. `N` is a index of items under sub-menu of grub menu ([reference](https://superuser.com/questions/1358080/what-does-grub-default-12-mean)). I can see the menu entries in `/boot/grub/grub.cfg` by using the following command:

   ```
   $  awk '/menuentry/  {print $0 }' /boot/grub/grub.cfg

   if [ x"${feature_menuentry_id}" = xy ]; then
     menuentry_id_option="--id"
     menuentry_id_option=""
   export menuentry_id_option
   menuentry 'Ubuntu' --class ubuntu --class gnu-linux --class gnu --class os $menuentry_id_option 'gnulinux-simple-3b746b7f-8d5e-4580-8b2e-c15cddce18a7' {
   submenu 'Advanced options for Ubuntu' $menuentry_id_option 'gnulinux-advanced-3b746b7f-8d5e-4580-8b2e-c15cddce18a7' {
           menuentry 'Ubuntu, with Linux 5.0.0-25-generic' --class ubuntu --class gnu-linux --class gnu --class os $menuentry_id_option 'gnulinux-5.0.0-25-generic-advanced-3b746b7f-8d5e-4580-8b2e-c15cddce18a7' {
           menuentry 'Ubuntu, with Linux 5.0.0-25-generic (recovery mode)' --class ubuntu --class gnu-linux --class gnu --class os $menuentry_id_option 'gnulinux-5.0.0-25-generic-recovery-3b746b7f-8d5e-4580-8b2e-c15cddce18a7' {
           menuentry 'Ubuntu, with Linux 4.18.0-15-generic' --class ubuntu --class gnu-linux --class gnu --class os $menuentry_id_option 'gnulinux-4.18.0-15-generic-advanced-3b746b7f-8d5e-4580-8b2e-c15cddce18a7' {
           menuentry 'Ubuntu, with Linux 4.18.0-15-generic (recovery mode)' --class ubuntu --class gnu-linux --class gnu --class os $menuentry_id_option 'gnulinux-4.18.0-15-generic-recovery-3b746b7f-8d5e-4580-8b2e-c15cddce18a7' {
           menuentry 'Ubuntu, with Linux 4.15.0' --class ubuntu --class gnu-linux --class gnu --class os $menuentry_id_option 'gnulinux-4.15.0-advanced-3b746b7f-8d5e-4580-8b2e-c15cddce18a7' {
           menuentry 'Ubuntu, with Linux 4.15.0 (recovery mode)' --class ubuntu --class gnu-linux --class gnu --class os $menuentry_id_option 'gnulinux-4.15.0-recovery-3b746b7f-8d5e-4580-8b2e-c15cddce18a7' {
   menuentry 'Memory test (memtest86+)' {
   menuentry 'Memory test (memtest86+, serial console 115200)' {

   ```
   Look at under the line started with `submenu`. In my case, I want to choose 5th menu entry of `Ubuntu, with Linux 4.15.0` (not recovery mode) always, which is index 4 (the index starts from 0 from the top). So I set:
   ```
   DEFAULT_GRUB="1>4"
   ```
   in `/etc/default/grub`. Save and close the file.

3. Update grub and reboot.
   ```
   $ sudo update-grub
   $ reboot
   ```
4. Make sure that I am on kernel 4.15.

   ```
   $ uname -r
   4.15.0
   ```

### 2. Install CUDA Toolkit
To install CUDA, I basically followed [NVIDIA CUDA Installation Guide for Linux (for CUDA 10.0)](https://docs.nvidia.com/cuda/archive/10.0/cuda-installation-guide-linux/index.html#ubuntu-installation).

Again, I need to install CUDA 10.0 to use TensorFlow GPU 1.14.

1. In a browser, go to [CUDA 10.0 download page](https://developer.nvidia.com/cuda-10.0-download-archive). Select **"Linux", "x86_64", "Ubuntu", "18.04", "runfile(local)", "Base Installer Download"**. After finishing downloading, there should be the installer downloaded (e.g. `cuda_10.0.130_410.48_linux.run`) in `~/Downloads/`.

2. To install NVIDIA driver (which is installed automatically prior to CUDA installation), Nouveau drivers have to be disabled. I need to create a file `/etc/modprobe.d/blacklist-nouveau.conf` as super user and write the following lines in it.
   ```
   blacklist nouveau
   options nouveau modeset=0
   ```
3. Regenerate the kernel initramfs.
   ```
   $ sudo update-initramfs -u
   $ reboot
   ```
   **NOTE:** After rebooting, the screen appears with wrong resolution. This is because I disabled Nouveau drivers, so it's normal. After successfully installing CUDA Toolkit, this issue will be fixed automatically.

4. In a terminal, go to `~/Downloads/`, and then execute the installer I have downloaded. During installation, I selected all default parameters in my case.
   ```
   $ cd ~/Downloads/
   $ sudo sh ./cuda_cuda_10.0.130_410.48_linux.run
   ```
5. After successfully installed, set environment variables in `.bashrc`.
   ```
   export PATH=/usr/local/cuda-10.0/bin${PATH:+:${PATH}}
   export LD_LIBRARY_PATH=/usr/local/cuda-10.0/lib64\
                            ${LD_LIBRARY_PATH:+:${LD_LIBRARY_PATH}}
   ```
6. reboot. (If CUDA was installed successfully, the display will be back to normal after reboot)

### 3. Install cuDNN
I followed [cuDNN installation tutorial on Linux](https://docs.nvidia.com/deeplearning/sdk/cudnn-install/index.html#install-linux) to install cuDNN.

1. In a browser, go to [cuDNN Download](https://developer.nvidia.com/rdp/cudnn-download)(This page might require log in. Follow the instruction shown until you find cuDNN download links).

2. In "cuDNN Download" page, select appropriate version of cuDNN (in my case, **Download cuDNN v7.6.3 (August 23, 2019), for CUDA 10.0**). Next, select **cuDNN Library for Linux**. Download starts.

3. In a terminal, go to `~/Downloads/`, and find "cudnn-xxx.tgz" file (e.g. `cudnn-10.1-linux-x64-v7.6.3.30.tgz`). Extract it.

   ```
   $ tar -xvf cudnn-10.1-linux-x64-v7.6.3.30.tgz
   ```
   After this, there should be `cuda/` directory in `~/Downloads/`.

4. Install the following files into the CUDA Toolkit directory (`usr/local/cuda`), and change the file permissions.
   ```
   $ sudo cp cuda/include/cudnn.h /usr/local/cuda/include
   $ sudo cp cuda/lib64/libcudnn* /usr/local/cuda/lib64
   $ sudo chmod a+r /usr/local/cuda/include/cudnn.h /usr/local/cuda/lib64/libcudnn*
   ```

### 4. Install TensorFlow GPU
**NOTE:** I wanted to install TensorFlow GPU in my *base environment* in anaconda. If you are going to install it in a specific environment other than base environment, follow [TensorFlow Object Detection API tutorial:Installation](https://tensorflow-object-detection-api-tutorial.readthedocs.io/en/latest/install.html).

1. Install the latest stable version of TensorFlow GPU.
   ```
   $ pip install --upgrade tensorflow-gpu
   ```

2. Check the installation. Run python and load the tensorflow library.
   ```
   $ python
   >>> import tensorflow as tf
   >>> hello = tf.constant('Hello, TensorFlow!')
   >>> sess = tf.Session()
   ```
   I have some output like this:
   ```
   2019-08-30 10:52:12.263721: I tensorflow/stream_executor/platform/default/dso_loader.cc:42] Successfully opened dynamic library libcuda.so.1
   2019-08-30 10:52:12.280282: I tensorflow/stream_executor/cuda/cuda_gpu_executor.cc:1005] successful NUMA node read from SysFS had negative value (-1), but there must be at least one NUMA node, so returning NUMA node zero
   2019-08-30 10:52:12.280756: I tensorflow/core/common_runtime/gpu/gpu_device.cc:1640] Found device 0 with properties: name: GeForce GTX 1050 Ti major: 6 minor: 1 memoryClockRate(GHz): 1.4175
   pciBusID: 0000:01:00.0
   2019-08-30 10:52:12.280918: I tensorflow/stream_executor/platform/default/dso_loader.cc:42] Successfully opened dynamic library libcudart.so.10.0
   2019-08-30 10:52:12.281673: I tensorflow/stream_executor/platform/default/dso_loader.cc:42] Successfully opened dynamic library libcublas.so.10.0
   ...(omitted)
   2019-08-30 10:52:12.383208: I tensorflow/core/common_runtime/gpu/gpu_device.cc:1326] Created TensorFlow device (/job:localhost/replica:0/task:0/device:GPU:0 with 3463 MB memory) -> physical GPU (device: 0, name: GeForce GTX 1050 Ti, pci bus id: 0000:01:00.0, compute capability: 6.1)
   2019-08-30 10:52:12.384545: I tensorflow/compiler/xla/service/service.cc:168] XLA service 0x556d8a270be0 executing computations on platform CUDA. Devices:
   2019-08-30 10:52:12.384557: I tensorflow/compiler/xla/service/service.cc:175]   StreamExecutor device (0): GeForce GTX 1050 Ti, Compute Capability 6.1
   ```
   If there isn't any obvious error seen in output, it seems like it's been successfully installed.

   After, run the following code. All seems good if I have output like this:
   ```
   >>> print(sess.run(hello))
   b'Hello, TensorFlow!'
   ```

## Keras and h5py
It will be useful to have Keras and h5py along with TensorFlow.
```
$ pip install keras
$ conda install h5py
```

## Conclusion
I described how to install packages that are necessary for my projects into my new Ubuntu 18.04 with GPU. Most things were not so complicated apart from installing TensorFlow GPU. For me, understanding kernel installation was challenging. When I lost wifi connection suddenly after I switched to older version of kernel that was installed by `apt-get`, I had no idea to solve the problem... I got a lot of errors and solved one by one, even reinstalled Ubuntu 18.04, and finally everything went okay. I hope it will be much easier with less problems when I install TensorFlow GPU on Ubuntu again.