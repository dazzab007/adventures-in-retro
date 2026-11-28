# Developer guide

# Blitz3D port: how to work in this repo

Repo `Blitz3d-Mac`, branch `macos-port`. Read `CLAUDE.md` first (standing rules), then `.ai/DECISIONS.md` (why things are as they are), `.ai/feature-gaps.md`, `xors3d/STATUS.md`, `VOXEL.md`, `README.md`.

## What this is
- Blitz3D (BASIC compiler + runtime) ported to **macOS (Intel, Clang, x86-64)** and **Windows x64**. The compiler emits x86-64 (`compiler/codegen_x64`), code is loaded with mmap/VirtualAlloc.
- Graphics are **SDL3 + OpenGL 3.3 core** (`gxruntime/sdl/`): GPU-primary surfaces (a GL texture + FBO per canvas), a fixed-function-emulating shader (`gxscene_gl.cpp`), an HLSL to GLSL translator for shader effects (`hlsl.cpp`, `gxfx_gl.cpp`).
- The **32-bit legacy Direct3D build must keep working**: shared headers/files that the legacy build also compiles get new code only under `#ifndef BB_LEGACY_WIN32`. Blitz BASIC ints stay 32-bit; object pointers cross to BASIC as handles (`bbH<T>`, `BB_HANDLE(T)`), strings and banks stay raw.
- Three layers on top of classic Blitz3D, all built in (no DLLs, no `.decls` for them):
  1. **Xors3D compatibility** (`bbruntime/bbxors*.cpp`, commands `x...`): re-implementation of the abandoned Xors3D library, 996 of 1034 commands.
  2. **Gfx* modern commands** (`bbruntime/bbgfxmodern.cpp`, constants `include/Gfx.bb`).
  3. **Vox* voxel and terrain engine** (`bbruntime/bbvoxel.cpp`).

## Build, run, test
```sh
cmake -S . -B build -G Ninja -DCMAKE_BUILD_TYPE=Release && cmake --build build
build/bbruntime/blitzcc prog.bb            # compile and run (blitzcc -o out prog.bb makes an executable; blitzrun must sit beside it)
BB_HIDDEN=1 BB_AUDIO=null build/bbruntime/blitzcc prog.bb     # headless: hidden window (real GL context), no sound
python3 tools/run_all_tests.py build       # everything: unit tests, blitzcc suite, examples smoke test, debugger suite (takes ~10 min: run in background)
python3 tools/run_all_tests.py build --only unit|blitzcc|examples|dap
sh tests/blitzcc/run.sh build/bbruntime/blitzcc build/bbruntime/libblitztestlib.dylib [--update]   # --update rewrites .expected: ALWAYS read the diff afterwards
```
Environment variables: `BB_HIDDEN=1` (no window shown), `BB_AUDIO=null`, `BB_DEMO_FRAMES=<n>` (examples that `Include "../demo.bbi"` end after n frames), `BB_XORS_SHOT=<file.bmp>` + `BB_XORS_SHOT_FRAME=<n>` (save the back buffer at the n-th flip, then `sips -s format png` and look at it), `BB_FPS_LOG`, `BB_GL_INFO=1`.
In a 3D test or demo you cannot `Print` to a graphics screen: use `DebugLog` (goes to stderr).

## Tests (parity rule)
- `tests/manifest.txt` lists unit tests; the blitzcc suite and the debugger suite run unconditionally. **Every test must pass on macOS and on Windows x64; nothing may be skipped.**
- A blitzcc test is `tests/blitzcc/<name>.bb` + `<name>.expected` (the DebugLog output). Header comment `; graphics3d` gives a hidden window with GL. Tests are also compiled with `blitzcc -o` and must give the same output.
- Every runner run writes `test results/<YYYY-MM-DD_HH-MM-SS>/` (git-ignored): `results.txt`, `blitzcc/<test>.bmp` and `examples/<name>.bmp` = the screen when each graphics test/example ended (env `BB_SNAPSHOT_FILE`, saved in `graphics_destroy`; `tests/blitzcc/run.sh` honours `BB_SNAPSHOT_DIR`). Look at them (convert with `sips -s format png`) after rendering changes. Text-mode tests have no screen, so no image.
- Examples (`examples/*/*.bb`, not `userlib`) are smoke-tested by the runner from a scratch copy (the runner copies `examples/`, `xors3d/`, `include/`).
- Test a change by its **effect** (pixels read back with `ReadPixel`, counts, values), not "it compiles". For rendering changes also take a `BB_XORS_SHOT` screenshot and look.

