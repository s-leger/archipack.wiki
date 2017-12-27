## Detect, select Points tool
This tool allow to select points and build curves from selection.  
Intended to fill missing parts of walls, eg when the wall is cut on openings like with doors.

### Typical workflow
1. Select one or more **curves**  
1. Expand "Detect" options, choose extend limit and extend all segs when apply (see Polygonize)  
1. press "Detect", wait till done ( ~ 1k segment/sec)  
1. press "Points" to start the select tool
1. Select one or many points, using click and drag to select into an area.
1. Use keyboard to generate your objects (see on-screen options)
1. Repeat 5 and 6 according your needs, then Right click or press esc to exit

### (shortcut) Create curve actions
* (alt + f) best fit rectangle around selected points as curve
* (f) line as seen on screen as curve

### (shortcut) Select actions
* (a) Select all / none
* (i) Select inverse
* (s) Save current selection
* (l) Load saved selection
* (shift) Unselect on click or click & drag to unselect in area
* (ctrl) Select when area fully contains polygon (Deselect when shift is pressed)
