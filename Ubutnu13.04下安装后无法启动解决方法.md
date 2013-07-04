Ubutnu13.04下安装后无法启动解决方法

1.下载安装包,安装  

`$ sudo dpkg -i koala_**.deb`

2.可能没有安装ruby,还要去安装一下ruby  

`$ sudo apt-get install ruby`

3.可能这时,点koala不能启动,解决方法  

32位系统：`$ cd /lib/i386-linux-gnu`  

64位系统：`$ cd /lib/x86_64-linux-gnu`  

`$ sudo ln -s libudev.so.1 libudev.so.0`

如果该目录下没有libudev文件，可以先安装好libudev，在执行`ln`命令：

* [libudev0 for 32bit](https://launchpad.net/ubuntu/+source/udev/175-0ubuntu19/+build/4325790/+files/libudev0_175-0ubuntu19_i386.deb)
* [libudev0 for 64bit](https://launchpad.net/ubuntu/+source/udev/175-0ubuntu19/+build/4325788/+files/libudev0_175-0ubuntu19_amd64.deb)

到此就可以了正常启动koala了.