# Xors3D commands: Emitters

10 of 10 implemented.

Signatures are the user-level ones from `xors3d/Xors3d.bb` (defaults after `=`). Types: `%` integer, `#` float, `$` string. Object handles are integers.

| Command | Status |
|---|---|
| `xCreateEmitter%(psystem%, parent% = 0)` | implemented |
| `xEmitterAddParticle%(emitter%)` | implemented |
| `xEmitterAlive%(emitter%)` | implemented |
| `xEmitterCountParticles%(emitter%)` | implemented |
| `xEmitterEnable(emitter%, state%)` | implemented |
| `xEmitterEnabled%(emitter%)` | implemented |
| `xEmitterFreeParticle(emitter%, particle%)` | implemented |
| `xEmitterGetParticle%(emitter%, index%)` | implemented |
| `xEmitterGetPSystem%(emitter%)` | implemented |
| `xEmitterValidateParticle%(emitter%, particle%)` | implemented |
