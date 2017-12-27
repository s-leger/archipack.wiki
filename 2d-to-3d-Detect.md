## 2d to 3d Detect
This set of tools does compute all intersections of a set of curves and detect polygons.  
Once detected you may choose between 3 select tools to select lines/polygons and create objects from selection. You are able to change your select tool at any time, detected data remains valid until you reselect another set of curves and repress "Detect".  

### Typical (generic) workflow
1. Select one or more curves
1. Expand "Detect" options, choose extend limit and extend all segs when apply (see Polygonize)
1. press "Detect", wait till done ( ~ 1k segment/sec)
1. press "Polygons / Lines / Points" to start a select tool
1. Select one or many lines, using click and drag to select into an area.
1. Use keyboard to generate your objects (see on-screen options)
1. Repeat 5 and 6 according your needs, then Right click or press esc to exit

### Architectural workflow
1. Clean up, Detect and possibly use "Points" to fill missing parts
1. select curves, and Detect 
1. Use "Polygons" to create openings objects (windows and doors)
1. Use "Polygons" to create walls / slabs.. 
1. Use "Lines" to output guide lines for fences

## Select tools

#### (shortcut) Common select actions
* (a) Select all / none
* (i) Select inverse
* (b) Select biggest than current (apply only on polygons)
* (s) Save current selection
* (l) Load saved selection
* (shift) Unselect on click or click & drag to unselect in area
* (ctrl) Select when area fully contains polygon (Deselect when shift is pressed)


### Select Polygons
This tool allow to select areas and build objects from selection.

#### (shortcut) Select Polygons actions
* (o) Selection as closed curves
* (u) Union of selection boundary as closed curves
* (f) 2d Surface using union of boundarys
* (e) 3d Wall using union of boundarys
* (w) Window over selection
* (d) Door over selection
* (r) Best fit rectangle of selection as closed curve

### Select Lines
This tool allow to select lines and build curves from selection.

#### (shortcut) Select Lines actions
* (u) Union of selected lines as curve
* (f) selected lines as curve

### Select Points
This tool allow to select points and build curves from selection.
Intended to fill missing parts of walls, eg when the wall is cut on openings like with doors.

#### (shortcut) Select Points actions
* (alt + f) best fit rectangle around selected points as curve
* (f) line as seen on screen as curve