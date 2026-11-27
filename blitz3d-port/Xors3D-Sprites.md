# Xors3D commands: Sprites

6 of 6 implemented.

Signatures are the user-level ones from `xors3d/Xors3d.bb` (defaults after `=`). Types: `%` integer, `#` float, `$` string. Object handles are integers.

| Command | Status |
|---|---|
| `xCreateSprite%(parent% = 0)` | implemented |
| `xHandleSprite(sprite%, x#, y#)` | implemented |
| `xLoadSprite%(path$, flags% = 9, parent% = 0)` | implemented |
| `xRotateSprite(sprite%, angle#)` | implemented |
| `xScaleSprite(sprite%, xScale#, yScale#)` | implemented |
| `xSpriteViewMode(sprite%, mode%)` | implemented |
