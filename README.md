# Caffe for chexagon

This is our fork to use [Caffe deep learning framework](https://caffe.berkeleyvision.org/) on the [chexagon](https://github.com/chexagon) organization

## Known uses 

* [Image API](https://github.com/chexagon/imageapi) through [CH Java Caffe](https://github.com/chexagon/ch-java-caffe)

## Supported CUDA and GPUs

Currently the code supports CUDA 12.9 with nvidia driver 575

See the list of [supported GPUs](https://download.nvidia.com/XFree86/Linux-x86_64/575.57.08/README/supportedchips.html)

## Java support

There's java support to talk to Caffe on [CH Java Caffe](https://github.com/chexagon/ch-java-caffe)

### Compiling

This example is for Ubuntu 24 on x86_64 and arm64. You might need to adjust things in other systems

#### Install requirements

```
distribution=$(. /etc/os-release;echo $ID$VERSION_ID | sed -e 's/\.//g')
arch=$(uname -m)
wget https://developer.download.nvidia.com/compute/cuda/repos/$distribution/$arch$/cuda-keyring_1.1-1_all.deb
sudo dpkg -i cuda-keyring_1.1-1_all.deb

sudo apt update
sudo DEBIAN_FRONTEND=noninteractive apt install -y \
 cuda-toolkit-12-9 \
 libgoogle-glog-dev \
 libprotobuf-dev \
 protobuf-compiler \
 libhdf5-dev \
 libhdf5-serial-dev \
 libleveldb-dev \
 libopencv-dev \
 libboost-thread-dev \
 libopenblas-dev \
 liblmdb-dev \
 libboost-filesystem-dev \
 libsnappy-dev \
 libboost-regex-dev \
 make \
 g++
```

#### Compile Caffe C++ library (no python)

```
CUDA_DIR=/usr/local/cuda

# create caffe make config
cat > Makefile.config << EOF
        USE_CUDNN := 0
        USE_PKG_CONFIG := 1

        OPENCV_VERSION := 4
        BLAS := open
                
        CUDA_DIR := ${CUDA_DIR}
        BUILD_DIR := build
        
        CUDA_ARCH := --gpu-architecture=all-major                        

        INCLUDE_DIRS := /usr/local/include \\
                        /usr/include/opencv4 \\
                        /usr/include/hdf5/serial  \\
                        ${CUDA_DIR}/include
        
        LIBRARY_DIRS := /usr/local/lib \\
                        /usr/lib \\
                        /usr/lib/${ARCH}-linux-gnu \\
                        /usr/lib/${ARCH}-linux-gnu/hdf5/serial                
        Q ?= @
EOF

make lib

# show compiled files
ls build/lib/
```

## Versioning

The format is the standard Major.Minor.Revision where:

* Major = Change this if you make incompatible API changes
* Minor =  Change this if you add functionality in a backwards-compatible manner
* Revision = Change this if you make backwards-compatible bug fixes

Whenever making changes to the caffe library, make sure to update the C library Makefile with corresponding [Major](/Makefile#14), [Minor](/Makefile#15) and [Revision](/Makefile#16) values. 
