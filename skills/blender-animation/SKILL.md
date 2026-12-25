name: blender-animation
description: Builds and fixes keyframe animations, camera rigs, smooth interpolation, and procedural motion in Blender 4.2 LTS through 5.x using Python. Use whenever the user asks to animate objects, move cameras, add camera shake or tracking, loop motion, or fix Action and F-Curve errors across Blender 4.x and 5.x.


Blender animation


Execution rules

1. Check the frame range and FPS first: Set scene.frame_start, scene.frame_end, and scene.render.fps explicitly before inserting keyframes so timing matches the requested duration.
2. Handle Blender 4.x vs 5.0+ Action APIs safely: Blender 5.0 removed legacy action.fcurves direct access in favor of layered Actions (action.layers / channelbag). Always branch by bpy.app.version >= (5, 0, 0) when editing keyframe handles or modifiers.
3. Never leave default Bezier overshoot on mechanical or camera stops: Set keyframe interpolation (BEZIER, LINEAR, or CONSTANT) intentionally so cameras do not drift or bounce past target stops.
4. Use an Empty target for camera framing: Parent the camera or add a TRACK_TO constraint pointing at a dedicated target Empty (Track_Target) instead of animating raw Euler angles on the camera.
5. Keep procedural motion non-destructive: Use F-Curve NOISE or CYCLES modifiers for subtle handheld camera shake and continuous loops rather than baking hundreds of raw keyframes.
6. Reset to frame_start when finished: Always leave the timeline playhead at scene.frame_start after generating keyframes so the scene opens ready to preview.

API pitfalls


Pitfall	Fix	Applies
'Action' object has no attribute 'fcurves'
	Check bpy.app.version >= (5, 0, 0) and access F-Curves via the active Action slot's channelbag instead of action.fcurves directly	Blender 5.0+
Camera flips upside down during TRACK_TO
	Set track_axis = 'TRACK_NEGATIVE_Z' and up_axis = 'UP_Y' on the TRACK_TO constraint	Blender 4.2 – 5.x
Euler gimbal lock or erratic spins
	Set obj.rotation_mode = 'XYZ' explicitly (or 'QUATERNION' for complex 3D rotations) before calling keyframe_insert	Blender 4.2 – 5.x
Keyframes overwrite existing animation on the same object
	Create or assign a distinct bpy.data.actions.new(name=...) per animation pass instead of mutating a shared Action	Blender 4.2 – 5.x

API pitfallsExport to Sheets

Example prompt

"Animate a camera dolly-in over 120 frames at 30 fps toward Hero_Car, using an Empty target for smooth framing and adding subtle handheld camera shake."