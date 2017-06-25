While not required for Archipack to work, if you want to use the 2d to 3d feature, you'll have to setup shapely.

Setup shapely python module (see below)   
Setup the plugin as usual

Find it under view3d -> Tools -> Polgons

### Important note:
Shapely functionnality is offered as is, without support nor warranty.  
Google, stackexchange and your distro forum may help you, but this project will not focus on distro specific issues because of limited manpower.


## Setup shapely under windows:

The most easiest way to install shapely Python Binding is to use the packages available here:  
* [shapely](http://www.lfd.uci.edu/~gohlke/pythonlibs/#shapely)

Choose the one that match the version of Python bundle with Blender eg: cp35-cp35m versions for blender 2.78.  
You need pip to install *.whl package files. The Python installation bundle with Blender do not include pip but include distutils. 

So it's possible to install pip with a standard console:  
`blender_install_folder\2.7x\python\bin\python.exe -m ensurepip`

And then install the wheel (where xxx is the location of the file on your disk drive):  
`blender_install_folder\2.7x\python\bin\python.exe -m pip install xxx/Shapely-1.5.17-cp35-cp35m-win_amd64.whl`

To test the installation open Blender Python console and type:

`from shapely import geometry`


## Setup shapely under ubuntu 

Under ubuntu (tested under 16.10) Blender 2.77-2.78 may use either the python 3.5 built on the system or bundled one shipped with blender.

Find wich python does Blender use on your system, in blender open a python console and type:
```
import sys
sys.path

```

Blender report many path it does use.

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

Find the one ending with /python3.5   
in this sample blender use a bundled version and it is:   
```/opt/blender/2.78/python/lib/python3.5```

[Setup pip with blender  bundled python](https://blender.stackexchange.com/questions/56011/how-to-use-pip-with-blenders-bundled-python)

- ensure you have pip for python 3.x   
```sudo apt-get install python3-pip```  

- setup shapely  
```sudo the_path_to_python_blender_does_report -m pip install shapely```  
- To test the installation open Blender Python console and type  
```from shapely import geometry```

