---
title: Mapping faces in Frieze mode
nav_order: 5
---

# Mapping faces in Frieze mode

Frieze mode maps selected faces of Static Mesh actors onto regions of a Frieze Sheet. Each commit writes UVs to the Static Mesh asset, assigns the generated sheet material and stores a mapping record, all in one undo transaction.

## Entering Frieze mode and choosing a sheet

Click the **Frieze** button in the Level Editor toolbar, or pick **Frieze Mode** in the mode selector. Select a Static Mesh actor in the level.

In the Frieze panel:

- **Sheet** picks the active Frieze Sheet; recent sheets are also listed.
- **Region palette** filters regions by type (**All mapping regions**, **Strip regions**, **Tile regions**, **Bevel Strip regions**, **Atlas Cell regions**) and lists the sheet's regions with colour swatches. Click a region to make it active, or use the `[` and `]` buttons.
- The mesh section shows the active mesh name, instance count and **Target UV channel** from 0 to 7. The mesh's lightmap channel is refused with the message `UV channel <n> is the mesh's lightmap channel, which is never written.` and no preview starts.
- **Duplicate Asset and Edit Copy** creates a copy of a shared mesh for the selected actors; see [Reapply and saved mappings](reapply.html#duplicate-asset-and-edit-copy).

## Selecting faces

| Tool or action | How it works |
|---|---|
| Click | Selects one polygon. Clicking near a shared edge selects the quad loop around that edge, shown with a cyan highlight. Shift adds and Ctrl removes. |
| Grow / Shrink | **Grow** adds connected faces within the angle threshold across shared edges; **Shrink** undoes the last Grow (and does nothing if nothing was grown). **Ctrl + mouse wheel** grows with wheel up and shrinks with wheel down. The default angle is 30 degrees; change **Grow angle** to adjust the threshold. |
| Polygon group / Material slot | Selects all faces in the clicked polygon's group or material slot. Shift adds and Ctrl removes. |
| Edge select | Toggles edge picking; clicking near a polygon edge selects the nearest edge, drawn in the edge overlay. Shift adds and Ctrl removes. Edge select replaces polygon selection. |
| Paint select | Toggles brush selection; left-drag paints faces, holding Ctrl erases, and the mouse wheel while painting changes the radius (4 to 400 px, default 40 px). |

## Mapping operations

Pick the region type first, then click the matching map tool in the Frieze toolbar. Each tool starts a live preview on the selected faces; **Enter** commits and **Esc** cancels.

- **Map Strip** maps a quad run onto a Strip. The run is straightened into a straight rectangle, its width matched to the strip and its length tiled along the strip's tiling axis. The selected faces must form a quad run (a single quad or a paired triangle face is handled as one run); otherwise Frieze refuses with `The selected faces cannot be recovered as a quad run.`
- **Map Tile** projects flat selected faces onto a Tile at the sheet's texel density, aligned to the face's dominant edge. It supports both tiling directions.
- **Map Atlas** packs edge-connected islands into separate padded cells inside an Atlas Cell. Each cell's fit is clamped inside the cell, so the result never overflows the region.
- **Map Bevel** maps chamfer faces onto a Bevel Strip and centres the band across the non-tiling extent. In this tool, clicking near a polygon edge selects the adjacent chamfer faces for the bevel band.
- **Map Pipe** unwraps a cylindrical band around its axis onto a Strip. Use the **Seam angle (degrees)** slider (0 to 360, clamped with a rounded degree readout) to rotate the seam, and **Tile circumference** to choose between fitting the strip height and tiling around the circumference at sheet density.

## Fit controls

The Fit section adjusts the live preview and is stored in the committed record:

- **Fit mode** chooses how the mapping is scaled:
  - **Fit strip height** (default): fits the cross-section to the strip height and tiles the length along the tiling axis.
  - **Fixed texel density**: maps at the region's texel density (the sheet's world height, or the region's world-height override); a run too wide for the region is handled by the Overflow Policy.
  - **Stretch to region**: stretches the mapping to fill the region rectangle, allowing distortion.
  - **Keep aspect**: fits the mapping inside the region at one uniform scale, preserving proportions and centring it.

  On Tile regions, **Fit strip height** and **Fixed texel density** map at sheet density and wrap on both axes; **Stretch to region** and **Keep aspect** fit the projected bounds inside the tile.

- **Offset (px)** slider and **Scale** spin box.
- **Rotate 90 degrees**, **Flip U** and **Flip V**.
- **Nudge -** and **Nudge +** move the offset by the sheet's **Grid** setting.
- **Mirror** flips the non-tiling axis.
- **Random offset** toggles a deterministic offset for variation; the same mapping and Reapply reproduce it.
- The density readout shows achieved pixels per metre against the sheet target, for example `1,024.0 px/m (target 1,024.0 px/m, 100%)`.

The preview does not dirty the asset or rebuild Nanite data; committing does the rebuild once. Esc or changing modes cancels the preview and restores the source visibility.

## Shortcuts

| Action | Key |
|---|---|
| Commit the live preview or apply the Eyedropper | Enter |
| Cancel the live preview or Eyedropper | Esc |
| Previous / next region of the active type | `[` / `]` |
| Rotate 90 degrees | R |
| Flip U / Flip V during a live preview | F / Shift+F |

The shortcuts are rebindable in Editor Preferences under **Frieze Editor Mode**. The toolbar commands are **Select**, **Map Strip**, **Map Tile**, **Map Atlas**, **Map Bevel**, **Map Pipe**, **Eyedropper**, **Overlays** and **Reapply**.

## Overflow Policy

In **Project Settings > Frieze**, **Overflow Policy** controls what happens when a fixed-density mapping would extend outside a non-tiling region:

- **Warn And Refuse** (the default): refuses the mapping or preview with a message and changes nothing.
- **Clamp**: scales the overflow into the region and reports a clamped warning; UVs stay inside the region.
- **Split At Seam**: splits a pipe circumference into chunks that fit; for Strip, Tile and Bevel mappings, or when no chunk fits, it falls back to Clamp with a warning.

The policy is read when mapping, previewing and reapplying. It is not stored on mapping records, so Reapply uses the current project policy and can refuse records mapped under another policy.

## Eyedropper

1. Click **Eyedropper** and click a mapped source face on the active sheet. The status shows the picked source.
2. Select one or more target faces on the same or another component.
3. Press **Enter** or click **Apply eyedropper to selection**. One undo transaction copies the source sheet, region, projection, fit and UV channel to the targets; the source stays unchanged.
4. Press **Esc** to cancel without changing the asset.

A source face mapped to another sheet is refused with a message.
