# Xors3D commands: Sounds

20 of 20 implemented.

Signatures are the user-level ones from `xors3d/Xors3d.bb` (defaults after `=`). Types: `%` integer, `#` float, `$` string. Object handles are integers.

| Command | Status |
|---|---|
| `xChannelPan(channel%, pan#)` | implemented |
| `xChannelPitch(channel%, pitch%)` | implemented |
| `xChannelPlaying%(channel%)` | implemented |
| `xChannelVolume(channel%, volume#)` | implemented |
| `xCreateListener%(parent% = 0, roFactor# = 1.0, doplerFactor# = 1.0, distFactor# = 1.0)` | implemented |
| `xEmitSound%(sound%, entity%)` | implemented |
| `xFreeSound(sound%)` | implemented |
| `xGetListener%()` | implemented |
| `xInitalizeSound%()` | implemented |
| `xLoad3DSound%(path$)` | implemented |
| `xLoadSound%(path$)` | implemented |
| `xLoopSound(sound%)` | implemented |
| `xPauseChannel(channel%)` | implemented |
| `xPlayMusic%(path$)` | implemented |
| `xPlaySound%(sound%)` | implemented |
| `xResumeChannel(channel%)` | implemented |
| `xSoundPan(sound%, pan#)` | implemented |
| `xSoundPitch(sound%, pitch%)` | implemented |
| `xSoundVolume(sound%, volume#)` | implemented |
| `xStopChannel(channel%)` | implemented |
