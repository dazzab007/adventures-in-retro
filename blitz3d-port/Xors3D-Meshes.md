# Xors3D commands: Meshes

32 of 40 implemented.

Signatures are the user-level ones from `xors3d/Xors3d.bb` (defaults after `=`). Types: `%` integer, `#` float, `$` string. Object handles are integers.

| Command | Status |
|---|---|
| `xAddMesh(source%, destination%)` | implemented |
| `xCopyMesh%(entity%, parent% = 0)` | implemented |
| `xCountSurfaces%(entity%)` | implemented |
| `xCreateCone%(segments% = 16, solid% = true, parent% = 0)` | implemented |
| `xCreateCube%(parent% = 0)` | implemented |
| `xCreateCylinder%(segments% = 16, solid% = true, parent% = 0)` | implemented |
| `xCreateMesh%(parent% = 0)` | implemented |
| `xCreatePivot%(parent% = 0)` | implemented |
| `xCreatePoly%(sides% = 0, parent% = 0)` | implemented |
| `xCreateSphere%(segments% = 16, parent% = 0)` | implemented |
| `xCreateTorus%(segments% = 16, R# = 1.0, r_tube# = 0.025, parent% = 0)` | implemented |
| `xDeleteMeshIB(entity%)` | not implemented (stops the program with an error) |
| `xDeleteMeshVB(entity%)` | not implemented (stops the program with an error) |
| `xFindSurface%(entity%, brush%)` | implemented |
| `xFitMesh(entity%, x#, y#, z#, width#, height#, depth#, uniform% = false)` | implemented |
| `xFlipMesh(entity%)` | implemented |
| `xGetMeshIB%(entity%)` | not implemented (stops the program with an error) |
| `xGetMeshIBSize%(entity%)` | not implemented (stops the program with an error) |
| `xGetMeshVB%(entity%)` | not implemented (stops the program with an error) |
| `xGetMeshVBSize%(entity%)` | not implemented (stops the program with an error) |
| `xGetSurface%(entity%, index%)` | implemented |
| `xLightMesh(entity%, red%, green%, blue%, range# = 0.0, lightX# = 0.0, lightY# = 0.0, lightZ# = 0.0)` | implemented |
| `xLoadAnimMesh%(path$, parent% = 0)` | implemented |
| `xLoadMesh%(path$, parent% = 0)` | implemented |
| `xLoadMeshWithChild%(path$, parent% = 0)` | implemented |
| `xMeshDepth#(entity%, recursive% = false)` | implemented |
| `xMeshesBBIntersect%(entity1%, entity2%)` | implemented |
| `xMeshesIntersect%(entity1%, entity2%)` | implemented |
| `xMeshHeight#(entity%, recursive% = false)` | implemented |
| `xMeshPrimitiveType(entity%, ptype%)` | not implemented (stops the program with an error) |
| `xMeshSingleSurface(entity%)` | implemented |
| `xMeshWidth#(entity%, recursive% = false)` | implemented |
| `xPaintMesh(entity%, brush%)` | implemented |
| `xPositionMesh(entity%, x#, y#, z#)` | implemented |
| `xRotateMesh(entity%, x#, y#, z#)` | implemented |
| `xSaveMesh%(entity%, path$)` | not implemented (stops the program with an error) |
| `xScaleMesh(entity%, x#, y#, z#)` | implemented |
| `xUpdateN(entity%)` | implemented |
| `xUpdateNormals(entity%)` | implemented |
| `xUpdateTB(entity%)` | implemented |
