Welcome to the Archipack for Blender wiki!

Archipack 1.2.6 is now part of addons so you'll find it in nightly builds of Blender and in the upcomming 2.79 release.

Archipack does use bgl api, and this api is ment to be rewritten for **blender 2.8**, so some features are dropped and this **addon does not work at all until then with 2.8 series**.

### Important note
While not required for main part of archipack, 2d to 3d polygon detection is done through shapely, witch is an external python module. See [Setup shapely](/s-leger/archipack/wiki/Setup#shapely-python-module)


## Archipack video preview
[![Preview](https://img.youtube.com/vi/61a-ZaQzeVI/0.jpg)](https://www.youtube.com/watch?v=61a-ZaQzeVI)

## 2d to 3d (archipack unofficial 1.2.7+)

### What does it do ?

Detect polygons from unordered splines (spaghettis) like in architectural 2d blueprints within a single click.
Fix precision issues filling small gaps between lines encountred when importing. 
Once detected, you are able to pick polygons with a select tool and build walls, doors, windows, curves or closed polygons right from your selection.

[![Preview](https://img.youtube.com/vi/ZGOf5TPecBQ/0.jpg)](https://www.youtube.com/watch?v=ZGOf5TPecBQ)

[![Preview](https://img.youtube.com/vi/m_QPmuff5Vs/0.jpg)](https://www.youtube.com/watch?v=m_QPmuff5Vs)

### Why ?

Cleaning dxf files or redrawing walls in worst cases is often a painfull task. This script does automagically fix most issues encountred in imported cad drawings, eg: not well formed lines, and allow you to simply select needed polygons to get a clean curve of polygons boundarys.

### How does it do ?

Under the hood, i do write from scratch the cleaning code and intersection detection to handle precision and optimization issuees occuring on medium data sets using a spacial tree (adapted pyqtree). Polygonization is only a wrapper arround shapely as it is realy powerfull and quick.


## Report errors and general feedback:

[General feedback on Blender artist forum tread](https://blenderartists.org/forum/showthread.php?417856-Addon-Archipack)

Should you find an error or want to report success/issues ? [Report errors on Issues Tracker](https://github.com/s-leger/archipack/issues)
