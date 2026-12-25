---
name: blender-scene-builder
description: Builds organized Blender scenes with Python on Blender 4.2 LTS through 5.x, including collections, instanced props, cameras and lighting. Use whenever the user asks to create, block out, populate, scatter, arrange or light a scene, set up a turntable stage or product shot, or place a camera, even if they do not mention Python.
---

# Blender scene builder

## Execution rules

1. **Plan briefly.** List the objects, approximate sizes in meters, camera view and lighting mood. Ask one question only if the subject is unknown.
2. **Inspect an existing file first.** List its objects, collections, camera and unit scale. Add to it without moving or deleting what is there.
3. **Own your output.** Put everything new in one named collection and tag it, so a rerun replaces only what the script made.
4. **Work at real scale.** 1 Blender unit is 1 m at default settings. A door is about 2 m tall.
5. **Instance repeated props.** Copies made with `obj.copy()` share one mesh, which saves memory.
6. **Make randomness repeatable** with `random.Random(seed)`.
7. **Ground objects.** Put origins at the base so that `z = 0` sits on the floor.
8. **Frame and light last**, then verify with a small preview render.

## API pitfalls

| Pitfall | Fix |
|---|---|
| New data-block is invisible | Link it to a collection with `collection.objects.link(obj)` |
| `bpy.ops.mesh.primitive_*` depends on context and renames duplicates | Build with `bmesh` and `bpy.data` |
| `matrix_world` is stale after moving an object | Call `bpy.context.view_layer.update()` before reading it |
| Camera looks the wrong way | Cameras look along local `-Z`; use `aim()` |
| Render fails with no camera | Set `scene.camera` |
| Lights look far too weak or strong | Point, spot and area `energy` is in watts; sun `energy` is W/m² |
| Editing one copy’s mesh changes all copies | Intended for instances; use `obj.data = obj.data.copy()` for a unique one |

## Helpers

```python
import math
import random

import bmesh
import bpy
from mathutils import Vector

TAG = "scene_builder"


def fresh_collection(name):
    """Create the collection, or empty it of objects this skill made."""
    scene = bpy.context.scene
    coll = bpy.data.collections.get(name)
    if coll is None:
        coll = bpy.data.collections.new(name)
    if coll.name not in scene.collection.children:
        scene.collection.children.link(coll)
    for obj in list(coll.objects):
        if obj.get(TAG):
            data = obj.data
            bpy.data.objects.remove(obj)
            if data is not None and data.users == 0:
                bpy.data.batch_remove([data])
    return coll


def add_object(coll, name, data, location=(0, 0, 0)):
    obj = bpy.data.objects.new(name, data)
    obj.location = location
    obj[TAG] = True
    coll.objects.link(obj)
    return obj


def material(name, rgb, roughness=0.7):
    mat = bpy.data.materials.get(name) or bpy.data.materials.new(name)
    if mat.node_tree is None:
        mat.use_nodes = True
    bsdf = next(n for n in mat.node_tree.nodes if n.type == "BSDF_PRINCIPLED")
    bsdf.inputs["Base Color"].default_value = (*rgb, 1.0)
    bsdf.inputs["Roughness"].default_value = roughness
    return mat


def cone_mesh(name, radius, height, mat, segments=8, top_radius=0.0):
    """Cone or tapered cylinder with its base at z = 0."""
    mesh = bpy.data.meshes.new(name)
    bm = bmesh.new()
    bmesh.ops.create_cone(bm, cap_ends=True, segments=segments,
                          radius1=radius, radius2=top_radius, depth=height)
    bmesh.ops.translate(bm, verts=bm.verts, vec=(0, 0, height / 2))
    bm.to_mesh(mesh)
    bm.free()
    mesh.materials.append(mat)
    return mesh


def aim(obj, target):
    direction = Vector(target) - obj.location
    obj.rotation_euler = direction.to_track_quat("-Z", "Y").to_euler()


def add_camera(coll, location, target, lens=50):
    cam = bpy.data.cameras.new("Camera")
    cam.lens = lens
    obj = add_object(coll, "Camera", cam, location)
    aim(obj, target)
    bpy.context.scene.camera = obj
    return obj


def three_point(coll, target, distance=8.0, key_watts=1000.0):
    """Key, fill and rim area lights, for a camera on the -Y side."""
    target = Vector(target)
    setups = (("Key", (-0.6, -0.6, 0.6), 1.0),
              ("Fill", (0.8, -0.5, 0.25), 0.3),
              ("Rim", (0.3, 0.8, 0.6), 0.8))
    for name, direction, ratio in setups:
        light = bpy.data.lights.new(name, "AREA")
        light.energy = key_watts * ratio
        light.size = distance / 4
        position = target + Vector(direction).normalized() * distance
        aim(add_object(coll, name, light, position), target)


def set_background(rgb, strength=1.0):
    """Flat world color. Edits the scene's world, so ask before replacing one."""
    scene = bpy.context.scene
    if scene.world is None:
        scene.world = bpy.data.worlds.new("World")
    world = scene.world
    if world.node_tree is None:
        world.use_nodes = True
    node = next(n for n in world.node_tree.nodes if n.type == "BACKGROUND")
    node.inputs["Color"].default_value = (*rgb, 1.0)
    node.inputs["Strength"].default_value = strength
```

