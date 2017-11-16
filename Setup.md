[***for 2.79 official version 1.2.8 skip download***](/s-leger/archipack/wiki/Setup#activate-archipack-addon)

### Video tutorial
Daniel Pool made [this great video tutorial](https://www.youtube.com/watch?v=QhjOHTw9Y_M&feature=youtu.be) for windows users.

### Download lastest from github
[Download page](/s-leger/archipack/)  
In Code tab, use "Clone or download" and choose "Download Zip"  
save the zip.  
![Download](https://github.com/s-leger/images/blob/master/download.png)  

### Setup the addon
In blender open user preference dialog.  
![Setup 1](https://github.com/s-leger/images/blob/master/setup_user_prefs.png)  
  
Choose downloaded zip so blender install the addon  
![Setup 2](https://github.com/s-leger/images/blob/master/setup_button.png)  
  
### Activate archipack addon  
![Setup 3](https://github.com/s-leger/images/blob/master/setup_activate.png)  

### Download and setup default material library  
[Setup material library](/s-leger/archipack/wiki/Materials)   
[Download default cycles material library sample](https://github.com/s-leger/images/raw/master/archipack_matlib.blend)  
    
### Rendering default presets thumbnails  
Thumbs where not allowed in disto to reduce size. You'll have to render them once at setup.  
![Rendering thumbs](/s-leger/images/blob/master/render_thumbs.png)  
[See detailled instructions to render thumbs](/s-leger/archipack/wiki/Archipack-Presets#rendering-thumbnails)  


## Shapely python module
***This only apply for 1.3.x unofficial version***   
While not required for other parts of archipack, parts of polygon detection (2d to 3d module) is done through shapely, witch is an external python module. So you'll have to set it up by your own.

### Important note:
Shapely functionnality is offered as is, without support nor warranty.  
Google, stackexchange and your distro forum may help you, but this project will not focus on distro specific issues because of limited manpower.


## Setup shapely under windows:

The most easiest way to install shapely Python Binding is to use the packages available here:  
* [shapely](http://www.lfd.uci.edu/~gohlke/pythonlibs/#shapely)

> ### IMPORTANT
> Shapely version itself is not important as long it is >= than 1.5.17, but the **cp35-cp35m** is an absolute requirement in order to work with python 3.5 bundled with blender 2.78 - 2.79.  
> You must run a console as administrator (right click + run as admin)  

You need pip to install *.whl package files. The Python installation bundle with Blender do not include pip but include distutils. 

So it's possible to install pip with a standard console:  
`blender_install_folder\2.7x\python\bin\python.exe -m ensurepip`
> where blender_install_folder\2.7x is the location of blender on your computer. Assuming you run a windows 7/10 x64 it should be "C:\Program Files\Blender Foundation\Blender\2.79" for blender 2.79"

And then install the wheel (where xxx is the location of the file on your disk drive):  
`blender_install_folder\2.7x\python\bin\python.exe -m pip install xxx/Shapely-1.5.17-cp35-cp35m-win_amd64.whl`

To test the installation open Blender Python console and type:

`from shapely import geometry`


## Setup shapely under ubuntu 
(tested under 16.10)

### Find python Blender does use on your system
Blender 2.77-2.78-2.79 may use either the python 3.5 built on the system or bundled one shipped with blender.  
In order to find the right python path:  

- in blender open a python console and type:
```
import sys
sys.path

```

- Blender report many path it does use.

```
['/opt/blender/2.78/scripts/addons_contrib', 
'/opt/blender/2.78/scripts/addons', 
'/opt/blender/2.78/scripts/startup', 
'/opt/blender/2.78/scripts/modules', 
'/opt/blender/2.78/python/lib/python35.zip',  
'/opt/blender/2.78/python/lib/python3.5', 
'/opt/blender/2.78/python/lib/python3.5/plat-linux',  
... ]
```

- Find the one ending with /python3.5 in the list
  
in the sample blender use a bundled version and it is:   
```/opt/blender/2.78/python/lib/python3.5```


### Setup pip and other deps

- this article may help you to setup pip:  
[Setup pip with blender  bundled python](https://blender.stackexchange.com/questions/56011/how-to-use-pip-with-blenders-bundled-python)

- ensure you have pip for python 3.x   
```sudo apt-get install python3-pip```  
- ensure libgeos is available  
```sudo apt-get install libgeos-c1v5 libgeos-dev```  

### Setup shapely
  
```sudo the_path_to_python_blender_does_report -m pip install shapely```


### Test installation  
- open Blender Python console and type  
```from shapely import geometry```
if setup was successfull should not report any error.
