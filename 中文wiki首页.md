### 帮助文档
* [开始使用Koala](https://github.com/oklai/koala/wiki/%E4%B8%AD%E6%96%87wiki%E9%A6%96%E9%A1%B5#koala)
* [安装指南](https://github.com/oklai/koala/wiki/%E4%B8%AD%E6%96%87wiki%E9%A6%96%E9%A1%B5#-1)
* [Ruby安装及如何把ruby添加到系统环境变量](https://github.com/oklai/koala/wiki/%E4%B8%AD%E6%96%87wiki%E9%A6%96%E9%A1%B5#rubyruby)
* [如何添加项目](https://github.com/oklai/koala/wiki/%E4%B8%AD%E6%96%87wiki%E9%A6%96%E9%A1%B5#-2)
* [更改编译输出路径](https://github.com/oklai/koala/wiki/%E4%B8%AD%E6%96%87wiki%E9%A6%96%E9%A1%B5#-3)
* [文件批量操作功能](https://github.com/oklai/koala/wiki/%E4%B8%AD%E6%96%87wiki%E9%A6%96%E9%A1%B5#-4)
* [设置默认编译选项](https://github.com/oklai/koala/wiki/%E4%B8%AD%E6%96%87wiki%E9%A6%96%E9%A1%B5#-5)
* [项目配置功能](https://github.com/oklai/koala/wiki/%E5%A6%82%E4%BD%95%E4%BD%BF%E7%94%A8%E9%A1%B9%E7%9B%AE%E9%85%8D%E7%BD%AE%E5%8A%9F%E8%83%BD%EF%BC%9F)
* [使用自定义版本的编译组件](https://github.com/oklai/koala/wiki/%E4%B8%AD%E6%96%87wiki%E9%A6%96%E9%A1%B5#-6)
* [Ubutnu13.04下安装后无法启动解决方法](https://github.com/oklai/koala/wiki/Ubutnu13.04%E4%B8%8B%E5%AE%89%E8%A3%85%E5%90%8E%E6%97%A0%E6%B3%95%E5%90%AF%E5%8A%A8%E8%A7%A3%E5%86%B3%E6%96%B9%E6%B3%95)
* [Fedora 20 下面安装后无法启动解决方法](https://github.com/oklai/koala/wiki/Fedora-20-%E4%B8%8B%E9%9D%A2%E5%AE%89%E8%A3%85%E5%90%8E%E6%97%A0%E6%B3%95%E5%90%AF%E5%8A%A8%E8%A7%A3%E5%86%B3%E6%96%B9%E6%B3%95)
* [Koala1.4编译bootstrap报错](https://github.com/oklai/koala/wiki/Koala1.4%E7%BC%96%E8%AF%91bootstrap%E6%8A%A5%E9%94%99)

### 开始使用Koala

Koala是一个开源的预处理语言图形编译工具，目前已支持Less、Sass、Compass与CoffeeScript。
  
**功能特性**
* **多语言支持：** 支持Less、Sass、Compass与CoffeeScript。
* **实时监听与编译：** 在后台监听文件的变动，检测到文件被修改后将自动进行编译。
* **编译选项支持：** 可以设置与自定义你需要的编译选项。
* **压缩支持：** Less、Sass可直接编译生成压缩后的css代码。 
* **错误提示：** 编译中如果遇到错误，Koala将在右下角提示并显示出具体的出错地方，方便开发者快速定位。
* **跨平台：** Windows、Mac、Linux完美支持。

### 安装指南

在官网下载你的系统版本的安装包，Koala内置编译组件，安装后可直接使用。  
使用Sass同学，你需要在系统中安装好ruby。  
在Windows中安装Ruby请参照"[Ruby安装及如何把ruby添加到系统环境变量](https://github.com/oklai/koala/wiki/%E4%B8%AD%E6%96%87wiki%E9%A6%96%E9%A1%B5#rubyruby)"；  
Linux用户可通过命令行方式安装或使用软件包管理器安装；  
如果你Mac用户，可直接跳过，mac系统中默认包含了ruby。

### Ruby安装及如何把ruby添加到系统环境变量
安装Ruby：  
到这里下载Ruby [http://rubyinstaller.org/downloads/](http://rubyinstaller.org/downloads/)。  
安装时注意需要勾选"Add Ruby executables to your Path"选项：  
![安装步骤](http://ww4.sinaimg.cn/mw690/6fb2c1e4gw1e61alkcgwxj20e90b2tb6.jpg)  

如果你已安装Ruby，但Koala还是提示没找到，请参照下面的设置。  
假设ruby的安装目录为：`c:\ruby`；  
在"计算机（我的电脑）" -> "属性" -> "高级系统设置(高级)" -> "环境变量" -> "系统变量"下找到PATH，编辑然后把`c:\ruby\bin;`加入到PATH。如果没有项 PATH，可以选择添加新变量，然后添加 PATH 作为名称，添加`c:\ruby\bin;`作为值。


### 如何添加项目

直接拖拽目录到窗口即可添加项目；或者点击左上角的加好图标，在弹出的选择框中选择你的项目目录。

### 更改编译输出路径

文件默认的输出路径为文件所在目录，右键文件或者点击输出路径旁边的编辑图标都可修改输出目录。  
你也可在项目配置文件中指定输出目录，请参照"[项目配置功能](https://github.com/oklai/koala/wiki/%E5%A6%82%E4%BD%95%E4%BD%BF%E7%94%A8%E9%A1%B9%E7%9B%AE%E9%85%8D%E7%BD%AE%E5%8A%9F%E8%83%BD%EF%BC%9F)"。

### 文件批量操作功能

文件列表支持点选与划选，按下`ctrl(command) + a`可选中全部文件，选中后右键菜单，可进行批量操作，支持批量设置输出路径、批量编译、批量移出。

### 设置默认编译选项

默认下文件添加后没有选中任何编译选项，如果你想添加文件时自动选中你需要的选项，可进入"设置"页面，找到你使用的语言的目录，勾选你需要的选项。  
你也可在项目配置文件中设置，请参照"[项目配置功能](https://github.com/oklai/koala/wiki/%E5%A6%82%E4%BD%95%E4%BD%BF%E7%94%A8%E9%A1%B9%E7%9B%AE%E9%85%8D%E7%BD%AE%E5%8A%9F%E8%83%BD%EF%BC%9F)"。

### 如何使用自定义版本的编译器。
有时候你希望能使用最新版本的编译器而Koala内置的又没有更新到最新，或者你希望让Koala使用你本地的编译器。你可以打开"设置"页面，在"一般设置"中的"使用系统组件"下勾选你使用的编译器。勾选后再在进行编译时，Koala将直接调用你本地的编译命令。当然这个功能的前提是你已经在系统中安装好编译组件并且可以直接在终端中执行。  
![use-system-libs](http://ww3.sinaimg.cn/mw690/6fb2c1e4gw1e61ayz3kt0j20bl04m74b.jpg)