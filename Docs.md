### Getting Started with Koala

Koala is a open source gui compiler for preprocessing languages, currently support Less, Sass, Compass, CoffeeScript, out of the box and cross-platform.  

**Features**
* **Multi-language Support:** support for Less,Sass, CoffeeScript and Compass Framework.
* **Real-time Compilation:** listening files, compile automatically when the file changes, that everything is running in the background without user action.
* **Compile Options Support:** you can set the compiler options for each file.
* **Compression:** auto compress code after compilation is completed.
* **Error Notification:** if encountered an error during compilation, koala will pop up the error message.
* **Cross-platform:** koala can run in Windows, Mac and Linux.

### Installation Guide

Download your system version of the installation package in official website, Koala built-in compiler components, can be directly use after installation.  
The Sass compiled function need system has been installed ruby. If you’re using OS X, you’ll already have Ruby installed. And Koala has built-in Ruby on Windows version.

### Add project

Drag and drop a folder into the window to add project, or click the plus icon in the top left corner and select your project folder.

### Change output path

By default, the output path is the file directory. If you want to change it, right-click on the file and select "Set output path". You can also click the edit icon near the output path.  
You can also set output directory in the project configuration file, please refer to "[Using project settings](https://github.com/oklai/koala/wiki/Using-project-settings)".

### Batch file operations: set output path, compile, remove

Select multiple files first, right-click on them to display the menu.  
Use the mouse to select file elements, individually or in a group, `ctrl(command) + a` to select all.

### Set the default compiler options

Open the settings window, find the language you use on the column, select the compiler options you need.After setting, the new file will apply the settings.   
You can also be set in the project configuration file, please refer to "[Using project settings](https://github.com/oklai/koala/wiki/Using-project-settings)".

### Use custom compiler versions
Sometimes you need to use a custom version of the compiler, you can set in Advanced Settings Of compiler.  
Settings --> Sass/LESS --> Advanced Settings  
If you have installed the compiler in your system, you can just select "Use the system compiler" option, If not, you need to fill in the full path to the executable file.