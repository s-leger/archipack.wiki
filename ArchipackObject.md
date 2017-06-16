## Concept

ArchipackObject provide functions to support "copy to selected" and easy access to datablock.

* filter(o) : return boolean, ensure object contains your datablock eg : archipack_window.filter(o) may use it in poll
* datablock(o) : return datablock or None, ensure object contains your datablock eg : d = archipack_window.datablock(o) 
* find_in_selection(context) : store context and find current instance in selection. return active, selected, object

## Implementation
* Your base PropertyGroup **MUST** inherits from ArchipackObject  
* Your base PropertyGroup **MUST** use archipack_ prefix and you **MUST** use the same name for bpy.types.Mesh.property

Base object PropertyGroup and registration
```python
class archipack_door(ArchipackObject, Manipulable, PropertyGroup):
    def update(self, context):
        ...

# module register:
def register():
   bpy.utils.register_class(archipack_door)
   Mesh.archipack_door = CollectionProperty(type=archipack_door)

```

Sample for Panels 
```python

    @classmethod
    def poll(cls, context):
        return archipack_door.filter(context.active_object)

    def draw(self, context):
        o = context.active_object
        if not archipack_door.filter(o):
            return
        layout = self.layout
        layout.operator('archipack.door_manipulate', icon='HAND')
        props = archipack_door.datablock(o)

```

Sample of manipulate Operator
```python
class ARCHIPACK_OT_door_manipulate(Operator):
    bl_idname = "archipack.door_manipulate"
    bl_label = "Manipulate"
    bl_description = "Manipulate"
    bl_options = {'REGISTER', 'UNDO'}

    @classmethod
    def poll(self, context):
        return archipack_door.filter(context.active_object)

    def invoke(self, context, event):
        d = archipack_door.datablock(context.active_object)
        d.manipulable_invoke(context)
        return {'FINISHED'}

```

Sample of PropertyGroup update()
```python
     def update(self, context):
        
        active, selected, o = self.find_in_selection(context)
        
        if o is None:
            return

        # update object's mesh (see bmesh_utils as reference)
        bmed.buildmesh(context, o, self.verts, self.faces)
        
        # restore context
        active.select = True
        context.scene.objects.active = active

```
