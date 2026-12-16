---
title: Frieze sheets and the sheet editor
nav_order: 4
---

# Frieze sheets and the sheet editor

A Frieze Sheet is an Unreal Engine asset that holds the trim sheet's texture set, scale, grid and named regions. The sheet editor edits the sheet and keeps its generated materials in step.

## Creating and opening a sheet

Use the Content Browser asset action **Misc > Frieze Sheet** to create a sheet, or double-click an existing sheet asset. The editor has:

- The **Regions** list on the left: the ordered regions, add, duplicate, delete and reorder buttons, and detection controls.
- The **canvas** in the centre: the visual layout over the selected texture channel, channel buttons and drawing tools.
- The **Details** panel on the right: **Sheet details** (resolution, world height, grid, six texture pickers, **Source material**, layout JSON buttons and generated-material errors) above **Region details** (every field of the selected region, px/cm readouts and validation warnings).

## Sheet details

| Field | What it controls |
|---|---|
| Resolution width/height (px) | Pixel size of the sheet, used for padding, snapping and texel density. |
| World height (cm) | Real-world height the full sheet represents; sets the default px/cm and px/m target. |
| Grid (px) | Snap step for drawing and moving regions, and the nudge step in Frieze mode. |
| Base colour, Normal, ORM, Height, Emissive, Opacity | The texture set sampled by the generated sheet material. |
| Source material | A material asset picker stored on the sheet for a later phase; generated materials use the explicit texture pickers. |

Resolution width/height and world height are layout changes: they bump the sheet version and update generated materials. Grid, texture and Source material edits do not bump the sheet version; texture edits update existing generated materials without a version change. Saving the sheet also generates or updates the materials.

If a generated material name is already used by an unrelated asset, Frieze refuses to overwrite it. The error appears inline in **Sheet details** after a field edit and in the Output Log for save or property updates.

## Canvas

The canvas shows the selected texture channel or a four-way **All** view. Use the channel buttons above it: **Base colour**, **Normal**, **ORM**, **Height** and **All**.

- Wheel zooms around the cursor; middle-drag pans; **Fit** or double-click fits the sheet; right-click clears the selection.
- At high zoom a one-pixel grid appears over the sheet, alongside the normal region grid.
- The cursor/zoom HUD shows the current zoom, grid and cursor position.
- Regions draw as rectangles with a colour swatch. Drag to move them or use the eight handles to resize. **Select**, **Draw Strip**, **Draw Tile**, **Draw Bevel Strip** and **Draw Atlas Cell** are the canvas tools.
- Snap to the grid and to neighbouring region edges. Hold **Alt** for one-pixel steps; Alt snapping skips neighbouring edges.
- The padding halo shows the padding around the selected region. Invalid regions draw with an orange outline and label, and their warnings appear in the details panel.
- Bevel Strip outlines are doubled and Atlas Cell outlines are dashed so the region types are distinguishable.

## Regions list and details

The Regions list is ordered. Use **+ Strip**, **+ Tile**, **+ Bevel Strip** and **+ Atlas Cell** to add regions. **Duplicate**, **Delete**, **Up** and **Down** are separate buttons: Ctrl-click toggles individual regions, Shift-click selects a range, Delete removes all selected regions in one undo transaction, and Duplicate copies the primary selected region. Up and Down move the primary selected region.

**Region details** edits the selected region:

- **Name** and **Type** (Strip, Tile, Bevel Strip, Atlas Cell, Overlay).
- **Tiling axis** (U, V or None, depending on the type).
- **X**, **Y**, **Width** and **Height** in pixels.
- **Padding** in pixels; the **World height override** toggle and **World height**.
- **Orientation** (Any, Horizontal or Vertical), **Tags** (comma-separated labels) and **Profile** (None, Flat, Bevel, Rounded or Inset). These are stored with the layout and exported in JSON for cataloguing and later rules; they do not change the current mapping.

The panel shows the region's px/cm (and px/m where applicable) readouts and warnings. Layout edits bump the sheet version; padding, name, tags, orientation, profile and an inactive stored height do not.

| Region type | Tiles along | Use |
|---|---|---|
| Strip | U or V | Planks, mouldings, panel seams. Must span the full sheet along its tiling axis. |
| Tile | U or V (Map Tile wraps or fits in both sheet directions) | Large flat surfaces. |
| Bevel Strip | U or V, centred | Chamfer edges and worn corners. Uses the Strip spanning rule and draws centred across the non-tiling extent. |
| Atlas Cell | None | Vents, signs, bolts, unique panels. Fit stays inside the cell; it never overflows. |
| Overlay | None | Reserved for a later UV-channel overlay phase; uses tiling axis None. |

## Layout JSON

**Export layout JSON** and **Import layout JSON** in **Sheet details** open file dialogs. The exported file is compact deterministic JSON (`frieze.sheet` schema version 1) holding the sheet id, resolution, world height, grid and regions. Inline messages report success or the validation error.

Importing validates the whole file and leaves the sheet unchanged on failure; on success the layout replaces the sheet's current regions and bumps the sheet version in one undo transaction. An import from another sheet adopts that file's sheet id: existing mapping records tied to this asset's old id no longer match on Reapply until those faces are mapped again. A same-asset round-trip keeps the id. Undo restores the previous layout and id.

## Assisted region detection

**Detect regions** in the Regions panel samples the sheet's **Height** texture when assigned, otherwise its **Normal** texture, and scans row and column profiles for band boundaries. Proposals appear on the canvas as dashed cyan rectangles with confidence labels; a selected proposal is highlighted.

Use **Accept** for the selected proposal, **Accept All** for every valid proposal, or **Discard** to clear them. Accepting adds **Detected Strip N** Strip regions (the next free N) in one undo transaction. Detection is a helper, not an automatic layout: edit or discard proposals before accepting if they do not match your sheet. If neither texture can be sampled, Frieze reports the reason inline.

## Generated materials

Saving or editing a sheet generates `MI_<SheetName>` and channel variants beside the sheet, and updates them as the layout and textures change. See [Materials and overlays](materials-and-overlays.html#generated-materials) for the parents, parameters and name-collision behaviour.

![The Frieze sheet editor with the Regions list on the left, canvas and channel tools in the centre, and Sheet details above Region details on the right](images/sheets-and-editor-regions.png)
