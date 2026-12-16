# Gesso Frieze

Gesso Frieze is an Unreal Engine editor plugin for trim sheets: define a trim sheet once, then map Static Mesh faces onto it inside the Unreal Editor, with no round trip to Blender or Max.

This repository holds Gesso Frieze's public roadmap and discussions. It does not hold the plugin's source code.

## Status

Gesso Frieze is **in development**: the first Unreal Engine version is implemented and being prepared for release, which will follow after Gesso, its sister plugin for painting textures in the editor, ships. The plan may still change.

The sheet asset and sheet editor, Strip/Tile/Bevel Strip/Atlas Cell mapping, pipes, fit controls, eyedropper, selection tools, viewport overlays, overflow policies, assisted region detection, layout JSON interchange, generated materials, Reapply, Nanite support and undo are implemented, and interactive manual checks on Unreal Engine 5.9 and 5.8 are complete. These items are in the Done column with the Unreal Engine label and are coming in the first release.

What it will do:

- A trim sheet asset: the sheet's textures, named regions (strips, tiles, bevel strips, atlas cells) and real-world scale, laid out in its own editor.
- Map selected faces to a region in a few clicks, with correct texel density and no stretching along quad strips.
- Change the sheet's layout later and have every mapped mesh follow, because meshes remember regions, not raw UVs.
- Work on Nanite meshes, with full undo.
- Work on its own today, with Gesso integration planned for a later phase.

## Manual

The [Frieze manual](https://dftgames.github.io/Frieze/) covers installing, building a sheet, mapping faces, materials and overlays, Reapply, and known limits.

## Roadmap

The roadmap lives on the [Gesso Frieze roadmap board](https://github.com/orgs/DFTGames/projects/4/views/2), in four columns: **Now**, **Next**, **Later** and **Done**.

### Engines

Gesso Frieze is planned for Unreal Engine first, with versions for Unity and Godot to follow. Each roadmap item is tagged with the versions it is for:

- `Unreal Engine`, `Unity`, `Godot`: planned for that version, or, on a done item, built for it (coming in its first release) or shipped in it.
- `Shared`: a planned feature meant for every version. Done items carry only the engine they are built for or shipped in.

The board has a view per engine, each also showing the planned shared items: [Unreal Engine](https://github.com/orgs/DFTGames/projects/4/views/3), [Unity](https://github.com/orgs/DFTGames/projects/4/views/4) and [Godot](https://github.com/orgs/DFTGames/projects/4/views/5).

### Vote on what comes next

Every roadmap item is an issue with the `roadmap` label. **Vote by adding a 👍 reaction to the issue.** Please do not post "+1" comments; reactions are what we count.

- [Most wanted roadmap items](https://github.com/DFTGames/Frieze/issues?q=is%3Aissue+is%3Aopen+label%3Aroadmap+sort%3Areactions-%2B1-desc), sorted by votes.
- Comments on a roadmap issue are welcome when they add something: how you would use the feature, or what would make it work for you.

### Suggest a feature

Post new ideas in [Discussions, under Ideas](https://github.com/DFTGames/Frieze/discussions/categories/ideas), where others can upvote them. Popular ideas that fit Gesso Frieze are moved onto the roadmap.

## Questions

Ask in [Discussions, under Q&A](https://github.com/DFTGames/Frieze/discussions/categories/q-a).

---

Gesso Frieze is made by DFT Games Studios. See also [Gesso](https://github.com/DFTGames/Gesso).