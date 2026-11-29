# Samples pack

Every sample of the Xors3D distribution (80 programs in `Source/Blitz3D`), the **Voxel world** (new: `Source/Blitz3D/Voxel/VoxelWorld.bb`, the `Vox*` engine), and one menu to run them all.

```sh
cd samples
blitzcc Samples.bb
```

| Where | Keys |
|---|---|
| Menu | Up/Down, Page Up/Page Down, Home/End: choose (a picture and a description of the sample are shown). Enter or a click: run. **T: tour** (each sample for 20 seconds, then the next). Esc: quit |
| Inside any sample | **F12** next sample, **F11** previous sample, **F10** back to the menu. Esc ends the sample as it always did |

The samples are ordinary programs (three have a one-line fix, see below). `Samples.bb` starts each one with `RunProgram` (a new `blitzcc` process in the sample's own folder, window titled `n/N  Category / name`)
and reads its exit code: the runtime ends a program with code 10, 11 or 12 when F10, F11 or F12 is pressed in a program that was started by `RunProgram`
(environment variable `BB_SAMPLE_KEYS`), so the keys work in every sample without changing it. Each one also still runs on its own: `cd Source/Blitz3D/Basic && blitzcc Parenting_00.bb`.

`RunProgram%(file$, title$="")` is a command of this port: it runs a Blitz program with the same `blitzcc`, waits for it, and returns its exit code (-1 if it could not start, or when the
program is a stand-alone executable). F10/F11/F12 are the only keys it reserves.
A third argument, `RunProgram(file$, title$, seconds)`, makes the program end by itself with code 12 ("next") after that many seconds: that is the tour. A stand-alone executable has no compiler, so
there `RunProgram` looks for a `blitzcc` next to the executable, then at the environment variable `BB_BLITZCC`, and returns -1 if it finds none.

`Thumbs/` holds one picture per sample (taken from the Metal back end, 320 x 240) and `Descriptions.txt` one line of text per sample (`Category/name|text`); the menu shows both for the chosen sample.

## Layout
`Source/Blitz3D/<Basic|Intermediate|Physics|Deprecated|Voxel|Assets>/*.bb` and `Media/` (meshes, textures, shaders) and `Source/Media/` keep the layout of the original distribution, so the relative paths inside the
samples (`..\xors3d.bb`, `../../../media/...`) work unchanged. `Source/Blitz3D/xors3d.bb` is the library (the same file as `xors3d/Xors3d.bb`).

## Changes to the original samples
- `Basic/Screenshot.bb`, `Deprecated/terrain.bb`: `Include "d:\tools\blitz3d\userlibs\xors3d.bb"` (the author's folder) became `Include "..\xors3d.bb"` like the others.
- `Deprecated/DOF.bb`: loads `media/textures/skybox/` (the distribution only has that folder, the sample asked for `skybox1/`).
- Not offered by the menu, still here: `Deprecated/MRT.bb` (calls `xEnableEntityShader`) and `Deprecated/deferred.bb` (calls `xSetDeferredShaders`): neither command exists in the Xors3D library.
- The `.html` pages of the distribution (one is 88 MB) and the C++/BlitzMax versions are not included.
- The Earth demo of the original (`EarthDemo_README.txt`) is a separate download and is not here.

## The programs

**Basic** (10): AmbientLight(per world), AspectRatio, CameraViewport, GraphicsModes, Overlay3D, Parenting_00, Parenting_01, PostEffect_00, Screenshot, qbClock

**Intermediate** (6): Blocks, Droplets, Hexagons_hw_instancing, Hexagons_singlesurf, Holoscreen, Mirror

**Voxel** (1): VoxelWorld

**Assets** (1): CharacterShowcase (glTF characters with PBR materials, 43 retargeted clips, crossfades, layers, sun shadows; needs the CC0 packs in the repository `models/` folder or `BB_MODELS_DIR`)

**Physics** (29): Attach-detach, Collision Filtering, Compound, Concave, ConcaveProxy, Damping - Angular, Damping - Linear, DisableSimulation, Domino, Domino2, Friction, Friction - Anisotropic, Joints - Balloons, Joints - D6, Joints - D6Spring, Joints - Hinge, Joints - HingeBridge1, Joints - HingeBridge2, Local Body, Local Force, Maze Trimesh, Raycast - Filtering, Raycast - Multiple, Raycast - Single, Restitution, Sensor, Simple Vehicle, Sleeping, Terrain

**Deprecated** (35): Bloom, ClipPlane, DOF, Glass, MRT, MeshesIntersect, Pick, StretchBB, WireFrame_PostEffect, animtex, army, bump, butterfly, cubemap, deferred, deltatime, editor, forest, fx2, instancing, instancing2, pointing, psystem, px, r2i, r2t, rw_pixel, shadows, simple, skinning, splatting, surface, sysinfo, terrain, water

## Tests
`python3 tools/run_all_tests.py build-sdl3 --only samples`: compiles all of them, checks `RunProgram` and the F10/F11/F12 exit codes. (Whether each sample draws what the original did is not checked:
the effect samples were looked at one by one earlier, see `xors3d/STATUS.md`.)
