### 32 bit operating system

* 1. Download the installation package, installation

$ sudo dpkg -i koala_**.deb

2. There may not be installed ruby, but also to install ruby

$ sudo apt-get install ruby

3. The possible point at this time, the koala cannot start, solution

$ cd /lib/i386-linux-gnu

$ sudo ln -s libudev.so.1 libudev.so.0

To this can be the normal starting koala.
