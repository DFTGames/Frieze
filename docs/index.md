---
title: Home
nav_order: 1
---

# Frieze manual

Gesso Frieze is an Unreal Engine editor plugin for trim sheets: define a trim sheet once, then map Static Mesh faces onto it inside the Unreal Editor, with no round trip to Blender or Max. You lay out named regions over a sheet texture, map faces to those regions in the viewport, and keep the mapping live when the sheet changes later.

## Who it is for

Gesso Frieze is for environment artists, level designers kitbashing modular kits, and technical artists who want trim sheets to be a native Unreal Engine asset instead of an external texturing and UV round trip. If you know trim-sheet workflows in a DCC or a paid UV add-on, the ideas will feel familiar: regions with real-world scale, straight quad runs, tiles, bevels, pipes, atlas cells and one-click reapply.

## Status

Gesso Frieze is **in development**. The first Unreal Engine version is implemented, and interactive checks on **Unreal Engine 5.9 and 5.8 on Windows 64-bit** are complete. The first release will follow after Gesso, its sister plugin for painting textures in the editor, ships. Please [report anything that goes wrong](known-limits.html#reporting-a-bug).

Gesso Frieze is made for Unreal Engine today. Versions for Unity and Godot are planned: see the [roadmap](https://github.com/orgs/DFTGames/projects/4/views/2).

## What Frieze does

- A Frieze Sheet asset with textures, resolution, world height, grid and named regions: Strip, Tile, Bevel Strip and Atlas Cell.
- A sheet editor with a zoomable canvas, grid and neighbour-edge snapping, padding halos, region warnings, JSON layout export and import, and assisted region detection from a height or normal texture.
- Mapping in a viewport editor mode: Map Strip, Map Tile, Map Bevel, Map Pipe, Map Atlas Cell and an Eyedropper, with live preview and one undo transaction per commit.
- Selection tools: click, quad loop near an edge, grow and shrink by angle, polygroup and material slot selection, edge selection and paint select.
- Fit controls: fit modes, offset, scale, rotation, flips, nudge, mirror, random offset and a live texel-density readout.
- Viewport overlays for checker, density, stretch and region colours, plus generated sheet materials and Reapply across saved mappings.

## Chapters

1. [Installing and requirements](installing.html): what you need, how Frieze is installed, and what it adds to a project.
2. [Getting started](getting-started.html): from a placed mesh and a sheet to a committed mapping and visible material.
3. [Frieze sheets and the sheet editor](sheets-and-editor.html): sheet details, regions, the canvas, layout JSON, assisted detection and generated materials.
4. [Mapping faces in Frieze mode](mapping.html): the mode, selection tools, mapping operations, fit controls, shortcuts, overflow policies and the Eyedropper.
5. [Materials and overlays](materials-and-overlays.html): generated materials, UV channels, material slots and viewport overlays.
6. [Reapply and saved mappings](reapply.html): mapping records, stale counts, Reapply, Undo, and editing shared meshes.
7. [Known limits and reporting bugs](known-limits.html): what Frieze does not do yet, and how to get help.
