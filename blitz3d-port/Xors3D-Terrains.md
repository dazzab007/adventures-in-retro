# Xors3D commands: Terrains

11 of 17 implemented.

Signatures are the user-level ones from `xors3d/Xors3d.bb` (defaults after `=`). Types: `%` integer, `#` float, `$` string. Object handles are integers.

| Command | Status |
|---|---|
| `xCreateTerrain%(size%, parent% = 0)` | implemented |
| `xFreeTerrainTexture(texture%)` | not implemented (stops the program with an error) |
| `xLoadTerrain%(path$, parent% = 0)` | implemented |
| `xLoadTerrainTexture%(path$)` | not implemented (stops the program with an error) |
| `xModifyTerrain(terrain%, x%, y%, height#, realtime% = false)` | implemented |
| `xTerrainDetail(terrain%, detail%)` | implemented |
| `xTerrainHeight#(terrain%, x%, y%)` | implemented |
| `xTerrainLODs(lodsCount%)` | not implemented (stops the program with an error) |
| `xTerrainShading(terrain%, state% = false)` | implemented |
| `xTerrainSize%(terrain%)` | implemented |
| `xTerrainSplatting(terrain%, state%)` | implemented |
| `xTerrainTexture(terrain%, texture%)` | not implemented (stops the program with an error) |
| `xTerrainTextureLightmap(texture%, state%)` | not implemented (stops the program with an error) |
| `xTerrainViewZone(terrain%, viewZone%, texturingZone% = -1)` | not implemented (stops the program with an error) |
| `xTerrainX#(terrain%, x#, y#, z#)` | implemented |
| `xTerrainY#(terrain%, x#, y#, z#)` | implemented |
| `xTerrainZ#(terrain%, x#, y#, z#)` | implemented |