## Windows CI (mandatory after each commit)
GitHub Actions is ignored. Run on the Windows box (default shell is PowerShell, use `;` not `&&`):
```sh
git bundle create /tmp/b.bundle <last-verified>..HEAD
scp -q /tmp/b.bundle windowsci@192.168.0.181:blitz3d_soloud/b.bundle
ssh windowsci@192.168.0.181 'cd C:\Users\windowsci\blitz3d_soloud; git fetch -q b.bundle HEAD; git checkout -q -f FETCH_HEAD'
ssh windowsci@192.168.0.181 'cd C:\Users\windowsci\blitz3d_soloud; cmd /c "powershell -NoProfile -ExecutionPolicy Bypass -File tools\windows-vm-ci.ps1 > ci.log 2>&1 & echo exit=%errorlevel% >> ci.log"'
ssh windowsci@192.168.0.181 'Get-Content C:\Users\windowsci\blitz3d_soloud\ci.log -Tail 20'     # needs "exit=0"; the ssh returns before the build ends: wait for "exit="
```
Add `-SkipBuild` only when nothing but docs changed. Windows pitfalls: MSVC macro clashes (`environ`), `BB_SETJMP` for tests, new GL functions must be added to the `glapi.h` X-list (non-Apple loads them by name), Mesa llvmpipe is the software GL. If unreachable, say the commit is unverified.

## 32-bit legacy check (when shared code changed)
The original MFC IDE (`blitzide`) and debugger (`debugger`) are **out of scope**: their build errors (`afxwin.h`) are expected and are not gaps. On the Windows box: `cmake -S . -B build32 -A Win32 -G "Visual Studio 17 2022"`, then build the targets that matter: `--target blitz` (blitzcc.exe) and `bbruntime`; `runtime.dll` (`bbruntime_dll`) only needs a temporary `afxres.h` shim (`#include <winres.h>`) next to its `.rc` (do not commit it). Then compile `tests/asm_baseline/abitest.bb` with `blitzcc -a -c` (and `-c -d`) and compare with `abitest.txt`/`abitest_d.txt` (must be identical). Typical legacy breakages: `windows.h` `min`/`max` macros (write `(std::min)(...)`), new `gxScene` methods that only the GL back end has (guard with `#ifndef BB_LEGACY_WIN32`).

## Documentation
The command-set docs live in the repo `dazzab007/adventures-in-retro` (folder `blitz3d-port/`, cloned beside this one). `tools/publish_docs.sh` regenerates them (`tools/gen_wiki.py --repo <clone>`) and pushes; run it after adding or changing commands. Generated pages: do not edit by hand.

## Rules that bite
- Targeted edits only (never rewrite an existing file whole); `git diff` must show only intended lines. Commit messages end with `Co-Authored-By: Claude Sonnet 5.5 <noreply@anthropic.com>`. Say explicitly when a commit touches `_WIN32`/legacy paths.
- `bbruntime/bbxors_stubs.cpp` is **generated** by `python3 tools/gen_xors.py` (from `xors3d/xors3d.decls` vs the real registrations); never edit it by hand. `gen_xors.py --report` gives the coverage; `--check` verifies. A command registered twice makes the generator fail. Files marked `// XORS-MAC-ONLY` get error stubs on the legacy build.
- Never bulk-edit generated files (`compiler/assem_x86/asm_insts.cpp`). New portable .cpp go into `BB_CORE_SRCS` (`bbruntime/CMakeLists.txt`) or the `bbruntime_3d` list.
- **Xors behaviour comes from the original, not from guessing**: docs in `~/Coding/xors/original/documentation`, headers/samples in `~/Coding/xors/original`, decompilation `~/Coding/xors/code/Xors3d.c`. Never paste decompiled code into the repo. If the behaviour cannot be determined, leave it stubbed and say so (see "stubbed on purpose" below).
- **All graphics are GPU draws**; CPU pixels only for explicit Lock/ReadPixel/WritePixel. No CPU rasterizing.
- Do not use folders named `xors` (git-ignored); the Xors demos live in `examples/advanced3d`.
- Kill orphan test processes by PID. Be terse in replies (CLAUDE.md "Response style").

