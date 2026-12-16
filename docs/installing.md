---
title: Installing and requirements
nav_order: 2
---

# Installing and requirements

## Requirements

- **Unreal Engine 5.9 or 5.8** on **Windows 64-bit**. Frieze is developed and tested mainly on 5.9; 5.8 is built from the same code and has the same features.
- A desktop GPU with DirectX 12. Frieze is tested in projects that use Substrate, DirectX 12 and Shader Model 6. It also works with Substrate off, using the legacy sheet parent material.
- Frieze has no extra engine plugin dependencies to enable by hand.

Frieze edits Static Mesh assets, so it works with meshes in the level viewport, including Nanite meshes. It does not support Skeletal Meshes, Landscape or runtime editing.

## Installing from Fab

Gesso Frieze is **in development**. The first Unreal Engine version is implemented and will be released on Fab after Gesso, its sister plugin for painting textures in the editor, ships.

Once Frieze is available on Fab, install it from the Epic Games Launcher, like other Fab code plugins:

1. Add Gesso Frieze to your library on Fab, on the Fab website or in the launcher's Fab tab.
2. Close the Unreal Editor. In the Epic Games Launcher, open the **Library** tab. Under **Fab Library**, find Gesso Frieze and choose **Install to Engine**, then pick your engine version (5.9 or 5.8).
3. Open your project and go to **Edit > Plugins**. Find **Gesso Frieze** (category Editor), tick **Enabled** if it is not already ticked, and restart the editor when asked.

Enable it in each project where you want to build sheets and map faces.

## After installing

When Frieze is loaded, a **Frieze** button appears in the Level Editor's main toolbar. Click it to open or close Frieze mode. Frieze is also listed in the Level Editor mode selector.

![The Level Editor's main toolbar with the Frieze button and its tooltip, "Open or close Frieze Mode."](images/installing-toolbar-frieze-button.png)

The Frieze mode panel opens while the mode is active. If no sheet is selected yet, pick one in the panel's **Sheet** picker, or create a sheet first (see [Getting started](getting-started.html)).

## What Frieze adds to your project

Frieze creates and edits ordinary Unreal Engine assets and editor-only data:

| Item | What it is |
|---|---|
| Frieze Sheet assets | The trim sheet definition: textures, resolution, world height, grid and named regions, saved wherever you create them. |
| `MI_<SheetName>` and `MI_<SheetName>_UV<n>` | Material instances generated beside the sheet. Channel variants are created the first time a mapping uses that UV channel. |
| Plugin parent materials | `M_FriezeSheet` and `M_FriezeSheet_Substrate`, plus the `MF_FriezeSheet` material function, live in the plugin content at `/GessoFrieze/Materials/`. |
| Mapping records | Stored as editor asset user data on each mapped Static Mesh. They record the sheet, region, projection, fit and target UV channel. |

Mapping writes to the Static Mesh asset, so every actor that uses that mesh sees the result. Use **Duplicate Asset and Edit Copy** in the Frieze panel if you want to change one actor without changing the others.

## Removing Frieze

To stop using Frieze in a project, untick **Gesso Frieze** in **Edit > Plugins** and restart the editor. Keep the plugin installed while your project uses generated material instances, because they reference the plugin's parent materials.

Mapping records are plugin-defined editor asset user data. Keep Gesso Frieze enabled while mapped meshes are in use: with the plugin disabled or removed, the record type is unavailable, and reloading and resaving a mapped mesh in that state can drop its records. Back up mapped mesh assets, or test on a copy, before disabling or removing the plugin. Generated material instances can be deleted like any other asset if you no longer need them.
