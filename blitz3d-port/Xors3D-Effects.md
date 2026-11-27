# Xors3D commands: Effects

65 of 65 implemented.

Signatures are the user-level ones from `xors3d/Xors3d.bb` (defaults after `=`). Types: `%` integer, `#` float, `$` string. Object handles are integers.

| Command | Status |
|---|---|
| `xBufferDelete(buffer%)` | implemented |
| `xBufferFloatsGetElement#(buffer%, number%)` | implemented |
| `xBufferFloatsSetElement(buffer%, number%, value#)` | implemented |
| `xBufferMatrixGetElement%(buffer%, number%)` | implemented |
| `xBufferMatrixSetElement(buffer%, number%, matrix%)` | implemented |
| `xBufferVectorsSetElement(buffer%, number%, x#, y#, z#, w#)` | implemented |
| `xClearEffectConstants(entity%, layer% = -1)` | implemented |
| `xClearFXConstants(effect%)` | implemented |
| `xClearSurfaceConstants(surface%, layer% = -1)` | implemented |
| `xCreateBufferFloats%(count%)` | implemented |
| `xCreateBufferMatrix%(count%)` | implemented |
| `xCreateBufferVectors%(count%)` | implemented |
| `xDeleteEffectConstant(entity%, name$, layer% = -1)` | implemented |
| `xDeleteFXConstant(effect%, name$)` | implemented |
| `xDeleteSurfaceConstant(surface%, name$, layer% = -1)` | implemented |
| `xFreeEffect(effect%)` | implemented |
| `xGetEntityShaderLayer%(entity%)` | implemented |
| `xGetSurfaceShaderLayer%(surface%)` | implemented |
| `xLoadFXFile%(path$)` | implemented |
| `xSetBonesArrayName(entity%, arrayName$, layer% = -1)` | implemented |
| `xSetEffectBool(entity%, name$, value%, layer% = -1)` | implemented |
| `xSetEffectEntityTexture(entity%, name$, index% = 0, layer% = -1)` | implemented |
| `xSetEffectFloat(entity%, name$, value#, layer% = -1)` | implemented |
| `xSetEffectFloatArray(entity%, name$, value%, count%, layer% = -1)` | implemented |
| `xSetEffectInt(entity%, name$, value%, layer% = -1)` | implemented |
| `xSetEffectIntArray(entity%, name$, value%, count%, layer% = -1)` | implemented |
| `xSetEffectMatrix(entity%, name$, matrix%, layer% = -1)` | implemented |
| `xSetEffectMatrixArray(entity%, name$, value%, count%, layer% = -1)` | implemented |
| `xSetEffectMatrixSemantic(entity%, name$, value%, layer% = -1)` | implemented |
| `xSetEffectMatrixWithElements(entity%, name$, m11#, m12#, m13#, m14#, m21#, m22#, m23#, m24#, m31#, m32#, m33#, m34#, m41#, m42#, m43#, m44#, layer% = -1)` | implemented |
| `xSetEffectTechnique(entity%, name$, layer% = -1)` | implemented |
| `xSetEffectTexture(entity%, name$, texture%, frame% = 0, layer% = -1, isRecursive% = 1)` | implemented |
| `xSetEffectVector(entity%, name$, x#, y#, z#, w# = 0.0, layer% = -1)` | implemented |
| `xSetEffectVectorArray(entity%, name$, value%, count%, layer% = -1)` | implemented |
| `xSetEntityEffect(entity%, effect%, index% = -1)` | implemented |
| `xSetEntityShaderLayer(entity%, layer%)` | implemented |
| `xSetFXBool(effect%, name$, value%)` | implemented |
| `xSetFXEntityMatrix(effect%, name$, matrix%)` | implemented |
| `xSetFXFloat(effect%, name$, value#)` | implemented |
| `xSetFXFloatArray(effect%, name$, value%, count%)` | implemented |
| `xSetFXInt(effect%, name$, value%)` | implemented |
| `xSetFXIntArray(effect%, name$, value%, count%)` | implemented |
| `xSetFXMatrixArray(effect%, name$, value%, count%)` | implemented |
| `xSetFXMatrixSemantic(effect%, name$, value%)` | implemented |
| `xSetFXTechnique(effect%, name$)` | implemented |
| `xSetFXTexture(effect%, name$, texture%, frame% = 0)` | implemented |
| `xSetFXVector(effect%, name$, x#, y#, z#, w# = 0.0)` | implemented |
| `xSetFXVectorArray(effect%, name$, value%, count%)` | implemented |
| `xSetSurfaceEffect(surface%, effect%, index% = -1)` | implemented |
| `xSetSurfaceShaderLayer(surface%, layer%)` | implemented |
| `xSurfaceBonesArrayName(surface%, arrayName$, layer% = -1)` | implemented |
| `xSurfaceEffectBool(surface%, name$, value%, layer% = -1)` | implemented |
| `xSurfaceEffectFloat(surface%, name$, value#, layer% = -1)` | implemented |
| `xSurfaceEffectFloatArray(surface%, name$, value%, count%, layer% = -1)` | implemented |
| `xSurfaceEffectInt(surface%, name$, value%, layer% = -1)` | implemented |
| `xSurfaceEffectIntArray(surface%, name$, value%, count%, layer% = -1)` | implemented |
| `xSurfaceEffectMatrix(surface%, name$, matrix%, layer% = -1)` | implemented |
| `xSurfaceEffectMatrixArray(surface%, name$, value%, count%, layer% = -1)` | implemented |
| `xSurfaceEffectMatrixSemantic(surface%, name$, value%, layer% = -1)` | implemented |
| `xSurfaceEffectMatrixWithElements(surface%, name$, m11#, m12#, m13#, m14#, m21#, m22#, m23#, m24#, m31#, m32#, m33#, m34#, m41#, m42#, m43#, m44#, layer% = -1)` | implemented |
| `xSurfaceEffectTexture(surface%, name$, texture%, frame% = 0, layer% = -1)` | implemented |
| `xSurfaceEffectVector(surface%, name$, x#, y#, z#, w# = 0.0, layer% = -1)` | implemented |
| `xSurfaceEffectVectorArray(surface%, name$, value%, count%, layer% = -1)` | implemented |
| `xSurfaceTechnique(surface%, name$, layer% = -1)` | implemented |
| `xValidateEffectTechnique%(effect%, name$)` | implemented |
