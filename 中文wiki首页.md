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

#### 安装Koala

在[Koala官网](http://koala-app.com/index-zh.html)根据你的系统平台下载对应的版本。Linux系统要求已安装好ruby运行环境。

#### 添加项目

拖拽文件夹到Koala界面，即可添加项目。如项目目录下有新增文件，点击文件列表上方的刷新按钮，将自动添加新文件。

#### 修改文件输出目录

选择某个文件后，点击路径旁边的"编辑"图标，或单击右键出现操作菜单。可按下ctrl键同时选中多个文件，然后右键操作批量设置。

#### 多文件批量设置

可像文件管理器一样，同时选择多个文件，ctrl, shift, ctrl+a, 鼠标滑选. 选中多个文件后单击右键出现操作菜单，目前功能有设置输出目录、切换自动编译、执行编译、移除文件。

#### 使用指定编译器

某些时候你希望使用指定的某个版本的编译器，如你希望使用Sass pre version, 此时可以打开Koala设置面板，在对应的编译器设置栏，勾选“使用系统设置”；关于“使用指定的编译器”，如果在全局环境中(终端)可以直接执行该编译器命令，如`sass -h`,则无需填写，否则则填写具体的执行路径。