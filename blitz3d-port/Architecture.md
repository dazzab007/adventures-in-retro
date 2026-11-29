# Architecture

How a BASIC program reaches the screen.

```mermaid
flowchart TD
  src["BASIC source (.bb)"] --> cc["blitzcc: parser, x86-64 codegen, linker (code mapped and run in process)"]
  cc --> rt
  subgraph rt["Command layers (bbruntime/)"]
    direction LR
    b3d["Blitz3D core"]
    xors["Xors3D layer<br/>996 of 1034"]
    gfx["Gfx* modern<br/>MSAA, HDR, instancing"]
    vox["Vox* voxels"]
    asset["Models, animation, PBR<br/>glTF / FBX (asset/)"]
    phys["Physics (Bullet)"]
    aud["Audio (SoLoud)"]
    net["Network (ENet)"]
  end
  rt --> sg["Scene graph (blitz3d/): entities, cameras, lights, meshes, loaders"]
  sg --> gx["Graphics interface (gxruntime/): gxScene, gxMesh, gxCanvas, gxfx"]
  reg["Back end registry"] -. selects .-> gx
  gx --> gl["OpenGL 3.3<br/>reference and fallback"]
  gx --> gpu
  subgraph gpu["SDL3 GPU (gxruntime/gpu/)"]
    direction LR
    metal["Metal (MSL)"]
    vk["Vulkan (SPIR-V)"]
    d3d["Direct3D 12 (DXIL)"]
  end
  sg -. shared .-> legacy["32-bit legacy build: Direct3D 7, unchanged"]
  gl --> sdl["Platform: SDL3 window, input, timer<br/>macOS Intel (Clang), Windows x64 (MSVC)"]
  gpu --> sdl
```

## Layers

1. **Compiler** (`compiler/`, `linker/`, `blitz/`): `blitzcc` compiles BASIC to x86-64 and runs it in process. Object handles are 32-bit integers.
2. **Command layers** (`bbruntime/`): Blitz3D core commands, the Xors3D compatibility layer, modern `Gfx*` commands, the `Vox*` voxel engine, Bullet physics, SoLoud audio and the ENet shim.
3. **Scene graph** (`blitz3d/`): entities, cameras, lights, meshes and loaders. It reaches graphics only through the `gx*` classes and is also compiled into the 32-bit legacy build.
4. **Graphics interface** (`gxruntime/`): `gxScene` is virtual in the portable build. 2D drawing, shader effects (D3D9 HLSL translated at run time), post effects, shadows, MSAA and HDR live behind it.
5. **Back ends**: OpenGL 3.3 (`gxruntime/sdl/`) and the SDL3 GPU back ends Metal, Vulkan and Direct3D 12 (`gxruntime/gpu/`). A failed GPU device falls back to OpenGL.
6. **Platform**: SDL3 for window, events, input, timer and presentation.

## Choosing the back end

Highest priority first:

1. `GfxSetBackend "metal"` (also `"opengl"`, `"vulkan"`, `"d3d12"`), called before `Graphics3D`. `GfxBackend$()` returns the one in use.
2. Environment variable `BB_GFX_BACKEND=metal|opengl|vulkan|d3d12`.
3. Platform default: Metal on macOS, OpenGL on Windows and Linux.

## Shaders

HLSL sources in `gxruntime/gpu/` build to SPIR-V and MSL (`tools/build_gpu_shaders_macos.sh`) and DXIL (`tools/build_gpu_shaders_windows.ps1`). `tools/gen_gpu_shaders.py` embeds them in `gpu_shaders.cpp`. `tests/gpu_parity.txt` lists the tests that must match OpenGL on each GPU API.
