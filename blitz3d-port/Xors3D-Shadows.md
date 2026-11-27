# Xors3D commands: Shadows

12 of 12 implemented.

Signatures are the user-level ones from `xors3d/Xors3d.bb` (defaults after `=`). Types: `%` integer, `#` float, `$` string. Object handles are integers.

| Command | Status |
|---|---|
| `xCameraDisableShadows(camera%)` | implemented |
| `xCameraEnableShadows(camera%)` | implemented |
| `xEntityCastShadows(entity%, light%, state%)` | implemented |
| `xEntityIsCaster%(entity%, light%)` | implemented |
| `xEntityIsReceiver%(entity%, light%)` | implemented |
| `xEntityReceiveShadows(entity%, light%, state%)` | implemented |
| `xInitShadows%(dirSize%, spotSize%, pointSize%)` | implemented |
| `xRenderShadows(mainCamera%, texture%)` | implemented |
| `xSetShadowParams(splitPlanes% = 4, splitLambda# = 0.95, useOrtho% = true, lightDist# = 300.0)` | implemented |
| `xSetShadowsBlur(blurLevel%)` | implemented |
| `xSetShadowShader(path$)` | implemented |
| `xShadowPriority(priority%)` | implemented |
