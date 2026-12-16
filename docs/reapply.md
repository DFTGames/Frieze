---
title: Reapply and saved mappings
nav_order: 7
---

# Reapply and saved mappings

## Mapping records

Each committed mapping stores a record in `UFriezeMappingData` asset user data on the Static Mesh. A record holds the sheet path and id, sheet version, region id, faces (polygon ids with geometric keys), projection kind, projection parameters, fit (including rotation, flips, scale, offset and random offset) and target UV channel. Records persist through save and reload and are editor-only data.

Because mappings reference a sheet and region id rather than raw UVs, Frieze can recompute the UVs after the sheet changes. A sheet layout edit (resolution, world height, region rectangle, type, tiling axis or active height override) bumps the sheet's `Version` and makes its records stale. Padding, names, tags, orientation, profile, inactive stored height, grid and texture edits do not bump `Version`.

## Stale records and Reapply

The Frieze panel shows **Stale records (loaded): <n>** and a **Reapply (<n> loaded stale)** button. The count covers loaded meshes only; saved meshes that are not loaded are found when you press Reapply.

**Reapply** recomputes every matching record for the active sheet with the record's projection, projection parameters, fit, random offset and the current Overflow policy. UVs are written, stale versions updated, materials kept in step and affected meshes marked dirty. The summary reports counts such as `Reapplied 20 record(s) on 10 mesh(es); scanned 10, unmatched 0, refused 0`. The panel shows the summary and its first unmatched or refused entries; the Output Log receives all entries, including warnings.

Reapply is one undo transaction named **Frieze Reapply**. One Undo restores every changed mesh and record, and the stale count returns to its previous value. Redo reapplies the result.

On UE 5.9, saved meshes are discovered through the `Frieze.SheetIds` asset registry tag. On UE 5.8, which does not gather asset user data tags for Static Meshes, discovery checks generated material package referencers and inspects candidate content Static Mesh assets without the tag; this can take longer on a content-heavy project.

## Working with changed sheets

1. Save the sheet after changing its layout.
2. In Frieze mode with that sheet active, press **Reapply**. Loaded stale records update first; saved unloaded meshes are found and updated too.
3. Check the summary and the Output Log for unmatched or refused records.
4. Use **Ctrl+Z** to undo the whole Reapply if the result is not what you expected.

If a record is unmatched or refused, check that the sheet id and region still exist, that the target UV channel is not the mesh's lightmap channel, and that the current Overflow policy accepts the mapping. Remapping the affected faces replaces their old record.

## Duplicate Asset and Edit Copy

When one mesh is used by several actors, **Duplicate Asset and Edit Copy** duplicates the active mesh asset and switches the selected actors to the copy. Other actors stay on the original mesh, so you can edit the copy without changing every instance.