## Blitz language pitfalls (the compiler, not C++)
Reserved words and builtin names cannot be variables (`step`, `last`, `len`, `floor`, `view`, `Float`...); names are case-insensitive (`sea` and `SEA` clash); there is no `\` operator; variables set at main level are invisible inside functions unless `Global`; `ScaleImage` accumulates; 3D tests need `SetBuffer BackBuffer()` after `xGraphics3D`; textures are written with `SetBuffer TextureBuffer(t)` + `WritePixel` (Blitz commands) then `SetBuffer BackBuffer()`.

## Using Xors3D (compat layer)
- A program does `Include "../../xors3d/Xors3d.bb"` (wrapper copy in `xors3d/`), then `xGraphics3D w,h,depth,mode`. 76 of the 80 shipped samples compile. Object handles are 32-bit ints.
- Working: scene (cameras, lights, primitives, meshes, surfaces, brushes, textures, sprites, terrain, entity control/animation incl. `rootBone` parts, collisions, picking), 2D (images, fonts, buffers, `xLoadBuffer`), input, sound (SoLoud), file system (file times; pack files NOT), particle systems and emitters, 3D lines, Bullet physics (all 195 commands: shapes, joints, vehicles, raycasts, debug render), shaders (`xLoadFXFile`, layers, techniques, `xSetFX*`, instancing/skinning shaders), post effects (`xLoadPostEffect`, `xSetPostEffect`, `xRenderPostEffects`), render to texture (`xSetBuffer xTextureBuffer(t)` + `xRenderWorld`), multiple render targets (`xSetMRT`), `DEPTHMAP`/`DELTATIME`/`MATRIX_p*` effect inputs, six clip planes, shadows (`xInitShadows`, directional cascades, spot, point cube; `xRenderShadows` into a texture), anisotropic filtering (`xSetTextureFilter`), terrain splatting (`xTerrainSplatting`: diffuse layers then the mask on the next texture layer), debug drawing (`xDrawGrid`, `xDrawBBox`, move/rotate/scale gizmos with `xCheck*Gizmo` picking), movies (`xOpenMovie`: **MPEG-1 .mpg only**, vendored pl_mpeg, `xMovieTexture`), aspect-ratio letterbox, alpha test (`xEntityAlphaFunc/Ref`), tangents/binormals, `xFreeSurface`, `xMeshSingleSurface`, `xAntiAlias`.
- HLSL effects: SM 1 to 3 only (the translator is `gxruntime/sdl/hlsl.cpp`).
- **Stubbed (38)**: they stop the program with "Xors3D: <name> is not implemented or needs graphics". Pack files (`xMountPackFile`), streaming terrain textures (`xLoadTerrainTexture`...), extra render windows, device-lost callbacks, raw buffer pointers (`xGetMeshVB`, `xGetTextureData_`, `xGetPixels_`, `xCreateTextureFromData_`), `xMeshPrimitiveType`, `xSurfacePrimitiveType`, `xCameraCropViewport`, `xSetEntityQuaternion`, `xSaveMesh`.
- Instancing via Xors effects draws one by one; real batching is the Gfx instancing commands.

## Gfx* modern commands (bbgfxmodern.cpp, `Include "../../include/Gfx.bb"` for TONEMAP_* constants)
- MSAA: `GfxMaxSamples()`, `GfxSetSamples n`, `GfxSamples()` (also `xAntiAlias`/`xSetAntiAliasType n`/`xGetMaxAntiAlias`). The scene renders into a multisampled FBO between `begin()` and `end()` in `gxscene_gl.cpp` (`setupScene`/`seedScene`/`finishScene`).
- HDR: `GfxSetHDR 1`, `GfxSetToneMapping mode,exposure#,gamma#` (0 clamp, 1 Reinhard, 2 ACES, 3 Uncharted 2), `GfxLightIntensity light,k#` (>1 only shows in HDR). The camera should clear (an overlay camera's old picture is tone mapped again).
- Instancing: `GfxEnableInstancing mesh,capacity`, `GfxSetInstance mesh,i,x,y,z,pitch,yaw,roll,sx,sy,sz`, `GfxSetInstanceCount mesh,n`, `GfxInstanceCount(mesh)`, `GfxDisableInstancing mesh`. One draw call; the mesh entity is the template (drawn at the instances, not at its own position); shader effect layers fall back to plain drawing.
- Back end choice: `GfxSetBackend name$` (before the graphics mode), `GfxPreferredBackend$()`, `GfxBackend$()`, `GfxBackendAvailable(name$)`, env `BB_GFX_BACKEND`; precedence command > env > platform default (d3d12 Windows, metal macOS, vulkan elsewhere). Only "opengl" is implemented: the plan is an SDL3 GPU back end (D3D12/Vulkan/Metal) behind the `gx*` classes, with GL kept as fallback; a back end implements `gxScene` (virtual in the portable build; `gxruntime/gxbackend.{h,cpp}` = registry, preference, resolve; OpenGL = `gxSceneGL` in gxscene_gl.cpp, registered by `gxRegisterGLBackend`). To add one: subclass `GxBackend`, implement a `gxScene`, register it in `registry()`; the Gfx* back end commands pick it up. Mesh, light, 2D surfaces, window/present and the HLSL target are not behind the interface yet.
- GPU back ends (`gxruntime/gpu/`; Metal is the macOS default, d3d12/vulkan are opt-in; `BB_GFX_BACKEND=opengl` opts out): `BB_GFX_BACKEND=metal|d3d12|vulkan` (or `GfxSetBackend`) renders the fixed-function 3D scene through SDL3 GPU (shader `scene.hlsl`; rebuild with `tools/build_gpu_shaders_macos.sh` (+ `_windows.ps1` for DXIL) then `tools/gen_gpu_shaders.py`). Stage 2: the GPU back end owns the window (no OpenGL context), canvases are SDL_GPUTexture (GxNativeSurface::gpuObj), 2D ops go through `gx2d::Ops` (gx2d_gpu.cpp, gx2d.hlsl), presentation in gpu_present.cpp; without a showable window it runs headless. Not yet: shader effects, post effects, MRT, shadows, MSAA, HDR. `tests/gpu_parity.txt` lists the tests that must match OpenGL on each GPU API (runner step `gpu`).
- Not possible with macOS/Windows parity: compute, geometry, tessellation shaders (macOS GL stops at 4.1). SM4/5 HLSL is not translated.
- Add a command: write the static function, register in the module's `*_link` (signature string like `"%GfxSamples"`, `"GfxSetSamples%samples"`, `#` float, `$` string; a leading type char is the return type), declare/call the `*_link` in `bbxors3d.cpp` under `#ifndef BB_LEGACY_WIN32`, add the .cpp to the CMake list, rebuild, add a blitzcc test and a demo line, update README/STATUS.

