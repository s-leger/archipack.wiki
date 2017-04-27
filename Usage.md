## Archipack objects

Find available set of objects under tools>Create>Archipack (under regular primitives)   
Automatic boolean is available under tools>tools>Archipack

Each object (including stair) does have a "manipulate mode" to allow on screen change of main object size. Press ALT while manipulating to snap values (angles to 1 degree, sizes to 10 cm)   
When copying window or door frame either with ALT+D or SHIFT+D, you end up with only the frame.
Simply push the refresh button to re-create child objects (door or window panels and handles)  
On linked objects youll find "unlink" button to make it independant of other instances.  
You'll also find a "delete" button to completely remove the object including childs panels, handles and holes.

### Doors

- Parametric panel allow multiple shapes and ilimited number of parts.

![doors](https://github.com/s-leger/images/blob/master/doors.png)

### Windows

- Allow up to 32 columns of windows
- Unlimited rows of windows
- Shapes including rectangle, top round, top elliptic, top with an angle, full circle
- Rail and flat window
- Each window is a separate object so you are able to open them the way you like.

![windows](https://github.com/s-leger/images/blob/master/windows.png)

### Automatic booleans

Put your windows and doors over your walls, select the wall, then press either interactive or strong.  
Interactive shoud work great, and allow the holes to follow your objects while moving or editing parameters.  
Sometimes, stacking boolean modifiers will fail, this is where strong mode becomes handly.


### Walls (beta)

- Each segment may have up to 32 height changes
- Support straight and curved walls
- Any angle between segments
- Wall manipulation will take care of moving surrounding doors and windows according your changes.

![wall](https://github.com/s-leger/images/blob/master/wall.png)

### Stairs (beta1)

- Support any number of parts
- Parts including Straight stair, Curved stair, Dual curved stair, Landing, Curved landing, and Dual curved landing, where Dual parts allow curves from 90 to 180° with 2 corners.
- Each sides of curved parts may be straight or round.
- Shapes Open, Closed and full height.
- Include presets for I stairs L stairs U stairs and O stairs and full user defined ones.
- Balluster with posts, ballusters, handrails, panels, rails
- Strings
- User defined posts and subs

User defined posts   
Use "Top", "Bottom", and "Slope" vertex groups to make the stair aware of the way you want to modify your posts.
- Slope the vertices follow handrail slope.
- Top follow handrail
- Bottom may be either over steps or linear 


![stairs](https://github.com/s-leger/images/blob/master/stairs.png)



## 2d polygons

### 1 Detection

Select one or many **curves**, choose extend value to fill gaps (ideally 1cm should be sufficient) keep it as lower as possible to prevent filling of unwanted areas.   
Use bezier resolution to set number of subdivisions of your curves on input. This tool only works with linear segments. 

Push "Detect" and wait a bit while processing.  

![detect](https://github.com/s-leger/images/blob/master/detect.png)

### 2 Selection

**Under "Polygon" ** 
* Use "Select / union / wall / best fit rectangle" to pick polygons and follow on screen instructions.  
* Use "all" to output all detected polygons.
* use "Wall" to create a wall from selected polygons. Wall detect inside and outside, setup materials ids and uvs. 
* use "Door or window" and select corners points of the window/door location on drafting, then hit "F" and press and keep left mouse pressed, orient opening side of your window/door release to create your object, you may repeat select and F.  press ESC or right click to exit create mode.

Note:   
union is a way to make boolean from splines, where you select the part you want to keep.

**Under "Lines"  **
* Use "Select / union" to pick lines and follow on screen instructions.  
* Use "all" to output all non-intersecting detected lines.  

**Under "Points"**
* Use select to pick points, select and then use F to output convex_hull (like drawn on screen) or alt+F to output a best fitted rectangle.

> This tool is intended to make it possible to fill walls gaps where there are doors and windows.
> So use it soon, fill all your gaps, reselect your walls and the curves filling the gaps, and re-detect.
> Auto boolean will recreate the right holes for doors and windows on your walls.

![select](https://github.com/s-leger/images/blob/master/selection.png)

### 3 Result
![polygons](https://github.com/s-leger/images/blob/master/polys.png)
