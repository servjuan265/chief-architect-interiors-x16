<h1 align="center">Chief Architect Interiors X16 - Interior Design and 3D Rendering Suite on Windows 10/11</h1>

<p align="center"><i>Chief Architect Interiors X16 is a Windows desktop application for drawing floor plans, laying out kitchens and baths, and producing photorealistic 3D presentations. This page documents system requirements, configuration paths, shortcuts, command-line flags, and fixes for common issues encountered by designers, drafters, and interior trade professionals.</i></p>

<p align="center"><img src="https://img.shields.io/badge/Status-Working-4c9a2a?style=flat" alt="Status Working">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-0a65c2?style=flat&logo=windows&logoColor=white" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-6f42c1?style=flat" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-3fb950?style=flat" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Release-v1.0-0a65c2?style=flat" alt="Release v1.0"></p>

<p align="center"><img src="./assets/cover.png" alt="Chief Architect Interiors X16 on Windows, reference page banner" width="100%"></p>

<p align="center">
  <a href="https://servjuan265.github.io/chief-architect-interiors-x16/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## Table of Contents

<p align="center"><a href="#overview">Overview</a> &nbsp;|&nbsp; <a href="#requirements">Requirements</a> &nbsp;|&nbsp; <a href="#key-features">Key Features</a> &nbsp;|&nbsp; <a href="#configuration">Configuration</a> &nbsp;|&nbsp; <a href="#engine-comparison">Engine Comparison</a> &nbsp;|&nbsp; <a href="#keyboard-shortcuts">Keyboard Shortcuts</a> &nbsp;|&nbsp; <a href="#command-line-options">Command-Line Options</a> &nbsp;|&nbsp; <a href="#troubleshooting">Troubleshooting</a> &nbsp;|&nbsp; <a href="#faq">FAQ</a> &nbsp;|&nbsp; <a href="#notes">Notes</a></p>

## Overview

Chief Architect Interiors X16 bundles 2D drafting, parametric cabinetry, and physically based rendering into one Windows application. The sections below cover the specification envelope, file and registry locations, render modes, and the helper CLI that ships with the installer.

### What It Does

The application produces dimensioned 2D floor plans and elevations from wall, door, and window tools, then extrudes those plans into 3D models populated from a library of cabinets, fixtures, furniture, and lighting. Materials and light sources carry into the render engine for client-facing images and walkthroughs.

### Who It Is For

Interior designers, kitchen and bath specialists, remodel contractors, and drafting staff who need plan-to-presentation output without a separate modeling package. Plans stay editable: a cabinet swap updates elevations, schedules, and 3D views together.

### What Ships in the Build

The installer includes the Interiors X16 executable, the Chief Architect content library (cabinetry, fixtures, materials), the rendering engine components, sample plan templates, and the command-line helper used for batch plan inspection and library indexing.

## Requirements

| Spec | Minimum | Recommended |
|---|---|---|
| OS | Windows 10 (64-bit, 21H2+) | Windows 11 (64-bit, 23H2+) |
| CPU | 4-core x64, 2.4 GHz | 8-core x64, 3.5 GHz+ |
| RAM | 8 GB | 16 GB or 32 GB for large plans |
| GPU / Display | DirectX 11 GPU, 1920x1080 | DirectX 12 GPU with 4 GB VRAM, 2560x1440 |
| Storage | 10 GB free (SSD) | 40 GB free SSD for library and render cache |
| Plan Size | Single-floor plans under 5,000 sq ft | Multi-floor plans with full cabinetry libraries |

## Key Features

* **Parametric Cabinetry**, place base, wall, and tall cabinets that snap to runs and regenerate schedules on edit.
* **Plan-to-3D Synchronization**, edits in 2D plan view propagate to 3D camera views without manual rebuild.
* **Material Library**, assign finishes and textures from the bundled catalog and override per-object.
* **Lighting Placement**, add point, spot, and area lights with intensity controls that render in the engine.
* **Ray Trace Rendering**, generate still images with configurable samples and bounce depth.
* **Walkthrough Export**, record camera paths through the 3D model to video for client review.
* **Dimensioned Elevations**, auto-generate wall elevations with cabinet and fixture callouts.
* **Material Lists**, export cabinet, fixture, and finish schedules to spreadsheet formats.

## Configuration

