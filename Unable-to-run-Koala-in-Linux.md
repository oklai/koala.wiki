Solution:

32bit: `$ cd /lib/i386-linux-gnu/` or `$cd /usr/lib/`

64bit: `$ cd /lib/x86_64-linux-gnu/` or `$cd /usr/lib64/`

`$ sudo ln -s libudev.so.1 libudev.so.0`

If the `libudev` file in `linux-gnu` directory is not found, please install `libudev0` below:  
* [libudev0 for 32bit](https://launchpad.net/ubuntu/+source/udev/175-0ubuntu19/+build/4325790/+files/libudev0_175-0ubuntu19_i386.deb)
* [libudev0 for 64bit](https://launchpad.net/ubuntu/+source/udev/175-0ubuntu19/+build/4325788/+files/libudev0_175-0ubuntu19_amd64.deb)

Now, try run koala again.