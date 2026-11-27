# Voxel and terrain engine (Vox*)

93 commands. Worlds are cube (blocks) or smooth (density), with biomes, a configurable generator, levels of detail, lighting, streaming, saves and collision. The full guide is [Voxel Guide](Voxel-Guide.md). Types: `%` integer, `#` float, `$` string; a leading type is the return type.

## Biome

- `VoxBiomeAt%(world%, x%, z%)`
- `VoxBiomeBlock(biome%, slot$, block%)`
- `VoxBiomeFree(biome%)`
- `VoxBiomeGet#(biome%, setting$)`
- `VoxBiomeGetBlock%(biome%, slot$)`
- `VoxBiomeNew%(name$)`
- `VoxBiomeNoise(biome%, noise%)`
- `VoxBiomePreset%(kind$)`
- `VoxBiomeSet(biome%, setting$, value#)`

## Block

- `VoxBlockAbsorb(world%, id%, amount%)`
- `VoxBlockAddBox(world%, id%, x1#, y1#, z1#, x2#, y2#, z2#)`
- `VoxBlockAlpha(world%, id%, alpha#)`
- `VoxBlockBox(world%, id%, x1#, y1#, z1#, x2#, y2#, z2#)`
- `VoxBlockCross(world%, id%, state%)`
- `VoxBlockFaceTile(world%, id%, face%, tile%)`
- `VoxBlockFull(world%, id%)`
- `VoxBlockLayer%(world%)`
- `VoxBlockLight(world%, id%, level%)`
- `VoxBlockLiquid(world%, id%, state%)`
- `VoxBlockSolid(world%, id%, state%)`
- `VoxBlockTiles(world%, id%, top%, bottom%, side%)`
- `VoxBlockTransparent(world%, id%, state%)`

## Box

- `VoxBoxFree%(world%, x#, y#, z#, hx#, hy#, hz#)`

## Chunk

- `VoxChunkCount%(world%)`
- `VoxChunkDone(world%, cx%, cz%)`
- `VoxChunkLoaded%(world%, cx%, cz%)`

## Define

- `VoxDefineBlock(world%, id%, name$)`

## Dirty

- `VoxDirtySections%(world%)`

## Face

- `VoxFaceCount%(world%)`

## Fill

- `VoxFillBox(world%, x1%, y1%, z1%, x2%, y2%, z2%, id%)`

## Flush

- `VoxFlush(world%)`

## Free

- `VoxFreeWorld(world%)`

## Gen

- `VoxGenAddBiome(world%, biome%)`
- `VoxGenClearBiomes(world%)`
- `VoxGenClimate#(world%, x%, z%, which%)`
- `VoxGenGetNoise%(world%, role$)`
- `VoxGenHeight#(world%, x%, z%)`
- `VoxGenInit(world%, seed%)`
- `VoxGenNoise(world%, role$, noise%)`
- `VoxGenSet(world%, setting$, value#)`

## Generate

- `VoxGenerate%(world%, x1%, z1%, x2%, z2%)`

## Get

- `VoxGetBlock%(world%, x%, y%, z%)`
- `VoxGetBlockLight%(world%, x%, y%, z%)`
- `VoxGetDensity%(world%, x%, y%, z%)`
- `VoxGetMaterial%(world%, x%, y%, z%)`
- `VoxGetMeta%(world%, x%, y%, z%)`
- `VoxGetScale#(world%)`
- `VoxGetSkyLight%(world%, x%, y%, z%)`

## Height

- `VoxHeight%(world%, x%, z%)`

## Hit

- `VoxHitBlock%()`
- `VoxHitDistance#()`
- `VoxHitNX%()`
- `VoxHitNY%()`
- `VoxHitNZ%()`
- `VoxHitX%()`
- `VoxHitY%()`
- `VoxHitZ%()`

## Load

- `VoxLoad%(world%, path$)`
- `VoxLoadChunk%(world%, cx%, cz%, path$)`

## Material

- `VoxMaterial(world%, id%, topR%, topG%, topB%, sideR%, sideG%, sideB%)`
- `VoxMaterialTile(world%, id%, topTile%, sideTile%)`

## Move

- `VoxMoveBox(world%, x#, y#, z#, hx#, hy#, hz#, dx#, dy#, dz#)`
- `VoxMoveGround%()`
- `VoxMoveHit%()`
- `VoxMoveX#()`
- `VoxMoveY#()`
- `VoxMoveZ#()`

## Next

- `VoxNextRequest%(world%)`

## Noise

- `VoxNoiseFree(noise%)`
- `VoxNoiseGet#(noise%, setting$)`
- `VoxNoiseSample2D#(noise%, x#, z#)`
- `VoxNoiseSample3D#(noise%, x#, y#, z#)`
- `VoxNoiseSet(noise%, setting$, value#)`

## Pending

- `VoxPendingChunks%(world%)`
- `VoxPendingLight%(world%)`

## Pick

- `VoxPick%(world%, entity%, maxDist#)`

## Raycast

- `VoxRaycast%(world%, ox#, oy#, oz#, dx#, dy#, dz#, maxDist#)`

## Request

- `VoxRequestX%(world%)`
- `VoxRequestZ%(world%)`

## Save

- `VoxSave%(world%, path$)`
- `VoxSaveChunk%(world%, cx%, cz%, path$)`

## Section

- `VoxSectionCount%(world%)`

## Set

- `VoxSetAO(world%, strength#)`
- `VoxSetEffect(world%, effect%)`
- `VoxSetLighting(world%, state%)`
- `VoxSetLOD(world%, near%, levels%)`
- `VoxSetMeshing(world%, mode%)`
- `VoxSetMeta(world%, x%, y%, z%, meta%)`
- `VoxSetScale(world%, scale#)`
- `VoxSetSun(world%, level#)`

## Stream

- `VoxStream(world%, x#, z#, loadRadius%, unloadRadius%)`

## Unload

- `VoxUnloadChunk(world%, cx%, cz%)`

## World

- `VoxWorldEntity%(world%)`
