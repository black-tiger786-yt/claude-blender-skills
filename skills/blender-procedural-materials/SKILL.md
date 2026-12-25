---
name: blender-procedural-materials
description: Creates and fixes procedural Blender materials with Python on Blender 4.2 LTS through 5.x, such as painted or worn metal, wood, stone, plastic and glass, and bakes them to textures. Use whenever the user asks for a material, shader, texture look, weathering, roughness or bump variation, wants to avoid image textures to save memory, or needs materials to survive glTF or FBX export.
---

# Blender procedural materials

## Execution rules

1. **Confirm the target:** render engine, object scale, and whether the material must be exported.
2. **Start from Principled BSDF** and add only the nodes the look needs.
3. **Use Object coordinates** so no UV map is required. Ask the user to apply object scale, or account for it, when patterns look stretched.
4. **Do not overwrite materials.** Create a new one unless asked to edit. Assigning to `obj.data` affects every object that shares that data.
5. **Keep real-world values:** `Metallic` is normally 0 or 1; use `Roughness` for variation.
6. **Bake before export.** glTF and FBX exporters do not carry procedural node graphs across.
7. **Verify with a render** and look at it.

## API pitfalls

| Pitfall | Fix | Applies to |
|---|---|---|
| `outputs["Fac"]` raises `KeyError` | Use `outputs[0]`; the name is `Factor` in 5.x | 5.0+ |
| `ShaderNodeTexMusgrave` is undefined | Use `ShaderNodeTexNoise` | 4.1+ |
| `ShaderNodeMix` has several sockets named `A`, `B` | Use `mix_color()`, which picks sockets by identifier | 4.x, 5.x |
| Finding nodes by display name fails | Keep the reference from `nodes.new()`, or match `node.type` | all |
| `material.blend_method` for transparency | `material.surface_render_method` | 4.2+ |
| Glass is opaque or flat in EEVEE | Enable `scene.eevee.use_raytracing` and `material.use_raytrace_refraction` | 4.2+ |

## Helpers

```python
import bpy


def new_material(name):
    """New material with an empty tree apart from Principled and Output."""
    mat = bpy.data.materials.new(name)
    if mat.node_tree is None:
        mat.use_nodes = True
    nodes = mat.node_tree.nodes
    bsdf = next(n for n in nodes if n.type == "BSDF_PRINCIPLED")
    return mat, mat.node_tree, bsdf


def noise(tree, scale, detail=4.0):
    coords = tree.nodes.new("ShaderNodeTexCoord")
    node = tree.nodes.new("ShaderNodeTexNoise")
    node.inputs["Scale"].default_value = scale
    node.inputs["Detail"].default_value = detail
    tree.links.new(coords.outputs["Object"], node.inputs["Vector"])
    return node.outputs[0]


def remap(tree, source, from_min, from_max, to_min=0.0, to_max=1.0):
    node = tree.nodes.new("ShaderNodeMapRange")
    for name, value in (("From Min", from_min), ("From Max", from_max),
                        ("To Min", to_min), ("To Max", to_max)):
        node.inputs[name].default_value = value
    tree.links.new(source, node.inputs["Value"])
    return node.outputs["Result"]


def mix_color(tree, factor, color_a, color_b):
    node = tree.nodes.new("ShaderNodeMix")
    node.data_type = "RGBA"
    sockets = {s.identifier: s for s in node.inputs}
    sockets["A_Color"].default_value = (*color_a, 1.0)
    sockets["B_Color"].default_value = (*color_b, 1.0)
    tree.links.new(factor, sockets["Factor_Float"])
    return next(s for s in node.outputs if s.identifier == "Result_Color")


def bump(tree, bsdf, height, strength=0.3, distance=0.02):
    node = tree.nodes.new("ShaderNodeBump")
    node.inputs["Strength"].default_value = strength
    node.inputs["Distance"].default_value = distance
    tree.links.new(height, node.inputs["Height"])
    tree.links.new(node.outputs["Normal"], bsdf.inputs["Normal"])
```

## Recipes

