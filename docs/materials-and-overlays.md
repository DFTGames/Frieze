---
title: Materials and overlays
nav_order: 6
---

# Materials and overlays

## Generated materials

Each Frieze Sheet generates material instances beside the sheet:

- `MI_<SheetName>` for UV channel 0.
- `MI_<SheetName>_UV<n>` for other UV channels, created the first time a mapping uses that channel.

The generated instance samples the sheet's Base colour, Normal, ORM, Height, Emissive and Opacity textures and exposes `UVChannel`, `Tint`, `RoughnessScale` and `NormalStrength`. Its parent is `M_FriezeSheet_Substrate` when Substrate is enabled (`r.Substrate=True`) and `M_FriezeSheet` otherwise or on UE 5.8. Both parents and the `MF_FriezeSheet` material function live in the plugin content at `/GessoFrieze/Materials/`.

Material instances are created when the sheet is saved and updated when layout or texture fields change. If an unrelated asset already occupies a generated name, Frieze refuses the update with an error; rename or move the sheet or the unrelated asset. Generated instances are kept in step when the sheet is edited, including when the edit comes from an import or detection acceptance.

## Material slots and UV channels

Mapping a face set assigns the generated material instance for the target UV channel to those faces. If the mesh has no matching slot, Frieze adds one and moves the polygons into its group as part of the commit. Existing slots and other channels are left unchanged.

Target UV channel 0 to 7 can be chosen in the Frieze panel. The mesh's lightmap channel is never written, and attempting to map on it is refused with a message.

## Viewport overlays

The **Overlays** toolbar toggle and the panel's overlay combo switch through:

- **Off**: only the selection highlight is drawn.
- **Checker**: a checker grid and parity over mapped faces, useful for seeing UV scale and orientation.
- **Density**: texel-density heatmap against the sheet target; green is on target, and invalid samples show neutral grey rather than a misleading colour.
- **Stretch**: distortion of the mapped UVs across faces.
- **Region colours**: deterministic colour swatches per region, matching the sheet editor palette.

The overlay mode is read from the project's `DefaultOverlayMode` setting (Checker by default) when the mode is created; panel changes are session-only. The panel's density readout uses the same collected samples as the Density overlay, so the numbers and colours agree. Overlays update when the sheet layout, mapping records, selection, preview or active component change.

Material overlay details and per-instance variation are planned for a later phase, not in the first release. See [Known limits and reporting bugs](known-limits.html).

![Mapped faces showing the generated sheet material with the Checker overlay and the Frieze panel](images/mapping-overlays.png)
