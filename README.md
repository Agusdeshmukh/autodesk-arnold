<h1 align="center">Autodesk Arnold - Production Path Tracing Renderer on Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Stable-4c9a2a?style=flat" alt="Status Stable">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-1f6feb?style=flat&logo=windows&logoColor=white" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-7c3aed?style=flat" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-44cc11?style=flat" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Release-2026-44cc11?style=flat" alt="Release 2026"></p>

<p align="center"><i>Autodesk Arnold - path tracing renderer, adaptive sampling, standalone rendering, VFX rendering</i></p>

<p align="center"><img src="./assets/cover.png" alt="Autodesk Arnold on Windows, reference page banner" width="100%"></p>
​
<h2 align="center">🚀 Click to Install</h2>

<p align="center">
  <a href="https://agusdeshmukh.github.io/autodesk-arnold/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## About Autodesk Arnold

Autodesk Arnold is a production renderer from Autodesk used for 3D animation and VFX work. It provides path tracing and adaptive sampling across major DCC integrations, plus a standalone command-line renderer for batch jobs on Windows.

## Requirements

| Spec | Minimum | Recommended |
|---|---|---|
| OS | Windows 10 64-bit (21H2) | Windows 11 64-bit |
| CPU | 4-core x86-64 with SSE4.1 | 16-core or higher |
| RAM | 8 GB | 32 GB or more |
| GPU | Not required for CPU rendering | NVIDIA GPU with OptiX for GPU rendering |
| Storage | 2 GB free for install | SSD with extra space for caches and EXR output |
| Plug-in host | One supported DCC (Maya, 3ds Max, Houdini, Cinema 4D) | Matching host and Arnold versions |

## Recipes

### Recipe 1: Render a still frame with adaptive sampling

Cut render time by letting Arnold skip samples in flat areas.

1. In your DCC, open the Arnold Render Setup and switch to the Sampling tab.
2. Set Camera (AA) to 4 and enable Adaptive Sampling with Max AA at 8.
3. Lower the Adaptive Threshold to around 0.05 for cleaner results.
4. Render the frame and check the noise level, then adjust the threshold.

**Gotcha:** Very low thresholds can negate the speed gain, so raise the threshold until noise is acceptable rather than chasing zero.

### Recipe 2: Render an animation from the command line with kick

Submit a frame range to the standalone renderer without opening the host.

1. Export your scene to an `.ass` file from the DCC's Arnold export menu.
2. Open Command Prompt and navigate to the Arnold `bin` folder.
3. Run `kick scene.ass -frames 1 240 -o //server/output/frame.####.exr`.
4. Confirm the EXR sequence landed in the output folder.
​
**Gotcha:** The `####` padding in the output pattern must match your compositor's expected frame numbering, and textures must use absolute paths or `kick` will fail to resolve them.

### Recipe 3: Convert a scene to ASS with the procedural

Bake a heavy DCC scene into an Arnold procedural to speed up re-renders.

1. In the DCC, add an Arnold Procedural and point it at your scene geometry.
2. Enable Export ASS in the procedural's settings.
3. Set an output path for the generated `.ass` file and render once to write it.
4. Point the procedural at the written `.ass` and re-render to confirm parity.

**Gotcha:** Shader and texture paths inside the exported ASS are resolved at render time, so missing relative paths show up only after export.

### Recipe 4: Denoise a rendered sequence

Clean up low-sample frames with the Arnold Denoiser instead of raising samples.
​
1. Render your sequence with the Noice output AOVs enabled (variance and albedo).
2. Open the Arnold Denoiser (Noice) from the Arnold bin folder or your DCC.
3. Load the EXR sequence and select the frame range.
4. Run the denoise pass and write the output to a new EXR sequence.

**Gotcha:** Noice is temporal and needs consecutive frames, so denoising a single still or a sparse range gives weaker results than the full sequence.

### Recipe 5: Set up an OSL shader on a surface

Assign a custom OSL shader without breaking the standard surface workflow.

1. Place the compiled `.oso` file in the Arnold `shaders` folder or a path listed in `ARNOLD_PLUGIN_PATH`.
2. In the DCC shader network, add an OSL node and point it at the shader.
3. Connect the OSL output into the shader slot of the standard surface or your material.
4. Render a test frame and inspect for missing parameter warnings in the log.

**Gotcha:** OSL shaders do not support hardware GPU rendering the same way as built-in shaders, so verify your render device before committing.

### Recipe 6: Diagnose a slow render with the log and stats

Find out which part of the render is eating time.

1. Enable Verbose logging in the Arnold Render Setup.
2. Set the Statistics level to Full in the Diagnostics tab.
3. Render one frame and open the log file from the render output folder.
4. Read the per-node timings and check for oversized subdivision or heavy displacement.

**Gotcha:** Full statistics add overhead and inflate log size, so switch back to a lower level once the slow node is identified.

## FAQ

### How does Arnold handle GPU rendering versus CPU rendering?

Arnold supports CPU rendering on all supported systems and GPU rendering on NVIDIA cards with OptiX. GPU rendering needs enough VRAM to hold the scene, and unsupported shaders or features fall back or fail, so test your scene on both devices.

### What is the difference between kick and the DCC-integrated renderer?

`kick` is Arnold's standalone command-line renderer that works on `.ass` files without opening the host application. The DCC integration builds and renders the scene interactively, while `kick` is used for batch, farm, and scripted jobs.

### Why do my textures render black or pink in Arnold?

Missing or unresolved texture paths are the usual cause. Check that paths are absolute or correctly mapped in the DCC, and confirm the texture file format is supported and readable by the render user account.

### Can I render a frame range across multiple machines?

Yes. Export the scene to `.ass`, split the frame range, and run `kick` on each machine with its own `-frames` argument. Shared storage for textures and output is required so every node resolves the same paths.

## Notes

Autodesk Arnold is a product of Autodesk, Inc. Autodesk, Arnold, and related marks are trademarks of Autodesk in the United States and other countries. Feature names, DCC integrations, and renderer behavior may change between releases; consult the official Arnold documentation for your installed version.

<!-- m:425d42507c -->