```python
def worn_paint(paint=(0.02, 0.18, 0.35), wear=0.5):
    """Paint chipped to bare metal. A higher wear value shows more metal."""
    mat, tree, bsdf = new_material("Worn Paint")
    edge = 0.66 - 0.2 * wear
    chips = remap(tree, noise(tree, 4.0, 8.0), edge, edge + 0.02)
    color = mix_color(tree, chips, paint, (0.55, 0.52, 0.48))
    tree.links.new(color, bsdf.inputs["Base Color"])
    tree.links.new(chips, bsdf.inputs["Metallic"])
    tree.links.new(remap(tree, chips, 0, 1, 0.45, 0.28),
                   bsdf.inputs["Roughness"])
    bump(tree, bsdf, remap(tree, chips, 0, 1, 1, 0), strength=0.5)
    return mat


def wood(light=(0.35, 0.16, 0.05), dark=(0.09, 0.035, 0.012)):
    mat, tree, bsdf = new_material("Wood")
    coords = tree.nodes.new("ShaderNodeTexCoord")
    wave = tree.nodes.new("ShaderNodeTexWave")
    wave.wave_type = "RINGS"
    wave.rings_direction = "Z"
    wave.inputs["Scale"].default_value = 2.5
    wave.inputs["Distortion"].default_value = 4.0
    tree.links.new(coords.outputs["Object"], wave.inputs["Vector"])
    color = mix_color(tree, wave.outputs[1], dark, light)
    tree.links.new(color, bsdf.inputs["Base Color"])
    bsdf.inputs["Roughness"].default_value = 0.5
    return mat


def stone(base=(0.22, 0.2, 0.18)):
    mat, tree, bsdf = new_material("Stone")
    grain = noise(tree, 6.0, 8.0)
    dark = tuple(c * 0.4 for c in base)
    color = mix_color(tree, remap(tree, grain, 0.35, 0.65), dark, base)
    tree.links.new(color, bsdf.inputs["Base Color"])
    bsdf.inputs["Roughness"].default_value = 0.85
    bump(tree, bsdf, grain, strength=0.8, distance=0.1)
    return mat
```

Assign with:

```python
obj.data.materials.clear()  # only when replacing all slots was requested
obj.data.materials.append(worn_paint())
```

## Baking for export

This bakes base color only. The object needs a non-overlapping UV map. Roughness, metallic and normal maps each need their own bake and image.

```python
def bake_base_color(obj, path, size=1024):
    """Bake with Cycles. Each material on the object gets a target node."""
    scene = bpy.context.scene
    old_engine = scene.render.engine
    scene.render.engine = "CYCLES"
    image = bpy.data.images.new(f"{obj.name}_basecolor", size, size)
    targets = []
    for slot in obj.material_slots:
        nodes = slot.material.node_tree.nodes
        node = nodes.new("ShaderNodeTexImage")
        node.image = image
        nodes.active = node
        targets.append((nodes, node))
    for other in bpy.context.view_layer.objects:
        other.select_set(other == obj)
    bpy.context.view_layer.objects.active = obj

    # A metal has no diffuse color, so bake with Metallic forced to 0.
    restore = []
    for slot in obj.material_slots:
        tree = slot.material.node_tree
        for bsdf in [n for n in tree.nodes if n.type == "BSDF_PRINCIPLED"]:
            socket = bsdf.inputs["Metallic"]
            source = socket.links[0].from_socket if socket.links else None
            restore.append((tree, socket, source, socket.default_value))
            if source:
                tree.links.remove(socket.links[0])
            socket.default_value = 0.0
    try:
        bpy.ops.object.bake(type="DIFFUSE", pass_filter={"COLOR"}, margin=8)
        image.filepath_raw = path
        image.file_format = "PNG"
        image.save()
    finally:
        for tree, socket, source, value in restore:
            socket.default_value = value
            if source:
                tree.links.new(source, socket)
        for nodes, node in targets:
            nodes.remove(node)
        scene.render.engine = old_engine
    return image
```

Connect the baked image to `Base Color` in a copy of the material before exporting.

## Verify

Run with `blender --background scene.blend --python-exit-code 1 --python script.py`, render a preview, and check pattern scale, stretching and contrast. After baking, open the PNG and confirm it is not black or blank.

## Example prompts

- “Make a worn painted-metal material using only procedural nodes.”
- “Give this table a dark wood material without UV unwrapping.”
- “My material script fails with `KeyError: 'Fac'` on Blender 5.”
- “Bake the rock’s procedural color so it shows up in my glTF export.”
