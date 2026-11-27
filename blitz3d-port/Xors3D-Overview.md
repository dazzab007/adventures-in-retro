# Xors3D compatibility overview

996 of 1034 commands implemented. A command that is not implemented stops the program with an error naming it.

| Section | Implemented | Page |
|---|---|---|
| 3dlines | 20 / 20 | [Xors3D-3dlines](Xors3D-3dlines.md) |
| Brushes | 19 / 19 | [Xors3D-Brushes](Xors3D-Brushes.md) |
| Cameras | 20 / 21 | [Xors3D-Cameras](Xors3D-Cameras.md) |
| Collisions | 19 / 19 | [Xors3D-Collisions](Xors3D-Collisions.md) |
| Constants | 2 / 3 | [Xors3D-Constants](Xors3D-Constants.md) |
| Effects | 65 / 65 | [Xors3D-Effects](Xors3D-Effects.md) |
| Emitters | 10 / 10 | [Xors3D-Emitters](Xors3D-Emitters.md) |
| Entity animation | 11 / 11 | [Xors3D-Entity-animation](Xors3D-Entity-animation.md) |
| Entity control | 30 / 31 | [Xors3D-Entity-control](Xors3D-Entity-control.md) |
| Entity movement | 8 / 8 | [Xors3D-Entity-movement](Xors3D-Entity-movement.md) |
| Entity state | 31 / 31 | [Xors3D-Entity-state](Xors3D-Entity-state.md) |
| Filesystems | 34 / 36 | [Xors3D-Filesystems](Xors3D-Filesystems.md) |
| Fonts | 8 / 8 | [Xors3D-Fonts](Xors3D-Fonts.md) |
| Graphics | 100 / 111 | [Xors3D-Graphics](Xors3D-Graphics.md) |
| Images | 33 / 33 | [Xors3D-Images](Xors3D-Images.md) |
| Inputs | 19 / 19 | [Xors3D-Inputs](Xors3D-Inputs.md) |
| Joysticks | 21 / 21 | [Xors3D-Joysticks](Xors3D-Joysticks.md) |
| Lights | 7 / 7 | [Xors3D-Lights](Xors3D-Lights.md) |
| Logging | 13 / 13 | [Xors3D-Logging](Xors3D-Logging.md) |
| Meshes | 32 / 40 | [Xors3D-Meshes](Xors3D-Meshes.md) |
| Particles | 28 / 28 | [Xors3D-Particles](Xors3D-Particles.md) |
| Physics | 195 / 195 | [Xors3D-Physics](Xors3D-Physics.md) |
| Posteffects | 11 / 11 | [Xors3D-Posteffects](Xors3D-Posteffects.md) |
| Psystems | 76 / 76 | [Xors3D-Psystems](Xors3D-Psystems.md) |
| Raypicks | 13 / 13 | [Xors3D-Raypicks](Xors3D-Raypicks.md) |
| Shadows | 12 / 12 | [Xors3D-Shadows](Xors3D-Shadows.md) |
| Sounds | 20 / 20 | [Xors3D-Sounds](Xors3D-Sounds.md) |
| Sprites | 6 / 6 | [Xors3D-Sprites](Xors3D-Sprites.md) |
| Surfaces | 44 / 46 | [Xors3D-Surfaces](Xors3D-Surfaces.md) |
| Sysinfos | 23 / 23 | [Xors3D-Sysinfos](Xors3D-Sysinfos.md) |
| Terrains | 11 / 17 | [Xors3D-Terrains](Xors3D-Terrains.md) |
| Textures | 28 / 34 | [Xors3D-Textures](Xors3D-Textures.md) |
| Transforms | 10 / 10 | [Xors3D-Transforms](Xors3D-Transforms.md) |
| Videos | 12 / 12 | [Xors3D-Videos](Xors3D-Videos.md) |
| Worlds | 5 / 5 | [Xors3D-Worlds](Xors3D-Worlds.md) |

## Not implemented (38)

`xCameraCropViewport`, `xGetFunctionAddress`, `xSetEntityQuaternion`, `xMountPackFile`, `xUnmountPackFile`, `xSetRenderWindow`, `xSetTopWindow`, `xDestroyRenderWindow`, `xGetPixels`, `xGetDevice`, `xReleaseGraphics`, `xGetRenderWindow`, `xAppWindowFrame`, `xAddDeviceLostCallback`, `xDeleteDeviceLostCallback`, `xDeinit`, `xGetMeshVB`, `xGetMeshIB`, `xGetMeshVBSize`, `xGetMeshIBSize`, `xDeleteMeshVB`, `xDeleteMeshIB`, `xSaveMesh`, `xMeshPrimitiveType`, `xSetSurfaceFrustumSphere`, `xSurfacePrimitiveType`, `xLoadTerrainTexture`, `xFreeTerrainTexture`, `xTerrainTextureLightmap`, `xTerrainTexture`, `xTerrainViewZone`, `xTerrainLODs`, `xCreateTextureFromData`, `xGetTextureData`, `xGetTextureDataPitch`, `xGetTextureSurface`, `xSetTextureFlags`, `xTextureCounter`

Differences from the original and the notes on what was decided are in the repository file `xors3d/STATUS.md`.
