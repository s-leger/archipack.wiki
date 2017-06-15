### Concept
In order to make objects manipulable, there are some requirements.

* The object mesh or scale or location (something) must update on parameter change.
* We need a place to store manipulator data (type, and openGl 3d points location, name of property we should manipulate)
* On manipulate start, draw gl feedback using 3d points location.
* When manipulating occur, update object's manipulated data and 3d gl points location so manipulator update on screen.


### Manipulator data structure

* manipulator datablock to store manipulator data.
* Manipulator instance taking care of screen gl drawing, mouse and keyboard events, updating data according changes.

```python

class archipack_manipulator(PropertyGroup):  
    """
        A property group to add to manipulable objects
        type_key: type of manipulator
        prop1_name = the property name of object to modify
        prop2_name = another property name of object to modify (eg: angle and radius)
        p0, p1, p2 3d Vectors as base points to represent manipulators on screen
        normal Vector normal of plane on with draw manipulator
    """  
    type_key = StringProperty(default='SIZE')  

    # How 3d points are stored in manipulators ?
    # SIZE = 2 absolute positionned and a scaling vector
    # RADIUS = 1 absolute positionned (center) and 2 relatives (sides)
    # POLYGON = 2 absolute positionned and a relative vector (for rect polygons)

    pts_mode = StringProperty(default='SIZE')
    prop1_name = StringProperty()
    prop2_name = StringProperty()
    p0 = FloatVectorProperty(subtype='XYZ')
    p1 = FloatVectorProperty(subtype='XYZ')
    p2 = FloatVectorProperty(subtype='XYZ')

    # allow orientation of manipulators by default on xy plane,
    # but may be used to constrain heights on local object space

    normal = FloatVectorProperty(subtype='XYZ', default=(0, 0, 1))

    def set_pts(self, pts, normal=None):
        """
            set 3d location of gl points (in object space)
            pts: array of 3 vectors 3d
            normal: optionnal vector 3d default to Z axis
        """

```



### Implementation

Your main object parameter's holder PropertyGroup must inherit from Manipulable.
You MUST implement setup_manipulators.

```python
class your_parametric_object(Manipulable, PropertyGroup):
     ...

     # Implement setup_manipulators method
     def setup_manipulators(self):
        if len(self.manipulators) > 0:
            return
        # add a size manipulator        
        s = self.manipulators.add()
        s.type_key = 'SIZE'
        # define property name we manipulate
        s.prop1_name = "width"
        # add a counter manipulator
        s = self.manipulators.add()
        s.prop1_name = "n_parts"
        s.type_key = 'COUNTER'
        # ... 
        s = self.manipulators.add()
        s.type_key = 'SIZE'
        s.prop1_name = "z"
        # draw this one over xz plane 
        s.normal = (0, 1, 0)

     def update(self, context):
        
        active, selected, o = self.find_in_selection(context)
        if o is None or not self.auto_update:
            return
        # you MUST call setup
        self.setup_manipulators()

         .. setup manipulators gl points (see below)
```

```python
class Manipulable():
    """
        A class extending PropertyGroup to setup gl manipulators
        Beware : prevent crash calling manipulable_disable()
                 before changing manipulated data structure
    """
    manipulators = CollectionProperty(
            type=archipack_manipulator,
            description="store 3d points to draw gl manipulators"
            )

     def manipulable_invoke(self, context):
        """
            call this in operator invoke()
            May override when needed
        """
        if self.manipulate_mode:
            self.manipulable_disable(context)
            return False

        self.manip_stack = []
        self.manipulable_setup(context)
        self.manipulate_mode = True
        # dont forget to call base class _invoke
        self._manipulable_invoke(context)

     def manipulable_setup(self, context):
        """
            Implement the setup part as per parent object basis
            This is default implementation for simple objects
            with manipulators linked to base object properties
            May override when needed
        """
        self.manipulable_disable(context)
        o = context.active_object
        self.setup_manipulators()
        for m in self.manipulators:
            # m.setup create Manipulator instance
            self.manip_stack.append(m.setup(context, o, self))

    # Callbacks
    def manipulable_release(self, context):
        """
            Override with action to do on mouse release
            eg: big update
        """
        return

    def manipulable_exit(self, context):
        """
            Override with action to do when modal exit
        """
        return

    def manipulable_manipulate(self, context, event, manipulator):
        """
            Override with action to do when a handle is active (pressed and mousemove)
        """
        return
```



## Add manipulable datablocks at object creation time via create Operator.  

```python
        m = bpy.data.meshes.new("Wall")
        o = bpy.data.objects.new("Wall", m)
        
        context.scene.objects.link(o)
        
```

## Ensure gl Points in manipulable data do update on parameter change, via update function in PropertyGroup.

### self.manipulators[x].set_pts(p0, p1, p2, normal=Vector((0, 0, 1)))

#### For size type manipulators:
* p0 and p1 are start and end location of manipulator vector 3d in object local space
* p2 is a vector used to scale/direction manipulator by default use Vector((0, 1, 0))
* normal is optionnal allow to set a plane to draw manipulator default to plane xy with Vector((0, 0, 1)) 

#### For arc type manipulators:
* p0 is center vector 3d in object local space
* p1 and p2 are vector 3d arc start and arc end points relative to center
* normal is optionnal allow to set a plane to draw manipulator default to plane xy with Vector((0, 0, 1)) 

```python
def update(self, context):
    o = context.active_object
    d = o.data.archipack_wall[0]
    m = d.manipulators[0]
    m.set_pts(p0, p1, p2, normal)
    
```

### Manipulation Operator:  
in invoke method use manipulable_invoke(context, event)  

```python
class ARCHIPACK_OT_wall2_manipulate(Operator):
    bl_idname = "archipack.wall2_manipulate"
    bl_label = "Manipulate"
    bl_description = "Manipulate"
    bl_options = {'REGISTER', 'UNDO'}

    @classmethod
    def poll(self, context):
        return archipack_wall2.filter(context.active_object)

    def invoke(self, context, event):
        d = archipack_wall2.datablock(context.active_object)
        d.manipulable_invoke(context)
        return {'FINISHED'}
        
```

While not required for simple manipulations, you may override manipulable_setup() 
in your object data propertygroup to handle manipulator setup.  
Use manipulable datablock .setup(object, datablock) method to create manipulator hanlder.  
Manipulators handlers do hold references to base object, datablock to modify, take care of drawing
gl handles on screen, and handle mouse and keyboard inputs.

