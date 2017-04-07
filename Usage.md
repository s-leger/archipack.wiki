## Archipack objects

Find available set of objects under tools>Create>Archipack (under regular primitives) 
Automatic boolean is available under tools>tools>Archipack

### Doors

### Windows

### Walls (beta)

### Stairs (alpha)

### Automatic booleans
Put your windows and doors over your walls, select the wall, then press either interactive or strong.
Interactive shoud work great, and allow the holes to follow your objects while moving or editing parameters.
Sometimes, stacking boolean modifiers will fail, this is where strong mode becomes handly.

## 2d polygons

### 1 Detection

Select one or many curves, choose extend value to fill gaps (ideally 1cm should be sufficient) keep it as lower as possible to prevent filling of unwanted areas.   
Use bezier resolution to set number of subdivisions of your curves on input. This tool only works with linear segments. 

Push "Detect" and wait a bit while processing.  

![detect](https://github.com/s-leger/images/blob/master/detect.png)

### 2 Selection

Under "Polygon"  
* Use "Select / union / wall / best fit rectangle" to pick polygons and follow on screen instructions.  
* Use "all" to output all detected polygons.

Note:   
union is the way to make boolean from splines, where you select the part you want to keep.

Under "Lines"  
* Use "Select / union" to pick lines and follow on screen instructions.  
* Use "all" to output all non-intersecting detected lines.  

Under "Points"
* Use select to pick points, select and then use F to output convex_hull (like drawn on screen) or alt+F to output a best fitted rectangle.

![select](https://github.com/s-leger/images/blob/master/selection.png)

### 3 Result
![polygons](https://github.com/s-leger/images/blob/master/polys.png)
