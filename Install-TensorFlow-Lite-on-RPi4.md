Source: https://qengineering.eu/install-tensorflow-2-lite-on-raspberry-pi-4.html

```
# the tools needed
$ sudo apt update
$ sudo apt upgrade
$ sudo apt install cmake

# download the latest TensorFlow version (2.6.0)
$ wget -O tensorflow.zip https://github.com/tensorflow/tensorflow/archive/v2.6.0.zip

# unpack and give the folder a convenient name
$ unzip tensorflow.zip
$ mv tensorflow-2.6.0 tensorflow
$ cd tensorflow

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