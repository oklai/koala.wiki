## Getting started
Select a project, right-click on it and choose "Project Settings" --> "new settings" --> choose the language you use.
Then koala will create a "koala-config.json" file under you project directory, you can edit it and set custom settings.  
When the "koala-config.json" file modify, koala will auto reload the project with the configuration in "koala-config.json".

## Configuration properties

### language
*(string)* Don't need to edit.

### http_path
*(string)* Set this to the root of your project. Defaults to "/".

### sass\_dir/less\_dir/coffee\_dir
*(string)* The directory where the sass/less/coffee file are kept. It is relative to the http_path.  
By default, koala will load files of all directories. If change this propertie to a directory, koala will just load the specified directory file. 

### css\_dir/javascripts\_dir
*(string)* The directory where the css/javascripts are kept. It is relative to the http_path too.

### options
The default compile option of all the files in project.  
If you want to change the compile options for individual files, select the file, you can change the settings on the right column.

### custom_options
*(array)* If some of the options you need is not inside "options", you can add it here.  
Please use the full name of options.  e.g. ["--scss", ... ,"--no-cache"].  
Run the command "sass -h", "lessc -h", "coffee -h" to see all options.  

### include_paths
*(array)* An array of filesystem paths or importers which should be searched for Less/Sass templates imported with the @import directive.  
It be equivalent to "--include-path" for Less and "--load-path PATH" for Sass.

### require_libs
*(array)* A array of ruby libraries, require them before running Sass.  
It be equivalent to "--require LIB" for Sass.