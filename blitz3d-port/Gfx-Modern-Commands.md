# Modern rendering commands (Gfx*)

MSAA, HDR with tone mapping, hardware instancing and graphics back end selection. Constants (`TONEMAP_*`) are in `include/Gfx.bb`. Not on the 32-bit Direct3D build.

```
 Modern rendering commands (the Gfx* family): multisample anti-aliasing and high dynamic range with tone mapping, for Blitz3D and Xors3D programs alike.
 Not on the 32-bit Direct3D build.
   GfxMaxSamples()                      the most samples per pixel the graphics card supports (1 = none)
   GfxSetSamples samples                2, 4, 8 or 16 multisamples for the 3D scene (1 turns it off); takes effect from the next RenderWorld
   GfxSamples()                         the samples now
   GfxSetHDR on                         render the 3D scene in 16 bit floating point: lights and colours may exceed 1.0 (see GfxLightIntensity), the picture
                                        is tone mapped into the 8 bit screen at the end of RenderWorld. The camera must clear (the default).
   GfxHDR()                             1 when HDR is on
   GfxSetToneMapping mode,exposure#,gamma#    mode 0 clamp, 1 Reinhard, 2 ACES, 3 Uncharted 2; exposure multiplies the light before the curve (1 = none);
                                        gamma is applied after it (2.2 = sRGB-like display curve, 1 = none)
   GfxLightIntensity light,k#           a light's colour (LightColor) times k: 1 as set, 4 four times brighter. Only HDR shows more than 1.
   Graphics back end (the API the engine draws with): the choice is "d3d12", "vulkan", "metal", "opengl" or "auto" (the default for the platform:
   d3d12 on Windows, metal on macOS, vulkan elsewhere). Only "opengl" exists in this build so far; the others are accepted so programs written now keep working
   when those back ends arrive, and then run on the nearest available one.
   GfxSetBackend name$                  the preferred back end; call it before xGraphics3D / Graphics3D. Order of precedence: this command, the environment
                                        variable BB_GFX_BACKEND, the platform default. An unknown name is a runtime error.
   GfxPreferredBackend$()               what was asked for ("auto" resolved to the platform default)
   GfxBackend$()                        the back end actually in use (what the program really runs on)
   GfxBackendAvailable(name$)           1 when this build can run that back end
   Hardware instancing: one mesh drawn many times in ONE draw call (grass, trees, crowds, voxel decorations). The mesh entity becomes the template: it is drawn
   at each instance's transform instead of its own position (its brush, texture, colour and alpha apply to all). Shader effect layers draw it normally (not instanced).
   GfxEnableInstancing mesh,capacity    start instancing the mesh with room for capacity instances (count 0)
   GfxSetInstance mesh,index,x#,y#,z#,pitch#,yaw#,roll#,sx#,sy#,sz#     place instance index (0..capacity-1) in the world
   GfxSetInstanceCount mesh,n           how many of the instances are drawn (0..capacity)
   GfxInstanceCount(mesh)               the count now (0 when not instancing)
   GfxDisableInstancing mesh            the mesh is an ordinary entity again
```

See also the demo `examples/advanced3d/modern.bb`.
