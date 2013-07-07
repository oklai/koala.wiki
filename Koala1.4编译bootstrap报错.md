Koala1.4版本中Less组件也相应地升级到了最新的1.4.1版本，这个版本对一些老语法不再兼容了,bootstrap官方正在做调整，具体的请查看这里[Prepare Bootstrap for LESS 1.4.0](https://github.com/twitter/bootstrap/issues/6037)。

### 解决方案
1、安装nodejs，下载地址：http://nodejs.org/download/

2、打开命令行，安装less 1.3.3版本：`npm install less@1.3.3 -g`；安装完成后执行`lessc -v`命令，如果显示的信息是"lessc 1.3.3 (LESS Compiler)"就代表已安装成功了。

3、Koala设置 > "一般设置" > 在"使用系统组件"中勾选less。参照：[使用自定义版本的组件](https://github.com/oklai/koala/wiki/%E4%B8%AD%E6%96%87wiki%E9%A6%96%E9%A1%B5#-6)

4、重新试试编译bootstrap文件。