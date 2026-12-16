---
title: Known limits and reporting bugs
nav_order: 8
---

# Known limits and reporting bugs

## Current limits

- **Static Mesh only.** Frieze edits Static Mesh assets on placed actors. Skeletal Meshes and Landscape are not supported.
- **Unreal Engine 5.9 and 5.8 on Windows 64-bit** only. The first release is editor-only; Frieze does not add runtime gameplay code.
- **Lightmap UVs are never written.** The target UV channel can be 0 to 7, except the mesh's lightmap channel.
- **Mapping records are editor-only.** They stay on the mesh asset as asset user data, and mapping tools need Frieze enabled to edit them.
- **Generated material parents live in the plugin.** Keep Gesso Frieze installed while your project uses its generated material instances.
- **Importing a layout from another sheet changes the sheet id.** Existing mapping records tied to the old id become unmatched until those faces are mapped again. A same-asset export and import round-trip keeps the id.
- **The Source material picker is for a later phase.** It is stored on the sheet, but generated materials use the explicit texture pickers.

## Not yet available

These features are planned or under consideration, and are not in the first release:

- Gesso integration (Trim Fill layer, painting a sheet in Gesso and shared selection).
- Baking to unique UVs and baking strip profiles from high-poly geometry.
- Mesh export with trim UVs (FBX or USD).
- Sheet editor tools for splitting regions, layout templates, mirroring, locking and a 3D preview.
- Overlay details and per-instance material variation.
- Unity and Godot versions.

See the [Frieze roadmap](https://github.com/orgs/DFTGames/projects/4/views/2) for the current plan and voting.

## Reporting a bug

Please tell us about anything that goes wrong. Use [Discussions under Q&A](https://github.com/DFTGames/Frieze/discussions/categories/q-a) to ask questions, or the [Frieze issue tracker](https://github.com/DFTGames/Frieze/issues) for a bug report. The most useful reports include:

- the Unreal Engine version and whether Substrate is on;
- the Frieze version shown in **Edit > Plugins**;
- whether the mesh is Nanite and which UV channel you targeted;
- the steps that lead to the problem;
- the editor log and a screenshot where they help.
