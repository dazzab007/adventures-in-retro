# Xors3D commands: Entity animation

11 of 11 implemented.

Signatures are the user-level ones from `xors3d/Xors3d.bb` (defaults after `=`). Types: `%` integer, `#` float, `$` string. Object handles are integers.

| Command | Status |
|---|---|
| `xAnimate(entity%, mode% = 1, speed# = 1.0, sequence% = 0, translate# = 0.0, rootBone$ = "")` | implemented |
| `xAnimating%(entity%, rootBone$ = "")` | implemented |
| `xAnimLength#(entity%, rootBone$ = "")` | implemented |
| `xAnimSeq%(entity%, rootBone$ = "")` | implemented |
| `xAnimSpeed#(entity%, rootBone$ = "")` | implemented |
| `xAnimTime#(entity%, rootBone$ = "")` | implemented |
| `xExtractAnimSeq%(entity%, firstFrame%, lastFrame%, sequence% = 0)` | implemented |
| `xLoadAnimSeq%(entity%, path$)` | implemented |
| `xSetAnimFrame(entity%, frame#, sequence%, rootBone$ = "")` | implemented |
| `xSetAnimSpeed(entity%, speed#, rootBone$ = "")` | implemented |
| `xSetAnimTime(entity%, time#, sequence%, rootBone$ = "")` | implemented |
