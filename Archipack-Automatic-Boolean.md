## User manual

Using "draw Window or draw Door" automatically create holes for you.


Find Archipack Automatic boolean on the left part of 3d view, under tools>tools>Archipack  
Slap your windows and doors over your walls, select the wall, then press AtutomaticBoolean.  

AutoBoolean look for holes in wall bounding box, so avoid overlapping walls !  

### Mode:
There are 3 modes 
* Hybrid should be strongest one, while being interactive (moving / editing parameters of object update the holes according)
* Interactive is the less strong mode
* Robust mode does attach all holes into one object and make a single boolean. Holes are then no more interactive.

### Solver mode:

* "BMESH" by default, as it is fast and working for most of cases.  
* On wall with many holes or overlapping holes, using "CARVE" in solver mode may help with failing booleans.

