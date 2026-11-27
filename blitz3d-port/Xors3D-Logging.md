# Xors3D commands: Logging

13 of 13 implemented.

Signatures are the user-level ones from `xors3d/Xors3d.bb` (defaults after `=`). Types: `%` integer, `#` float, `$` string. Object handles are integers.

| Command | Status |
|---|---|
| `xClearLogString()` | implemented |
| `xCloseLog%()` | implemented |
| `xCreateLog%(target% = 1, level% = 0, filename$ = "xors_log.html", cssfilename$ = "")` | implemented |
| `xGetLogLevel%()` | implemented |
| `xGetLogString$()` | implemented |
| `xGetLogTarget%()` | implemented |
| `xLogError(message$, func$ = "", file$ = "", line% = -1)` | implemented |
| `xLogFatal(message$, func$ = "", file$ = "", line% = -1)` | implemented |
| `xLogInfo(message$, func$ = "", file$ = "", line% = -1)` | implemented |
| `xLogMessage(message$, func$ = "", file$ = "", line% = -1)` | implemented |
| `xLogWarning(message$, func$ = "", file$ = "", line% = -1)` | implemented |
| `xSetLogLevel(level% = 2)` | implemented |
| `xSetLogTarget(target% = 1)` | implemented |
