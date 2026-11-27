# Xors3D commands: Lights

7 of 7 implemented.

Signatures are the user-level ones from `xors3d/Xors3d.bb` (defaults after `=`). Types: `%` integer, `#` float, `$` string. Object handles are integers.

| Command | Status |
|---|---|
| `xCreateLight%(typeID% = 1)` | implemented |
| `xLightColor(light%, red%, green%, blue%)` | implemented |
| `xLightConeAngles(light%, inner#, outer#)` | implemented |
| `xLightEnableShadows(light%, state%)` | implemented |
| `xLightRange(light%, range#)` | implemented |
| `xLightShadowEpsilons(light%, epsilon1#, epsilon2#)` | implemented |
| `xLightShadowsEnabled%(light%)` | implemented |
