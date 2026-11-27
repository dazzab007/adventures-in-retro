# Xors3D commands: 3dlines

20 of 20 implemented.

Signatures are the user-level ones from `xors3d/Xors3d.bb` (defaults after `=`). Types: `%` integer, `#` float, `$` string. Object handles are integers.

| Command | Status |
|---|---|
| `xClearLine3D(line3d%)` | implemented |
| `xCreateLine3D%(fromX#, fromY#, fromZ#, toX#, toY#, toZ#, red% = 255, green% = 255, blue% = 255, alpha% = 255, useZBuffer% = true)` | implemented |
| `xDeleteLine3DNode(line3d%, index%)` | implemented |
| `xGetLine3DUseZBuffer%(line3d%)` | implemented |
| `xLine3DAddNode(line3d%, x#, y#, z#, isGlobal% = false)` | implemented |
| `xLine3DAlpha%(line3d%)` | implemented |
| `xLine3DBlue%(line3d%)` | implemented |
| `xLine3DColor(line3d%, red%, green%, blue%, alpha%)` | implemented |
| `xLine3DGreen%(line3d%)` | implemented |
| `xLine3DNodePosition(line3d%, index%, x#, y#, z#, isGlobal% = false)` | implemented |
| `xLine3DNodesCount%(line3d%)` | implemented |
| `xLine3DNodeX#(line3d%, index%, isGlobal% = false)` | implemented |
| `xLine3DNodeY#(line3d%, index%, isGlobal% = false)` | implemented |
| `xLine3DNodeZ#(line3d%, index%, isGlobal% = false)` | implemented |
| `xLine3DOrigin(line3d%, x#, y#, z#, isGlobal% = false)` | implemented |
| `xLine3DOriginX#(line3d%, isGlobal% = false)` | implemented |
| `xLine3DOriginY#(line3d%, isGlobal% = false)` | implemented |
| `xLine3DOriginZ#(line3d%, isGlobal% = false)` | implemented |
| `xLine3DRed%(line3d%)` | implemented |
| `xLine3DUseZBuffer(line3d%, state%)` | implemented |
