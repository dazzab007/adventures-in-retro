# Xors3D commands: Cameras

20 of 21 implemented.

Signatures are the user-level ones from `xors3d/Xors3d.bb` (defaults after `=`). Types: `%` integer, `#` float, `$` string. Object handles are integers.

| Command | Status |
|---|---|
| `xCameraClipPlane(camera%, index%, enabled%, a#, b#, c#, d#)` | implemented |
| `xCameraClsColor(camera%, red%, green%, blue%, alpha% = 255)` | implemented |
| `xCameraClsMode(camera%, clearColor%, clearZBuffer%)` | implemented |
| `xCameraCropViewport(camera%, x%, y%, width%, height%)` | not implemented (stops the program with an error) |
| `xCameraFogColor(camera%, red%, green%, blue%)` | implemented |
| `xCameraFogMode(camera%, mode%)` | implemented |
| `xCameraFogRange(camera%, nearRange#, farRange#)` | implemented |
| `xCameraProject(camera%, x#, y#, z#)` | implemented |
| `xCameraProject2D(camera%, x%, y%, zDistance#)` | implemented |
| `xCameraProjMode(camera%, mode%)` | implemented |
| `xCameraRange(camera%, nearRange#, farRange#)` | implemented |
| `xCameraViewport(camera%, x%, y%, width%, height%)` | implemented |
| `xCameraZoom(camera%, zoom#)` | implemented |
| `xCreateCamera%(parent% = 0)` | implemented |
| `xGetProjectionMatrix%(camera%)` | implemented |
| `xGetViewMatrix%(camera%)` | implemented |
| `xGetViewProjMatrix%(camera%)` | implemented |
| `xProjectedX#()` | implemented |
| `xProjectedY#()` | implemented |
| `xProjectedZ#()` | implemented |
| `xSphereInFrustum%(camera%, x#, y#, z#, radii#)` | implemented |
