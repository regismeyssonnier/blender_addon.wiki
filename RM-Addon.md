# 1. RM addon

It's an addon which simplify your life of 3d modeler. 

This addon propose some shortcut easy ti use for subdivision surface, solidify, mirror, and add only one point, which you can extrude and create a model.

This a screenshot.

![rmzaddon](https://github.com/regismeyssonnier/blender_addon/assets/67794100/e46a93cd-0fe5-4906-bdfb-996e2b64d3e5)

Follow a tutorial on Youtube , if you don't knwow how to install an addon.

# 2 . Add Point Operator functionality

This is the code of the Add Point button : 

```python
    class MyOpAddPoint(bpy.types.Operator):
    
        bl_idname='myops.add_point'
        bl_label = 'Add Point'
    
    
        def execute(self, context):
            bpy.ops.mesh.primitive_plane_add(enter_editmode=True, align='WORLD', location=(0, 0, 0), scale=(1, 1, 1))
            bpy.ops.mesh.select_mode(use_extend=False, use_expand=False, type='VERT')
            bpy.ops.mesh.select_all(action='SELECT')
            bpy.ops.mesh.merge(type='COLLAPSE')
            bpy.ops.object.editmode_toggle()


            return{'FINISHED'}
```

This code add a plane in edit mode, select all his vertex, and collapse it in one point. It's a very good shortcut.


