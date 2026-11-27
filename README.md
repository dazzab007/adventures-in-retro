# Adventures in retro

Documentation for my retro computing projects. Each project has its own folder.

## Projects

| Folder | What it is |
|---|---|
| [blitz3d-port](blitz3d-port/README.md) | **Blitz3D on macOS and Windows x64**: the full command set (Blitz3D, the Xors3D compatibility layer with 1034 commands, modern rendering commands, the voxel/terrain engine, ENet networking) and a developer guide. |

Contents of each project are in its `README.md` (index) and `Contents.md` (sidebar-style list of every page).

## How the Blitz3D pages are made

They are generated from the source repository ([dazzab007/blitz3d_soloud](https://github.com/dazzab007/blitz3d_soloud), `tools/gen_wiki.py --repo <this repo>`): the original Blitz3D reference is checked against the commands the runtime actually registers, and the Xors3D, Gfx, Voxel and ENet pages come from the command registrations. Regenerate after commands change; do not edit those pages by hand.
