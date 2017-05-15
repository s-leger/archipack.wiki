### Concept
In order to make objects manipulable, there are some requirements.

* The object mesh or scale or location (something) must update on parameter change.
* We need a place to store manipulator data (type, and openGl 3d points location, name of property we should manipulate)
* On manipulate start, draw gl feedback using 3d points location.
* When manipulating occur, update object's manipulated data and 3d gl points location so manipulator update on screen.


### Manipulator data structure

* manipulable datablock to store manipulator data.
* manipulator instance taking care of screen gl drawing, mouse and keyboard events, updating data according changes.


### Implementation

Your main object parameter's holder PropertyGroup must inherit from Manipulable.  
Add manipulable datablocks either at object creation time via create Operator, or update on mesh building.  

Ensure gl Points in manipulable data do update on parameter change, either via an update function right on parameter,
or into manipulable_manipulate() callback.  
 
When manipulation Operator modal start,  
in invoke method use manipulable_invoke(context, event)  
in modal method use manipulable_modal(context, event)  

While not required for simple manipulations, you may override manipulable_setup() 
in your object data propertygroup to handle manipulator setup.  
Use manipulable datablock .setup(object, datablock) method to create manipulator hanlder.  
Manipulators handlers do hold references to base object, datablock to modify, take care of drawing
gl handles on screen, and handle mouse and keyboard inputs.

