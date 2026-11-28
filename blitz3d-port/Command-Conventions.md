# Command conventions

- **Type suffixes**: `%` integer (32 bit), `#` float, `$` string. Function names carry their return type (`MouseX%()`), parameters carry theirs (`x#`).
- **Handles**: entities, textures, brushes, surfaces, images, sounds, banks and streams are 32-bit integers (a handle table maps them to objects; 0 is null).
- **Optional parameters** are shown in `[brackets]` in the Blitz3D reference and with `= default` in the Xors3D wrappers.
- **Xors3D** programs `Include "xors3d/Xors3d.bb"` and start with `xGraphics3D`. Commands that are not implemented stop the program with `Xors3D: <name> is not implemented or needs graphics`.
- **Gfx*** and **Vox*** commands are built into the runtime (no include needed; `include/Gfx.bb` adds the `TONEMAP_*` constants).
- **Debugging output** in graphics programs: `DebugLog` (goes to stderr); `Print` is for text mode.
- **Back ends**: `GfxSetBackend`, `BB_GFX_BACKEND`; the default is Metal on macOS and OpenGL on Windows (Vulkan and Direct3D 12 are opt-in).