| Path | Purpose |
|---|---|
| `%APPDATA%\Chief Architect\Interiors X16\` | User preferences, toolbar layouts, recent files |
| `%LOCALAPPDATA%\Chief Architect\Interiors X16\Cache\` | Render cache, texture thumbnails, undo snapshots |
| `%PROGRAMDATA%\Chief Architect\Interiors X16\Libraries\` | Shared content library, cabinet catalogs, materials |
| `%APPDATA%\Chief Architect\Interiors X16\Logs\` | Application and render engine logs |
| `%USERPROFILE%\Documents\Chief Architect\Interiors X16\` | Default save location for plans and layouts |
| `%LOCALAPPDATA%\Chief Architect\Interiors X16\Config\` | Engine configuration, GPU device selection |

| Setting | Default | Notes |
|---|---|---|
| Render Engine | CPU Ray Trace | Switch to GPU engine on DirectX 12 hardware |
| Ray Trace Samples | 16 | Raise to 64+ for final client images |
| Autosave Interval | 5 minutes | Range 1 to 30 minutes; stored in preferences |
| GPU Acceleration | Off | Enable only after confirming driver support |
| Update Channel | Stable | Optional Beta channel for pre-release builds |
| Log Level | Info | Set to Debug when filing support reports |
| Content Library Sync | Manual | Auto-sync increases startup time on slow disks |

## Engine Comparison

| Engine | Render Path | Avg. 1080p Frame Time | Memory Floor | Best For |
|---|---|---|---|---|
| CPU Ray Trace | Software, multithreaded | 45 to 120 s per still | 6 GB | Final client images, maximum accuracy |
| GPU Ray Trace | DirectX 12 compute | 8 to 20 s per still | 4 GB VRAM | Fast iteration on lighting |
| Standard 3D View | Rasterized viewport | 16 to 33 ms per frame | 2 GB | Live walkthroughs and plan review |
| Line Preview | Vector, no shading | under 5 ms per frame | 1 GB | Large plans on low-end hardware |

## Keyboard Shortcuts

| Action | Shortcut |
|---|---|
| Pan the active view | Hold middle mouse button and drag |
| Zoom to fit plan | `Ctrl` + `F` |
| Toggle 2D plan / 3D camera | `Ctrl` + `Tab` |
| Open the library browser | `Ctrl` + `L` |
| Copy selected object | `Ctrl` + `C` |
| Paste object at cursor | `Ctrl` + `V` |
| Undo last edit | `Ctrl` + `Z` |
| Redo last undone edit | `Ctrl` + `Y` |
| Open Ray Trace dialog | `Ctrl` + `R` |
| Save plan | `Ctrl` + `S` |

## Command-Line Options

| Flag | Argument | Purpose |
|---|---|---|
| `--plan` | `<path.plan>` | Load a plan file on startup |
| `--library-index` | `<folder>` | Rebuild the content library index for a folder |
| `--render` | `<camera-name>` | Queue a ray trace of the named camera and exit |
| `--samples` | `<int>` | Override ray trace sample count for `--render` |
| `--engine` | `cpu` or `gpu` | Force the render engine for the session |
| `--log-level` | `info`, `debug`, `warn` | Set log verbosity for the session |
| `--safe-mode` | none | Skip GPU init and user plugins on launch |
| `--export-materials` | `<path.csv>` | Export the material and cabinet schedule |

```
InteriorsX16.exe --plan "C:\Plans\Kitchen.plan" --render Camera-01 --engine gpu --samples 32
```

| Exit Code | Meaning |
|---|---|
| `0` | Success, render or export completed |
| `1` | Invalid argument or missing file |
| `2` | Plan failed to load |
| `3` | Render engine initialization failure |
| `4` | Output write failure |

## Troubleshooting

### Ray Trace stalls at "Initializing engine"

Render begins but progress never advances past engine initialization.
1. Launch with `--safe-mode` to confirm the GPU engine is the cause.
2. Drop the render engine to CPU Ray Trace in preferences and retry.
3. Update the GPU driver to the vendor's current Studio or Game Ready release.
4. Delete `%LOCALAPPDATA%\Chief Architect\Interiors X16\Cache\` and relaunch.

### 3D view renders black or untextured

Geometry appears in the viewport but surfaces show as flat black.
1. Verify `%PROGRAMDATA%\...\Libraries\Materials\` contains the texture files.
2. Run `InteriorsX16.exe --library-index` against the library folder.
3. Check that lights in the plan are enabled and not set to zero intensity.
4. Disable GPU Acceleration to rule out texture upload failure.

### Plan file opens slowly or hangs

Large plans with full cabinetry libraries take minutes to load.
1. Move the plan to a local SSD path rather than a network share.
2. Disable Content Library Sync auto-start in preferences.
3. Purge undo snapshots from the Cache folder with the app closed.
4. Open the plan with `--log-level debug` and inspect `Logs\` for the slow stage.

### Walkthrough export drops frames

Video export stutters or frames are missing from the output.
1. Switch to Standard 3D View for recording instead of Ray Trace.
2. Close other GPU-heavy applications before recording.
3. Confirm the output drive has 20 GB or more free.
4. Lower walkthrough resolution to 1080p in export settings.

## FAQ

### Does Interiors X16 open plans created in the full Chief Architect Premier product?

Plan files share the same core format across the Chief Architect product line, and Premier plans generally open in Interiors X16. Features exclusive to Premier, such as structural framing and site tools, may be read-only or omitted on import, so verify the drawing before sending it out.

### Can cabinets or materials from my own manufacturer catalog be added?

Yes. The content library accepts additional cabinet and material catalogs placed in the `%PROGRAMDATA%\Chief Architect\Interiors X16\Libraries\` folder, then re-indexed from the Library Browser or via the `--library-index` flag. Custom materials can also be assigned per object in the plan.

### What is the difference between the CPU and GPU ray trace engines?

The CPU engine renders on the processor with higher accuracy and a slower time per frame, while the GPU engine uses DirectX 12 compute for rapid iteration. For final client images, render on CPU at high sample counts; for lighting exploration, stay on GPU.

## Notes

Chief Architect and Interiors X16 are trademarks of Chief Architect, Inc. This page documents configuration and usage details for the Windows release; screenshot, content library, and feature availability may change between builds.