## Voxel and terrain engine (Vox*, bbvoxel.cpp; full guide in VOXEL.md)
- `w=VoxCreateWorld(mode,...)`: **mode 0 cubes** (blocks, atlas texture), **1 smooth** (density + material, surface nets), more modes in VOXEL.md; `VoxSetScale`, `VoxSetLOD` (levels of detail with skirts), `VoxSetMeshing 1` (greedy), `VoxSetAO`, `VoxSetLighting`/`VoxSetSun` (sky and block light, dynamic), shaders via `VoxSetEffect` (`examples/voxel/voxel.fx`, `water.fx`).
- Blocks: `VoxDefineBlock` + `VoxBlock*` (shapes: boxes, stairs, crosses, liquids, transparent, face tiles; `VoxBlockLayer` for the companion block layer over smooth terrain). Edit: `VoxSetBlock`/`VoxGetBlock`, `VoxFillBox`, `VoxSetDensity`; `VoxUpdate`/`VoxFlush` rebuild dirty sections.
- Queries: `VoxPick`/`VoxRaycast` + `VoxHit*`, collision `VoxMoveBox` + `VoxMoveHit/X/Y/Z/Ground`, `VoxBoxFree`, `VoxHeight`.
- Generation: noise objects (`VoxNoiseNew/Set/Sample2D/3D`), biomes (`VoxBiomeNew/Set/Preset/Noise`, `VoxGenAddBiome`, `VoxGenClimate`, `VoxGenSet`, `VoxGenerate`; biomes are several chunks wide). Streaming/infinite worlds: `VoxStream`, `VoxNextRequest(w)` loop, `VoxChunkDone`, `VoxUnloadChunk`. Persistence: `VoxSave/VoxLoad`, `VoxSaveChunk/VoxLoadChunk` (VOX3 format).
- Demos: `examples/voxel/world.bb` (endless world with persistence, day/night, dig/build, cubes or smooth), `modes.bb`, `biomes.bb` (ten terrain types), `terrain.bb`, `lit_landscape.bb`. Collision for smooth terrain samples the density field (`smoothSweep`).
- Absent: fluid flow/block updates, mobs, coloured light, packed vertices, rotated non-cube shapes, caves/structures generators.

## Examples to copy from (`examples/`)
`advanced3d/scene.bb` (scene tour), `effects.bb` (shader, post, render to texture, aniso, clip), `physics.bb`, `media.bb` (particles, movie, 2D, sound), `tools.bb` (grid/bbox/gizmos/lines/splatting), `modern.bb` (MSAA/HDR/instancing), `shadows/shadows.bb`, `voxel/*.bb`. All end with `BB_DEMO_FRAMES`. Write new examples the same way: `Include "../demo.bbi"`, loop `While Not DemoDone()`, so the smoke test covers them on both platforms.

## Known behaviours worth remembering
- Several cameras: lights are re-snapshotted per camera in `setViewMatrix` (fixed bug); a second camera with the default full-screen viewport draws over the first.
- `xCreateTexture(...)` as a render target needs a camera viewport that matches the texture size.
- `xCameraClipPlane cam,index,enabled,a,b,c,d`; `xPSystem*` positions go on the emitter entity, not the system.
- GPU back ends (`BB_GFX_BACKEND=metal|vulkan|d3d12`, experimental) now cover post effects, float targets, MRT, DEPTHMAP, shadows, MSAA, HDR and effect instancing on Metal; `examples/advanced3d/showcase.bb` tours the features. `xEntityTexture` ignores a null texture handle.
- Still open: networking (ENet shim in `darrengame/`, not part of this port's feature list yet) is deferred.
