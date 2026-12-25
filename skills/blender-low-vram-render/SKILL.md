name: blender-low-vram-render
description: Configures Blender 4.2 LTS through 5.x for fast, crash-free rendering on low-VRAM GPUs (2GB–4GB) and headless command-line pipelines. Use whenever the user hits CUDA or OptiX out-of-memory errors, wants faster Cycles or EEVEE renders, needs background CLI batch rendering, or wants to stitch rendered frames into an MP4.


Blender low-VRAM render


Execution rules

1. Auto-detect GPU backend safely: Enable OPTIX on NVIDIA RTX cards and fall back cleanly to CUDA (for older GTX cards) or CPU without crashing if a device type is unavailable.
2. Cap Cycles memory usage for 3GB–4GB GPUs: Enable adaptive sampling, lower max bounces (max_bounces = 4, diffuse_bounces = 2, glossy_bounces = 2), enable use_denoising = True, and set cycles.texture_limit = '1024' or '2048' to prevent VRAM spikes.
3. Use the right EEVEE identifier per version: Blender 4.2 introduced BLENDER_EEVEE_NEXT and removed legacy BLENDER_EEVEE; Blender 5.0+ renamed it back to BLENDER_EEVEE. Check bpy.app.version before setting scene.render.engine.
4. Render image sequences instead of direct video: Output frames as PNG (or OPEN_EXR) to a dedicated folder first so a crash or power cut never corrupts a long render, then assemble frames into MP4 using FFmpeg.
5. Disable persistent data on tight VRAM: Keep scene.render.use_persistent_data = False when rendering heavy multi-shot scenes on 3GB–4GB cards so old scene textures flush between frames.
6. Provide a headless CLI command: Always include the exact blender -b scene.blend -P render_setup.py -a terminal command so the user can render without UI viewport VRAM overhead.

API pitfalls


Pitfall	Fix	Applies
TypeError: enum "BLENDER_EEVEE" not found
	Use 'BLENDER_EEVEE_NEXT' on Blender 4.2–4.5 and 'BLENDER_EEVEE' on Blender 5.0+	Blender 4.2 vs 5.0+
CUDA_ERROR_OUT_OF_MEMORY during Cycles startup
	Set scene.cycles.texture_limit = '1024', disable use_persistent_data, and close viewport Shading preview before rendering	Blender 4.2 – 5.x
Denoiser fails on older non-RTX NVIDIA GPUs
	Set scene.cycles.denoiser = 'OPENIMAGEDENOISE' instead of 'OPTIX' when running on GTX-series cards	Blender 4.2 – 5.x
Headless render ignores GPU settings
	Explicitly loop through prefs.addons['cycles'].preferences.get_devices() and set device.use = True inside the script	Blender 4.2 – 5.x

API pitfallsExport to Sheets

Example prompt

"Configure my scene to render 240 frames at 1080p in Cycles on a 3GB NVIDIA GTX GPU without running out of memory, outputting a PNG sequence ready for FFmpeg."