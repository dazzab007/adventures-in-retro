# Xors3D commands: Fonts

8 of 8 implemented.

Signatures are the user-level ones from `xors3d/Xors3d.bb` (defaults after `=`). Types: `%` integer, `#` float, `$` string. Object handles are integers.

| Command | Status |
|---|---|
| `xFontHeight%()` | implemented |
| `xFontWidth%()` | implemented |
| `xFreeFont(font%)` | implemented |
| `xLoadFont%(name$, height%, bold% = false, italic% = false, underline% = false, fontface$ = "")` | implemented |
| `xSetFont(font%)` | implemented |
| `xStringHeight%(textString$)` | implemented |
| `xStringWidth%(textString$)` | implemented |
| `xText(x#, y#, textString$, centerx% = false, centery% = false)` | implemented |
