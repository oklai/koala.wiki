Ubutnu13.04下安装后无法启动解决方法
### 32位操作系统
1.下载安装包,安装

 $ sudo dpkg -i koala_**.deb

2.可能没有安装ruby,还要去安装一下ruby

 $ sudo apt-get install ruby

3.可能这时,点koala不能启动,解决方法

 $ cd /lib/i386-linux-gnu

 $ sudo ln -s libudev.so.1 libudev.so.0


 到此就可以了正常启动koala了.


### 64位操作系统
1.下载安装包,安装

 $ sudo dpkg -i koala_**.deb

2.可能没有安装ruby,还要去安装一下ruby

 $ sudo apt-get install ruby

3.可能这时,点koala不能启动,解决方法

 $ cd /lib/x86_64-linux-gnu

 $ sudo ln -s libudev.so.1 libudev.so.0


 到此就可以了正常启动koala了.







