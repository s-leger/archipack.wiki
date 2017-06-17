## Concept


## Required parts

* PropertyGroup to store parameters
* Panel to display parameters in T panel 
* Operator to create the object
* Operator to load presets 
* Operator to save/destroy presets
* Operator to enter manipulate mode

## PropertyGroup

Naming convention:  
use archipack_ prefix, then your meanfull class name  

* **MUST** inherit from ArchipackObject and Manipulable
* **MUST** implement update() function generating / refreshing mesh and manipulators location
* **MUST** implement setup_manipulators() function filling manipulators Collection
* **MUST** have auto_update property to disable mesh updating for bulk updates
* Properties **SHOULD** call update (use update=update in property definition) 

```python
def update(self, context):
   self.update(context)

class archipack_myobject(ArchipackObject, Manipulable, PropertyGroup):
    """ Archpack toolit sample"""
    x = FloatProperty(
            name="Width",
            default=2.0, min=0.01,
            unit='LENGTH', subtype='DISTANCE',
            update=update
            )
    y = FloatProperty(
            name="Depth",
            default=2.0, min=0.01,
            unit='LENGTH', subtype='DISTANCE',
            update=update
            )
    z = FloatProperty(
            name="Height",
            default=2.0, min=0.01,
            unit='LENGTH', subtype='DISTANCE',
            update=update
            )
    auto_update = BoolProperty(
            # Wont save auto_update state in any case
            options={'SKIP_SAVE'},
            default=True,
            update=update
            )

    def setup_manipulators(self):
        if len(self.manipulators) < 1:
            # add manipulator for x property
            s = self.manipulators.add()
            s.prop1_name = "x"
            s.type_key = 'SIZE'
            
            # add manipulator for y property
            s = self.manipulators.add()
            s.prop1_name = "y"
            s.type_key = 'SIZE'
            
            # add manipulator for z property
            s = self.manipulators.add()
            s.prop1_name = "z"
            s.type_key = 'SIZE'
            # draw this one on xz plane 
            s.normal = Vector((0, 1, 0))

    def update(self, context):

        # provide support for "copy to selected" 
        o = self.find_in_selection(context, self.auto_update)

        if o is None:
            return

        # dynamically create manipulators when needed  
        self.setup_manipulators()

        # update your mesh from parameters
        
        # 
                         
        # always restore context  
        self.restore_context()
           
```
