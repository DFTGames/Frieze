---
title: Getting started
nav_order: 3
---

# Getting started

This chapter takes you from a placed Static Mesh and a texture set to a committed trim mapping that renders on the mesh. Every step is covered in more detail in the later chapters.

## Before you start

- Place a Static Mesh in your level, or select an existing Static Mesh actor. It needs at least one UV channel.
- Have your sheet textures ready, for example a base colour, normal map, packed ORM map and optional height map. You can assign them in the sheet editor; the sheet does not have to be generated in another tool first.
- Mapping writes to the Static Mesh asset, not just the actor. If the mesh is shared, work on a copy or use **Duplicate Asset and Edit Copy** in the Frieze panel.

## 1. Create a Frieze Sheet

In the Content Browser, right-click in the folder where you want the sheet and choose **Misc > Frieze Sheet**. Name the asset and open it. The sheet editor opens with the Regions list on the left, the canvas in the centre, and Sheet details above Region details on the right.

In **Sheet details**, set the resolution width and height, the world height in centimetres and the grid in pixels. The world height sets the sheet's target texel density; regions can override it individually. Pick a texture for each channel you use (Base colour, Normal, ORM, Height, Emissive, Opacity).

Save the sheet. Frieze generates `MI_<SheetName>` beside the sheet.

## 2. Add a region

In the Regions list, click **+ Strip** (or **+ Tile**, **+ Bevel Strip**, **+ Atlas Cell**), or draw the region on the canvas with the matching Draw tool. For a Strip or Bevel Strip, make sure the region spans the full sheet along its tiling axis; otherwise the sheet shows a validation warning because the region cannot tile seamlessly.

Select the region and adjust its fields in **Region details**: name, type, tiling axis, X/Y/Width/Height, padding, world height override, orientation, tags and profile. Save the sheet again if you changed the layout.

## 3. Enter Frieze mode and pick the sheet

Select the Static Mesh actor in the level. Click the **Frieze** button in the Level Editor toolbar, or choose **Frieze Mode** from the Level Editor mode selector. The Frieze mode panel opens.

In the panel's **Sheet** picker, choose the sheet you created. Its regions appear in the region palette. Select the region you want in the palette or with the `[` and `]` shortcuts.

## 4. Select faces

In the viewport, click a polygon on the selected mesh to select it. Click near a shared edge to select the quad loop that follows that edge, which is the usual choice for a strip. Hold **Shift** to add faces and **Ctrl** to remove them. Other selection tools, including grow by angle and paint select, are covered in [Mapping faces in Frieze mode](mapping.html).

## 5. Map the faces

Click **Map Strip** (or **Map Tile**, **Map Atlas**, **Map Bevel** or **Map Pipe**) in the Frieze toolbar. Frieze shows a live preview of the generated UVs and sheet material on the selected faces. The source actor is hidden while previewing so you can see the result.

Adjust the fit in the panel or with shortcuts: fit mode, offset, scale, **Rotate 90 degrees**, **Flip U**, **Flip V**, nudge and mirror. The density readout shows the achieved pixels per metre against the sheet target, and any warning appears in the panel and status area.

Press **Enter** to commit. The commit writes UVs, material slot and mapping record in one undo transaction. Press **Esc** to cancel without changing the asset.

![Frieze mode with a sheet selected and a live mapping preview: the selected ring faces show the checker texture, and the panel shows the region palette, Fit controls and density readout](images/getting-started-first-mapping.png)

## 6. See the mapped result and undo

After committing, the mapped faces show the sheet's generated material in the Level Editor. Press **Ctrl+Z** to undo the whole commit, or **Ctrl+Y** to redo it. Use **Reapply** after changing the sheet layout to update saved mappings.

Next: [Frieze sheets and the sheet editor](sheets-and-editor.html).
