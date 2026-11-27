# Xors3D commands: Graphics

100 of 111 implemented.

Signatures are the user-level ones from `xors3d/Xors3d.bb` (defaults after `=`). Types: `%` integer, `#` float, `$` string. Object handles are integers.

| Command | Status |
|---|---|
| `xAddDeviceLostCallback(func%)` | not implemented (stops the program with an error) |
| `xAmbientLight(red%, green%, blue%, world% = 0)` | implemented |
| `xAntiAlias(state%)` | implemented |
| `xAppTitle(title$)` | implemented |
| `xAppWindowFrame(state%)` | not implemented (stops the program with an error) |
| `xBackBuffer%()` | implemented |
| `xBufferHeight%(buffer% = 0)` | implemented |
| `xBufferWidth%(buffer% = 0)` | implemented |
| `xCaptureWorld()` | implemented |
| `xCatchTimestamp%()` | implemented |
| `xCheckMovementGizmo%(x#, y#, z#, camera%, mx%, my%)` | implemented |
| `xCheckRotationGizmo%(x#, y#, z#, camera%, mx%, my%)` | implemented |
| `xCheckScaleGizmo%(x#, y#, z#, camera%, mx%, my%)` | implemented |
| `xClearWorld(entities% = true, brushes% = true, textures% = true)` | implemented |
| `xCls()` | implemented |
| `xClsColor(red%, green%, blue%, alpha% = 255)` | implemented |
| `xColor(red%, green%, blue%, alpha% = 255)` | implemented |
| `xColorAlpha%()` | implemented |
| `xColorBlue%()` | implemented |
| `xColorGreen%()` | implemented |
| `xColorRed%()` | implemented |
| `xCopyPixel(sx%, sy%, sourceBuffer%, dx%, dy%, destinationBuffer%)` | implemented |
| `xCopyPixelFast(sx%, sy%, sourceBuffer%, dx%, dy%, destinationBuffer%)` | implemented |
| `xCopyRect(sx%, sy%, sw%, sh%, dx%, dy%, sourceBuffer%, destinationBuffer%)` | implemented |
| `xCountGfxModes%()` | implemented |
| `xCreateDSS(width%, height%)` | implemented |
| `xDeinit()` | not implemented (stops the program with an error) |
| `xDeleteDeviceLostCallback(func%)` | not implemented (stops the program with an error) |
| `xDeleteDSS()` | implemented |
| `xDeltaTime%(fromInit% = false)` | implemented |
| `xDeltaValue#(value#, time% = 0)` | implemented |
| `xDestroyRenderWindow()` | not implemented (stops the program with an error) |
| `xDIPCounter%()` | implemented |
| `xDither(state%)` | implemented |
| `xDrawBBox(draw%, zOn%, red%, green%, blue%, alpha%)` | implemented |
| `xDrawGrid(x#, z#, gridSize%, range%)` | implemented |
| `xDrawMovementGizmo(x#, y#, z#, selectMask% = 0)` | implemented |
| `xDrawRotationGizmo(x#, y#, z#, selectMask% = 0, pitch# = 0.0, yaw# = 0.0, roll# = 0.0)` | implemented |
| `xDrawScaleGizmo(x#, y#, z#, selectMask% = 0, sx# = 1.0, sy# = 1.0, sz# = 1.0)` | implemented |
| `xEntityRendered%()` | implemented |
| `xFlip()` | implemented |
| `xGetColor%(x%, y%)` | implemented |
| `xGetCurrentBuffer%()` | implemented |
| `xGetDevice%()` | not implemented (stops the program with an error) |
| `xGetElapsedTime#(timeStamp%)` | implemented |
| `xGetEngineSetting$(parameter$)` | implemented |
| `xGetFPS%()` | implemented |
| `xGetMaxAntiAlias%()` | implemented |
| `xGetMaxPixelShaderVersion%()` | implemented |
| `xGetMaxTextureFiltering%()` | implemented |
| `xGetMaxVertexShaderVersion%()` | implemented |
| `xGetNumberRT%()` | implemented |
| `xGetPixels%(buffer% = -1)` | not implemented (stops the program with an error) |
| `xGetRenderWindow%()` | not implemented (stops the program with an error) |
| `xGetShaderLayer%()` | implemented |
| `xGfxModeDepth%(mode%)` | implemented |
| `xGfxModeExists%(width%, height%, depth%)` | implemented |
| `xGfxModeHeight%(mode%)` | implemented |
| `xGfxModeWidth%(mode%)` | implemented |
| `xGraphics3D(width% = 1024, height% = 768, depth% = 0, mode% = 0, vsync% = 1)` | implemented |
| `xGraphicsAspectRatio(aspectRatio#)` | implemented |
| `xGraphicsBorderColor(red%, green%, blue%)` | implemented |
| `xGraphicsBuffer%()` | implemented |
| `xGraphicsDepth%()` | implemented |
| `xGraphicsHeight%(isVirtual% = true)` | implemented |
| `xGraphicsWidth%(isVirtual% = true)` | implemented |
| `xGridColor(centerRed%, centerGreen%, centerBlue%, gridRed%, gridGreen%, gridBlue%)` | implemented |
| `xHidePointer()` | implemented |
| `xHWInstancingAvailable%()` | implemented |
| `xKey(key$)` | implemented |
| `xLine(x1%, y1%, x2%, y2%)` | implemented |
| `xLoadBuffer(buffer%, path$)` | implemented |
| `xLockBuffer(buffer% = 0)` | implemented |
| `xMaxClipPlanes%()` | implemented |
| `xMillisecs%()` | implemented |
| `xOrigin(x%, y%)` | implemented |
| `xOval(x%, y%, width%, height%, solid% = false)` | implemented |
| `xReadPixel%(x%, y%, buffer% = 0)` | implemented |
| `xReadPixelFast%(x%, y%, buffer% = -1)` | implemented |
| `xRect(x%, y%, width%, height%, solid% = false)` | implemented |
| `xRectsOverlap%(x1%, y1%, width1%, height1%, x2%, y2%, width2%, height2%)` | implemented |
| `xReleaseGraphics()` | not implemented (stops the program with an error) |
| `xRenderEntity(camera%, entity%, tween# = 1.0)` | implemented |
| `xRenderWorld(tween# = 1.0, renderShadows% = false)` | implemented |
| `xSaveBuffer(buffer%, path$)` | implemented |
| `xSetAntiAliasType(typeID%)` | implemented |
| `xSetAutoTB(flag%)` | implemented |
| `xSetBuffer(buffer% = 0)` | implemented |
| `xSetEngineSetting(parameter$, value$)` | implemented |
| `xSetMRT(buffer%, frame%, index%)` | implemented |
| `xSetRenderWindow(window%)` | not implemented (stops the program with an error) |
| `xSetShaderLayer(layer%)` | implemented |
| `xSetSkinningMethod(skinMethod%)` | implemented |
| `xSetTextureFiltering(filter%)` | implemented |
| `xSetTopWindow(window%)` | not implemented (stops the program with an error) |
| `xSetWND(window%)` | implemented |
| `xShaderInstancingAvailable%()` | implemented |
| `xShowPointer()` | implemented |
| `xStretchBackBuffer(texture%, x%, y%, width%, height%, filter%)` | implemented |
| `xStretchRect(texture1%, x1%, y1%, width1%, height1%, texture2%, x2%, y2%, width2%, height2%, filter%)` | implemented |
| `xSurfRendered%()` | implemented |
| `xTextureBuffer%(texture%, frame% = 0)` | implemented |
| `xTrisRendered%()` | implemented |
| `xUnlockBuffer(buffer% = 0)` | implemented |
| `xUnSetMRT()` | implemented |
| `xUpdateWorld(speed# = 1.0)` | implemented |
| `xViewport(x%, y%, width%, height%)` | implemented |
| `xWinMessage%(message$)` | implemented |
| `xWireframe(state%)` | implemented |
| `xWritePixel(x%, y%, argb%, buffer% = 0)` | implemented |
| `xWritePixelFast(x%, y%, argb%, buffer% = -1)` | implemented |
