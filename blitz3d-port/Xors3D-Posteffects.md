# Xors3D commands: Posteffects

11 of 11 implemented.

Signatures are the user-level ones from `xors3d/Xors3d.bb` (defaults after `=`). Types: `%` integer, `#` float, `$` string. Object handles are integers.

| Command | Status |
|---|---|
| `xClearPostEffectConstants(postEffect%)` | implemented |
| `xDeletePostEffectConstant(postEffect%, name$)` | implemented |
| `xFreePostEffect(postEffect%)` | implemented |
| `xLoadPostEffect%(path$)` | implemented |
| `xRenderPostEffects()` | implemented |
| `xSetPostEffect(index%, postEffect%, technique$ = "MainTechnique")` | implemented |
| `xSetPostEffectBool(postEffect%, name$, value%)` | implemented |
| `xSetPostEffectFloat(postEffect%, name$, value#)` | implemented |
| `xSetPostEffectInt(postEffect%, name$, value%)` | implemented |
| `xSetPostEffectTexture(postEffect%, name$, texture%, frame% = 0)` | implemented |
| `xSetPostEffectVector(postEffect%, name$, x#, y#, z#, w# = 1.0)` | implemented |
