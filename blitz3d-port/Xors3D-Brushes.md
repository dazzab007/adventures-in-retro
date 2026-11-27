# Xors3D commands: Brushes

19 of 19 implemented.

Signatures are the user-level ones from `xors3d/Xors3d.bb` (defaults after `=`). Types: `%` integer, `#` float, `$` string. Object handles are integers.

| Command | Status |
|---|---|
| `xBrushAlpha(brush%, alpha#)` | implemented |
| `xBrushBlend(brush%, blend%)` | implemented |
| `xBrushColor(brush%, red%, green%, blue%)` | implemented |
| `xBrushFX(brush%, FX%)` | implemented |
| `xBrushName(brush%, name$)` | implemented |
| `xBrushShininess(brush%, shininess#)` | implemented |
| `xBrushTexture(brush%, texture%, frame% = 0, index% = 0)` | implemented |
| `xCreateBrush%(red# = 255.0, green# = 255.0, blue# = 255.0)` | implemented |
| `xFreeBrush(brush%)` | implemented |
| `xGetBrushAlpha#(brush%)` | implemented |
| `xGetBrushBlend%(brush%)` | implemented |
| `xGetBrushBlue%(brush%)` | implemented |
| `xGetBrushFX%(brush%)` | implemented |
| `xGetBrushGreen%(brush%)` | implemented |
| `xGetBrushName$(brush%)` | implemented |
| `xGetBrushRed%(brush%)` | implemented |
| `xGetBrushShininess#(brush%)` | implemented |
| `xGetBrushTexture%(brush%, index% = 0)` | implemented |
| `xLoadBrush%(path$, flags% = 9, xScale# = 1.0, yScale# = 1.0)` | implemented |
