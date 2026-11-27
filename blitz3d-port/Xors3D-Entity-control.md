# Xors3D commands: Entity control

30 of 31 implemented.

Signatures are the user-level ones from `xors3d/Xors3d.bb` (defaults after `=`). Types: `%` integer, `#` float, `$` string. Object handles are integers.

| Command | Status |
|---|---|
| `xCalculateFrustumVolume(entity%)` | implemented |
| `xCopyEntity%(entity%, parent% = 0, cloneBuffers% = 0)` | implemented |
| `xCreateInstance%(entity%, parent% = 0)` | implemented |
| `xEntityAlpha(entity%, alpha#)` | implemented |
| `xEntityAlphaFunc(entity%, value%)` | implemented |
| `xEntityAlphaRef(entity%, value%)` | implemented |
| `xEntityAmbientColor(entity%, red%, green%, blue%)` | implemented |
| `xEntityAutoFade(entity%, nearRange#, farRange#)` | implemented |
| `xEntityBlend(entity%, mode%)` | implemented |
| `xEntityColor(entity%, red%, green%, blue%)` | implemented |
| `xEntityEmissiveColor(entity%, red%, green%, blue%)` | implemented |
| `xEntityFX(entity%, fx%)` | implemented |
| `xEntityOrder(entity%, order%)` | implemented |
| `xEntityParent(entity%, parent% = 0, isGlobal% = true)` | implemented |
| `xEntityPickMode(entity%, mode%, obscurer% = true, recursive% = true)` | implemented |
| `xEntityShininess(entity%, shininess#)` | implemented |
| `xEntitySpecularColor(entity%, red%, green%, blue%)` | implemented |
| `xEntityTexture(entity%, texture%, frame% = 0, index% = 0, isRecursive% = 1)` | implemented |
| `xFreeEntity(entity%)` | implemented |
| `xFreezeInstances(entity%, enable% = true)` | implemented |
| `xGetEntityWorld%(entity%)` | implemented |
| `xGetParent%(entity%)` | implemented |
| `xHideEntity(entity%)` | implemented |
| `xInstancingAvaliable%()` | implemented |
| `xNameEntity(entity%, name$)` | implemented |
| `xPaintEntity(entity%, brush%)` | implemented |
| `xSetEntityMatrix(entity%, matrix%)` | implemented |
| `xSetEntityQuaternion(entity%, quaternion%)` | not implemented (stops the program with an error) |
| `xSetEntityWorld(entity%, world%)` | implemented |
| `xSetFrustumSphere(entity%, x#, y#, z#, radii#)` | implemented |
| `xShowEntity(entity%)` | implemented |
