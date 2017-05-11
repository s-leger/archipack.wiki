Welcome to the Archipack for Blender wiki!

Archipack is now part of addons-contrib so you'll find it in nightly builds of Blender and in the upcomming 2.79 release.

## Archipack video preview
[![Preview](https://img.youtube.com/vi/OdXweTrZ6VY/0.jpg)](https://www.youtube.com/watch?v=OdXweTrZ6VY)

## 2d Polygons detection video preview
[![Preview](https://img.youtube.com/vi/ZGOf5TPecBQ/0.jpg)](https://www.youtube.com/watch?v=ZGOf5TPecBQ)

[![Preview](https://img.youtube.com/vi/m_QPmuff5Vs/0.jpg)](https://www.youtube.com/watch?v=m_QPmuff5Vs)

## Archipack objects

Find available set of objects under tools>Create>Archipack (under regular primitives) 
Automatic boolean is under tools>tools>Archipack



## 2d Polygons detection

### What does it do ?

Detect polygons from unordered splines (spaghettis) like in architectural 2d drawings within a single click.
Fix precision issues filling small gaps between lines encountred when importing. 
Once detected, you are able to pick polygons with a select tool and extract curves from your selection.

### Why ?

Cleaning dxf files or redrawing walls in worst cases is often a painfull task. This script does automagically fix most issues encountred in imported cad drawings, eg: not well formed lines, and allow you to simply select needed polygons to get a clean curve of polygons boundarys.

### How does it do ?

Under the hood, i do write from scratch the cleaning code and intersection detection to handle precision and optimization issuees occuring on medium data sets using a spacial tree (adapted pyqtree). Polygonization is only a wrapper arround shapely as it is realy powerfull and quick.


## Report errors and general feedback:

[Blender artist forum tread](https://blenderartists.org/forum/showthread.php?417856-Addon-Archipack)

Should you find an error or want to report success/issues ? [Issues Tracker](https://github.com/s-leger/blenderPolygons/issues)