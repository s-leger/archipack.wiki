Welcome to the Archipack for Blender wiki!

Archipack 1.2.8 is now part of addons so you'll find it in nightly builds of Blender and in the upcomming 2.79 release.
You may also setup and use this addon in Blender 2.78x 

Archipack does use bgl api, and this api is ment to be rewritten for **blender 2.8**, so some features are dropped and this **addon does not work at all until then with 2.8 series**.

## Archipack video preview
[![Preview](https://img.youtube.com/vi/61a-ZaQzeVI/0.jpg)](https://www.youtube.com/watch?v=61a-ZaQzeVI)

## Official / Unofficial ?
Official version of this addon is released with Blender 2.79x    
In order to provide the same feature set for all users right "out of the box", 2d to 3d feature is not part of official version.  
  
Unofficial addon is the version you may download from this repository. 
It does provide and addon-updater to keep the addon in synch with lastest version from github, and 2d to 3d feature requiring shapely python module.  

### Supporting archipack dev
<form action="https://www.paypal.com/cgi-bin/webscr" method="post" target="_top">
<input type="hidden" name="cmd" value="_s-xclick">
<input type="hidden" name="encrypted" value="-----BEGIN PKCS7-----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-----END PKCS7-----
">
<input type="image" src="https://www.paypalobjects.com/en_US/GB/i/btn/btn_donateCC_LG.gif" border="0" name="submit" alt="PayPal – The safer, easier way to pay online!">
<img alt="" border="0" src="https://www.paypalobjects.com/fr_FR/i/scr/pixel.gif" width="1" height="1">
</form>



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
