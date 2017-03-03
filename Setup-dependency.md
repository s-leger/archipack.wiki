## Setup shapely and rtree under windows:

The most easiest way to install shapely and rtree Python Binding is to use the packages available here:  
* [rtree](http://www.lfd.uci.edu/~gohlke/pythonlibs/#rtree)
* [shapely](http://www.lfd.uci.edu/~gohlke/pythonlibs/#shapely)

Choose the one that match the version of Python bundle with Blender eg: cp35-cp35m versions for blender 2.78.  
You need pip to install *.whl package files. The Python installation bundle with Blender do not include pip but include distutils. 

So it's possible to install pip with a standard console:  
`blender_install_folder\2.7x\python\bin\python.exe -m ensurepip`

And then install the wheel:  
`blender_install_folder\2.7x\python\bin\python.exe -m pip install xxx-cp35-cm35m-win_amd64.whl`

To test the install open Blender Python console and type:

`from shapely import geometry`  
`from rtree import index`
