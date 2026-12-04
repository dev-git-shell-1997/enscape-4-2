<h1 align="center">Enscape 4 2 - Real-Time Architectural Rendering Plugin for Windows 10/11</h1>

<p align="center"><i>Enscape 4 2 is a real-time rendering and visualization plugin that runs inside common architectural design tools. Architects, interior designers, and visualization specialists use it to turn live models into walkable, photoreal scenes without leaving their design software.</i></p>

<p align="center"><img src="https://img.shields.io/badge/Status-Stable-3fb950?style=flat&labelColor=161b22" alt="Status Stable">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-3178c6?style=flat&logo=windows&logoColor=white&labelColor=161b22" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-6f42c1?style=flat&labelColor=161b22" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-1668b0?style=flat&labelColor=161b22" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-2026-ff8c00?style=flat&labelColor=161b22" alt="Version 2026"></p>

<p align="center"><img src="./assets/cover.png" alt="Enscape 4 2 on Windows, reference page banner" width="100%"></p>

<p align="center">
  <a href="https://dev-git-shell-1997.github.io/enscape-4-2/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## About Enscape 4 2

Enscape 4 2 is a real-time rendering plugin made by Enscape (part of Chaos) that embeds directly into architectural modeling software on Windows. Unlike standalone renderers that require exporting a model and waiting for a batch render, Enscape keeps a live viewport synchronized with the open design file, so changes to geometry, materials, and lighting appear immediately. It also differs from game-engine pipelines in that no scene setup, baking, or asset export step is needed just to see the model.

The plugin was built for the daily workflow of architects and interior designers working in tools such as Revit, SketchUp, Rhino, ArchiCAD, and Vectorworks. It reads the live project file, provides an asset library for placing furniture and vegetation, offers material editing inside the renderer, and produces panoramas, stills, and videos for client review. On a Windows machine it sits alongside the modeling host and a typical office suite, using the GPU for rendering while the CPU handles the host application.

## Requirements

| Spec | Minimum | Recommended |
|---|---|---|
| OS | Windows 10 64-bit (version 1903 or later) | Windows 11 64-bit |
| CPU | 4-core Intel or AMD processor | 8-core or higher |
| RAM | 16 GB | 32 GB or more |
| GPU | DirectX 12 capable, 4 GB VRAM | NVIDIA RTX or AMD Radeon RX with 8 GB+ VRAM |
| Storage | 20 GB free for plugin and asset cache | SSD with 50 GB free |
| Host software | One supported BIM or CAD application | Latest release of that host application |

## What It Does

* Renders the open architectural model in real time inside a synchronized viewport.
* Places furniture, vegetation, people, and lighting assets from a built-in library into the live scene.
* Edits material properties such as color, reflectivity, bump, and transparency without leaving the renderer.
* Captures one-click panoramas and exports them for browser or headset viewing.
* Produces still images and video walkthroughs directly from the live view.
* Runs a live walkthrough mode with keyboard and mouse navigation for presenting to clients.
* Synchronizes geometry, camera, and lighting changes with the host application as the model is edited.

## Why It's Useful

Anyone who has modeled a room and then waited twenty minutes for a static render knows the frustration of spotting a mistake only after the image finishes. Enscape collapses that loop: you adjust a wall or swap a material and see the result the same second. For client meetings this changes the conversation, because design options can be explored live rather than promised for the next day.

Interior designers often need to test dozens of material and furnishing combinations before committing. With the asset library and material editor open beside the live viewport, that comparison happens in minutes instead of hours. It also removes the export-and-import dance that plagues game-engine workflows, so the model stays the single source of truth.

For presentations, the panorama feature is a practical win. A single click produces a shareable 360-degree view that clients can open in a browser, which is far easier than walking them through a screen share or shipping a heavy executable. The same applies to video walkthroughs, which can be recorded without a separate animation tool.

## Getting Started

1. Download the Enscape 4 2 installer from the official site and run it on a Windows 10 or 11 machine with a DirectX 12 GPU.
2. Launch your supported host application, open a project, and confirm the Enscape toolbar or ribbon appears.
3. Open the Enscape settings panel and choose the rendering quality preset that matches your GPU, starting with Medium on a laptop.
4. Click Start Enscape to open the live viewport and use WASD plus the mouse to walk through the model.
5. Place one asset from the library and change one material color, then confirm both updates appear instantly in the viewport.
6. Click the panorama button to capture a 360 view and verify the exported file opens in a browser.

## Common Tasks

**Capture a client-ready panorama.** Open the Enscape viewport, position the camera at eye level, and press the panorama capture button on the toolbar. Choose the resolution and output folder in the capture dialog, then share the resulting file.

**Swap a material on the fly.** Select the Material Editor tab in the Enscape toolbar, click the surface in the viewport, and adjust color, roughness, or texture. Changes apply live and can be saved back to the host model.

**Furnish a room quickly.** Open the Asset Library panel, filter by category such as seating or lighting, and drag an item into the viewport at the desired location. Use the on-screen gizmo to rotate and scale the placement.

**Record a short walkthrough video.** Click the video capture button, set the frame rate and resolution, and navigate through the scene with the keyboard while recording. Stop the capture and the file is written to the chosen output folder.

## FAQ

### Does Enscape 4 2 require a separate rendering engine installed alongside it?

No. The renderer is bundled with the plugin, so installing Enscape 4 2 is the only step needed. It uses the GPU directly through DirectX 12.

### Can I use Enscape 4 2 with more than one host application on the same machine?

Yes. The installer detects supported hosts such as Revit, SketchUp, Rhino, ArchiCAD, and Vectorworks, and adds the plugin to each one it finds. You can enable or disable it per host in the installer options.

### Where are panoramas and videos saved by default?

Captures go to the folder set under Settings > Capture. The default is a subfolder inside your user Documents directory, and you can point it at any local or network path with write access.

### Does Enscape 4 2 work offline once assets are downloaded?

Yes after the first run. The asset library caches items locally, so placed furniture and materials render without a network connection. New assets require a connection to download.

## Notes

Enscape is a trademark of Chaos Software Group. Revit, SketchUp, Rhino, ArchiCAD, and Vectorworks are trademarks of their respective owners. This page is an independent informational resource and is not affiliated with or endorsed by Chaos.