Light power falls off with distance. When you scale `distance` by `k`, scale `key_watts` by about `k * k`.

## Example: low-poly clearing

Append this to the helpers.

```python
coll = fresh_collection("Clearing")
rng = random.Random(7)

ground = cone_mesh("Ground", 12, 0.1, material("Grass", (0.08, 0.22, 0.04)),
                   segments=48, top_radius=12)
add_object(coll, "Ground", ground, (0, 0, -0.1))

trunk = cone_mesh("Trunk", 0.2, 1.0, material("Bark", (0.12, 0.05, 0.02)),
                  top_radius=0.15)
crown = cone_mesh("Crown", 1.0, 2.4, material("Leaves", (0.02, 0.12, 0.05)))

for i in range(36):
    angle = math.tau * i / 36 + rng.uniform(-0.05, 0.05)
    if abs(angle - math.pi * 1.5) < 0.9:
        continue  # keep the camera's side open
    radius = rng.uniform(6, 10)
    x, y = radius * math.cos(angle), radius * math.sin(angle)
    size = rng.uniform(0.7, 1.3)
    for part, mesh, z in (("Trunk", trunk, 0.0), ("Crown", crown, 0.8)):
        obj = add_object(coll, f"{part}.{i:02}", mesh, (x, y, z * size))
        obj.scale = (size, size, size)

add_camera(coll, (0, -19, 8), (0, 0, 1), lens=40)
three_point(coll, (0, 0, 1), distance=14, key_watts=4000)
set_background((0.35, 0.55, 0.85), strength=0.6)
```

## Verify

Add a preview render, then run `blender --background --python-exit-code 1 --python script.py`.

```python
scene = bpy.context.scene
scene.render.engine = "CYCLES"
scene.cycles.samples = 24
scene.render.resolution_x, scene.render.resolution_y = 640, 360
scene.render.filepath = "//preview.png" if bpy.data.filepath else "/tmp/preview.png"
bpy.ops.render.render(write_still=True)
```

On Windows, replace `/tmp/preview.png` with a path that exists. Open the image and check framing, floating or intersecting objects, and exposure. A script started without a `.blend` also contains Blender’s default cube, camera and light; add `--factory-startup` and delete them only in such a new scene.

## Example prompts

- “Build a low-poly forest clearing with a camera and three-point lighting.”
- “Set up a clean product stage around the selected object.”
- “Scatter 200 rocks on this ground plane using instances, without touching anything else.”
- “Block out a 4 × 5 m bedroom at real scale.”
