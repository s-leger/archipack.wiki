## Detect, select Polygons tool
This tool allow to select areas and build objects from selection.  

### Typical workflow
1. Select one or more **curves**  
1. Expand "Detect" options, choose extend limit and extend all segs when apply (see Polygonize)  
1. press "Detect", wait till done ( ~ 1k segment/sec)  
1. press "Polygons" to start the select tool
1. Select one or many polygon, by either click on polygon or click and drag to select into an area.
1. Use keyboard to generate your objects (see on-screen options)
1. Repeat 5 and 6 according your needs, then Right click or press esc to exit
  
### Create windows / doors tools
With polygons selected, pressig either w for a window or d for a door does start a special create tool.  
Press left mouse and drag to set the desired direction of opening, release to create the object.  
Pressing w or d when running the create tool cancel the action and allow to reselect another polygon.

### (shortcut) Create object actions
* (o) Selection as closed curves
* (u) Union of selection boundary as closed curves
* (f) 2d Surface using union of boundarys
* (e) 3d Wall using union of boundarys
* (w) Window over selection
* (d) Door over selection
* (r) Best fit rectangle of selection as closed curve

### (shortcut) Select actions
* (a) Select all / none
* (i) Select inverse
* (b) Select biggest than current
* (s) Save current selection
* (l) Load saved selection
* (shift) Unselect on click or click & drag to unselect in area
* (ctrl) Select when area fully contains polygon (Deselect when shift is pressed)
