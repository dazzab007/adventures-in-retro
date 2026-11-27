# Xors3D commands: Filesystems

34 of 36 implemented.

Signatures are the user-level ones from `xors3d/Xors3d.bb` (defaults after `=`). Types: `%` integer, `#` float, `$` string. Object handles are integers.

| Command | Status |
|---|---|
| `xChangeDir(path$)` | implemented |
| `xCloseDir(handle%)` | implemented |
| `xCloseFile(file%)` | implemented |
| `xCopyFile%(pathSrc$, pathDest$)` | implemented |
| `xCreateDir%(path$)` | implemented |
| `xCurrentDir$()` | implemented |
| `xDeleteDir%(path$)` | implemented |
| `xDeleteFile%(path$)` | implemented |
| `xEof%(file%)` | implemented |
| `xFileCreationTime%(path$)` | implemented |
| `xFileCreationTimeStr$(path$)` | implemented |
| `xFileModificationTime%(path$)` | implemented |
| `xFileModificationTimeStr$(path$)` | implemented |
| `xFilePos%(file%)` | implemented |
| `xFileSize%(path$)` | implemented |
| `xFileType%(path$)` | implemented |
| `xMountPackFile%(path$, mountpoint$ = "", password$ = "")` | not implemented (stops the program with an error) |
| `xNextFile$(handle%)` | implemented |
| `xOpenFile%(path$)` | implemented |
| `xReadByte%(file%)` | implemented |
| `xReadDir%(path$)` | implemented |
| `xReadFile%(path$)` | implemented |
| `xReadFloat#(file%)` | implemented |
| `xReadInt%(file%)` | implemented |
| `xReadLine$(file%, ls_flag% = 0)` | implemented |
| `xReadShort%(file%)` | implemented |
| `xReadString$(file%)` | implemented |
| `xSeekFile(file%, offset%)` | implemented |
| `xUnmountPackFile(packfile%)` | not implemented (stops the program with an error) |
| `xWriteByte(file%, value%)` | implemented |
| `xWriteFile%(path$)` | implemented |
| `xWriteFloat(file%, value#)` | implemented |
| `xWriteInt(file%, value%)` | implemented |
| `xWriteLine(file%, value$, ls_flag% = 0)` | implemented |
| `xWriteShort(file%, value%)` | implemented |
| `xWriteString(file%, value$)` | implemented |
