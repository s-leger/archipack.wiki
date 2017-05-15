### Concept
In order to make objects manipulable, there are some requirements.

* The object mesh or scale or location (something) must update on parameter change.
* We need a place to store manipulator data (type, and openGl 3d points location, name of property we should manipulate)
* On manipulate start, draw gl feedback using 3d points location.
* When manipulate update object's manipulated data.


### Manipulator data structure

* manipulable datablock to store manipulator data.
* manipulator instance taking care of screen gl drawing, mouse and keyboard events, updating data according changes.


### Implementation

Add manipulable datablock either at object creation time, or update on mesh building.

Ensure gl Points in manipulable data do update on parameter change, either via an update function right on parameter,
or into manipulable_manipulate() callback.

When manipulation modal start, use manipulable datablock and a "setup" function to create
manipulator hanlder, holding references to base object, datablock to modify, taking care of drawing
gl handles on screen, handling mouse and keyboard inputs.

