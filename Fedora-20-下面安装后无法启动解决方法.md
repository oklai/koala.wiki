Fedora 20 下安装后无法启动解决方法

1.下载tar(.gz)格式安装包，如 koala_2.0.1_amd64.tar.gz

2.转移到当前目录，解压tar包，如同指令 tar -xf koala_2.0.1_amd64.tar.gz，解压之后得到koala文件夹

3.转移文件夹到常用目录：如 #mv koala /opt/koala.

4.运行koala：如 $cd /opt/koala , ./koala

5.可能这时,点koala不能启动,解决方法

  32位系统：$ cd /usr/lib 
  (64位系统：$ cd /usr/lib64)， 
  找到当前目录下面 libudev.so.* 的文件（libudev.so.为这个lib的名字，需要针对下面的进行转换。） 
  执行指令进行软连接，如：#ln -s libudev.so. libudev.so.0 （记得转换当前文件名。） 

6.重试第四步，到此就可以了正常启动koala了.