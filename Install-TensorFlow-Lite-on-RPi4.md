Source: https://qengineering.eu/install-tensorflow-2-lite-on-raspberry-pi-4.html

```
# the tools needed
$ sudo apt update
$ sudo apt upgrade
$ sudo apt install cmake

# download the latest TensorFlow version (2.6.0)
$ wget -O tensorflow.zip https://github.com/tensorflow/tensorflow/archive/v2.6.0.zip

# unpack
$ unzip tensorflow.zip
$ cd tensorflow-2.6.2

# get the dependencies
$ ./tensorflow/lite/tools/make/download_dependencies.sh

# run the C++ installation (± 25 min)
$ ./tensorflow/lite/tools/make/build_rpi_lib.sh

# install the flatbuffers
$ cd ~/tensorflow/tensorflow/lite/tools/make/downloads/flatbuffers
$ mkdir build
$ cd build
$ cmake ..
$ make -j4
$ sudo make install
$ sudo ldconfig

# clean up
$ cd ~
$ rm tensorflow.zip
```