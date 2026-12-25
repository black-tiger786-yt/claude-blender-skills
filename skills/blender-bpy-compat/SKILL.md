---
name: blender-bpy-compat
description: Writes and repairs Blender Python (bpy) that works on Blender 4.2 LTS through 5.x. Use whenever the user asks for a Blender script or add-on, pastes a bpy traceback, mentions upgrading to Blender 5, or hits errors involving fcurves, node_tree, BLENDER_EEVEE, geometry nodes inputs, auto smooth or operator context, even if they do not mention versions.
---

# Blender bpy compatibility

## Execution rules

1. **Find the version first.** Run `blender --version`, or ask the user. If neither is possible, write code that feature-detects and say which version you assumed.
2. **Read before editing.** For a traceback, find the failing line and match it against the pitfall table.
3. **Feature-detect** with `hasattr` or `try`. Use `bpy.app.version` only when there is nothing to detect.
4. **Prefer `bpy.data`** to `bpy.ops`. Operators depend on selection, mode and editor context.
5. **Look up objects and nodes safely.** Keep the reference returned by `new()`, since Blender may rename duplicates. Find existing shader nodes by `type`, not by display name.
6. **Protect the user’s file.** Do not delete data or save over the source `.blend` unless asked. Save to a new filename.
7. **Verify by running** (see Verify). If you cannot run Blender, say the script is untested.

## API pitfalls

| Symptom or old code | Use instead | Applies to |
|---|---|---|
| `engine = "BLENDER_EEVEE_NEXT"` or `"BLENDER_EEVEE"` raises `TypeError` | `set_eevee()` below | 4.2–4.5 use `_NEXT`; 5.0+ drops it |
| `action.fcurves` missing | `get_fcurves()` below | 5.0+ |
| `scene.node_tree` missing | `get_compositor_tree()` below | 5.0+ |
| `modifier["Socket_2"] = v` fails on Geometry Nodes | `set_gn_input()` below | 5.2+ |
| `mesh.use_auto_smooth` missing | `mesh.shade_smooth()` then `mesh.set_sharp_from_angle(angle=radians)` | 4.1+ |
| `inputs["Specular"]`, `["Emission"]`, `["Transmission"]` | `"Specular IOR Level"`, `"Emission Color"`, `"Transmission Weight"` | 4.0+ |
| `group.inputs.new(...)` | `group.interface.new_socket(name=..., in_out="INPUT", socket_type=...)` | 4.0+ |
| Passing a context dict to an operator | `with bpy.context.temp_override(...):` | 4.0+ |
| `bpy.ops.import_scene.obj` | `bpy.ops.wm.obj_import(filepath=...)` | 4.0+ |

## Helpers

Copy only the helpers the script needs.

```python
import bpy


def set_eevee(scene):
    for engine in ("BLENDER_EEVEE", "BLENDER_EEVEE_NEXT"):
        try:
            scene.render.engine = engine
            return engine
        except TypeError:
            pass
    raise RuntimeError("No EEVEE engine found")


def get_fcurves(id_block):
    """F-Curves that animate this datablock. Empty list if none."""
    ad = id_block.animation_data
    if ad is None or ad.action is None:
        return []
    if not hasattr(ad, "action_slot"):  # before slotted Actions
        return list(ad.action.fcurves)
    if ad.action_slot is None:
        return []
    curves = []
    for layer in ad.action.layers:
        for strip in layer.strips:
            bag = strip.channelbag(ad.action_slot)
            if bag:
                curves.extend(bag.fcurves)
    return curves


def set_gn_input(modifier, socket_name, value):
    """Set a Geometry Nodes modifier input by its display name."""
    for item in modifier.node_group.interface.items_tree:
        if (item.item_type == "SOCKET" and item.in_out == "INPUT"
                and item.name == socket_name):
            if hasattr(modifier, "properties"):  # 5.2+
                getattr(modifier.properties.inputs, item.identifier).value = value
            else:
                modifier[item.identifier] = value
            modifier.id_data.update_tag()
            return
    raise KeyError(f"No input named {socket_name!r}")


def get_compositor_tree(scene):
    """Return the scene's compositor tree, creating one if needed."""
    if not hasattr(scene, "compositing_node_group"):  # 4.x
        scene.use_nodes = True
        return scene.node_tree
    tree = scene.compositing_node_group
    if tree is None:
        tree = bpy.data.node_groups.new("Compositor", "CompositorNodeTree")
        tree.interface.new_socket(
            name="Image", in_out="OUTPUT", socket_type="NodeSocketColor")
        layers = tree.nodes.new("CompositorNodeRLayers")
        layers.scene = scene
        output = tree.nodes.new("NodeGroupOutput")
        tree.links.new(layers.outputs["Image"], output.inputs["Image"])
        scene.compositing_node_group = tree
    return tree
```

### Version notes

- A new 4.x compositor tree ends in `CompositorNodeComposite`. In 5.x it ends in `NodeGroupOutput`.
- Blender 5.3 adds `scene.compositor_effects` and warns that `scene.compositing_node_group` is due for removal in 6.0. The helper still uses the latter.
- Blender 5.x warns that `Material.use_nodes` is due for removal in 6.0. Set it only if `material.node_tree` is `None`.

## Verify

```bash
blender --background scene.blend --python-exit-code 1 --python script.py
```

Omit `scene.blend` for a script that builds from nothing. Then check:

1. The exit code is 0.
2. The output contains no traceback.
3. The script prints or asserts the result it was meant to produce, such as object names or keyframe counts.

Report the Blender version you ran. A pass on one version does not prove another.

## Example prompts

- “This script fails with `'Action' object has no attribute 'fcurves'`. Fix it and keep 4.5 support.”
- “Port my 4.2 render script to Blender 5.”
- “Write an add-on operator that smooths selected meshes by angle, on 4.2 and 5.x.”
- “Why can’t I set my Geometry Nodes modifier input from Python anymore?”
