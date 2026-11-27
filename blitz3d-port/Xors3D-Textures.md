# Xors3D commands: Textures

28 of 34 implemented.

Signatures are the user-level ones from `xors3d/Xors3d.bb` (defaults after `=`). Types: `%` integer, `#` float, `$` string. Object handles are integers.

| Command | Status |
|---|---|
| `xClearTextureFilters()` | implemented |
| `xCreateTexture%(width%, height%, flags% = 9, frames% = 1)` | implemented |
| `xCreateTextureFromData%(pixelsData%, width%, height%, flags% = 9, frames% = 1)` | not implemented (stops the program with an error) |
| `xFreeTexture(texture%)` | implemented |
| `xGetCubeFace%(texture%)` | implemented |
| `xGetCubeMode%(texture%)` | implemented |
| `xGetTextureAngle#(texture%)` | implemented |
| `xGetTextureBlend%(texture%)` | implemented |
| `xGetTextureCoords%(texture%)` | implemented |
| `xGetTextureData%(texture%, frame% = 0)` | not implemented (stops the program with an error) |
| `xGetTextureDataPitch%(texture%, frame% = 0)` | not implemented (stops the program with an error) |
| `xGetTextureFlags%(texture%)` | implemented |
| `xGetTextureFrames%(texture%)` | implemented |
| `xGetTextureScaleX#(texture%)` | implemented |
| `xGetTextureScaleY#(texture%)` | implemented |
| `xGetTextureSurface%(texture%, frame% = 0)` | not implemented (stops the program with an error) |
| `xGetTextureX#(texture%)` | implemented |
| `xGetTextureY#(texture%)` | implemented |
| `xLoadAnimTexture%(path$, flags%, width%, height%, startFrame%, frames%)` | implemented |
| `xLoadTexture%(path$, flags% = 9)` | implemented |
| `xPositionTexture(texture%, x#, y#)` | implemented |
| `xRotateTexture(texture%, angle#)` | implemented |
| `xScaleTexture(texture%, x#, y#)` | implemented |
| `xSetCubeFace(texture%, face%)` | implemented |
| `xSetCubeMode(texture%, mode%)` | implemented |
| `xSetTextureFilter(texture%, mode%)` | implemented |
| `xSetTextureFlags(texture%, flags%)` | not implemented (stops the program with an error) |
| `xTextureBlend(texture%, blend%)` | implemented |
| `xTextureCoords(texture%, coords%)` | implemented |
| `xTextureCounter%(texture%)` | not implemented (stops the program with an error) |
| `xTextureFilter(matchText$, flags%)` | implemented |
| `xTextureHeight%(texture%)` | implemented |
| `xTextureName$(texture%)` | implemented |
| `xTextureWidth%(texture%)` | implemented |
