# Xors3D commands: Surfaces

44 of 46 implemented.

Signatures are the user-level ones from `xors3d/Xors3d.bb` (defaults after `=`). Types: `%` integer, `#` float, `$` string. Object handles are integers.

| Command | Status |
|---|---|
| `xAddTriangle%(surface%, v0%, v1%, v2%)` | implemented |
| `xAddVertex%(surface%, x#, y#, z#, u# = 0.0, v# = 0.0, w# = 0.0)` | implemented |
| `xClearSurface(surface%, vertices% = true, triangles% = true)` | implemented |
| `xCountTriangles%(surface%)` | implemented |
| `xCountVertices%(surface%)` | implemented |
| `xCreateSurface%(entity%, brush% = 0, dynamic% = false)` | implemented |
| `xFreeSurface(surface%)` | implemented |
| `xGetSurfaceBrush%(surface%)` | implemented |
| `xGetSurfaceTexture%(surface%, index% = 0)` | implemented |
| `xPaintSurface(surface%, brush%)` | implemented |
| `xSetSurfaceFrustumSphere(surface%, x#, y#, z#, radii#)` | not implemented (stops the program with an error) |
| `xSurfaceAlpha(surface%, alpha#)` | implemented |
| `xSurfaceAlphaFunc(surface%, alphaFunc%)` | implemented |
| `xSurfaceAlphaRef(surface%, alphaRef%)` | implemented |
| `xSurfaceBlend(surface%, blendMode%)` | implemented |
| `xSurfaceColor(surface%, red%, green%, blue%)` | implemented |
| `xSurfaceFX(surface%, fxFlags%)` | implemented |
| `xSurfacePrimitiveType(surface%, ptype%)` | not implemented (stops the program with an error) |
| `xSurfaceShininess(surface%, shininess#)` | implemented |
| `xSurfaceTexture(surface%, texture%, frame%, index%)` | implemented |
| `xTriangleVertex%(surface%, triangle%, corner%)` | implemented |
| `xVertexAlpha#(surface%, vertex%)` | implemented |
| `xVertexBinormal(surface%, vertex%, x#, y#, z#)` | implemented |
| `xVertexBlue#(surface%, vertex%)` | implemented |
| `xVertexBX#(surface%, vertex%)` | implemented |
| `xVertexBY#(surface%, vertex%)` | implemented |
| `xVertexBZ#(surface%, vertex%)` | implemented |
| `xVertexColor(surface%, vertex%, red%, green%, blue%, alpha# = 1.0)` | implemented |
| `xVertexCoords(surface%, vertex%, x#, y#, z#)` | implemented |
| `xVertexGreen#(surface%, vertex%)` | implemented |
| `xVertexNormal(surface%, vertex%, x#, y#, z#)` | implemented |
| `xVertexNX#(surface%, vertex%)` | implemented |
| `xVertexNY#(surface%, vertex%)` | implemented |
| `xVertexNZ#(surface%, vertex%)` | implemented |
| `xVertexRed#(surface%, vertex%)` | implemented |
| `xVertexTangent(surface%, vertex%, x#, y#, z#)` | implemented |
| `xVertexTexCoords(surface%, vertex%, u#, v#, w# = 1.0, textureSet% = 0)` | implemented |
| `xVertexTX#(surface%, vertex%)` | implemented |
| `xVertexTY#(surface%, vertex%)` | implemented |
| `xVertexTZ#(surface%, vertex%)` | implemented |
| `xVertexU#(surface%, vertex%, textureSet% = 0)` | implemented |
| `xVertexV#(surface%, vertex%, textureSet% = 0)` | implemented |
| `xVertexW#(surface%, vertex%, textureSet% = 0)` | implemented |
| `xVertexX#(surface%, vertex%)` | implemented |
| `xVertexY#(surface%, vertex%)` | implemented |
| `xVertexZ#(surface%, vertex%)` | implemented |
