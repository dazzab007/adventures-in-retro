# Voxel worlds (the `Vox...` commands)

Minecraft-style terrain as a new kind of world: blocks in a grid, shown as meshes, editable at run time. macOS and Windows x64 (not the 32-bit
Direct3D build). Status: **slices 1-4** (storage, meshing, editing, noise, picking, collision, streaming, lighting with shaders). Next: saving.
Runnable examples: `examples/voxel/lit_landscape.bb` (dusk landscape with lamp posts, lava, a lantern and orbiting coloured point lights, ambient and time controls) and `examples/voxel/terrain.bb` (`blitzcc terrain.bb` from that folder: an endless world of hills, sand, water, trees and caves, lit by a day/night cycle and glowing blocks, generated around you; walk with gravity and jumping, break and place blocks with the mouse, F to fly).

## Model
- A world is unbounded in x and z (any integer) and 256 blocks high (y 0..255). One block is one unit; block (x,y,z) fills [x,x+1) x [y,y+1) x [z,z+1).
- A block is a 16 bit id (0 = air, 1..65535) plus 8 bits of metadata. Storage is in 16 x 16 x 16 sections, created when a block is first set.
- Block types are registered with `VoxDefineBlock` and describe the atlas tile of each face and whether the block is solid, see-through or liquid.
  An id that was never defined shows as an opaque block with tile 0.
- Every section is one mesh entity, a child of the world's root entity (`VoxWorldEntity`, so you can move, scale or parent the whole world), with at
  most two surfaces: solid (opaque and alpha tested) and blended (liquids and see-through blocks). Only faces that touch air, or a see-through block of
  another kind, are generated. A section is rebuilt when a block in it, or in a neighbour right next to its border, changed.
- Faces are shaded in their vertex colours like Minecraft: top 100 %, X sides 80 %, Z sides 60 %, bottom 50 %. The atlas is one texture of
  square tiles, `tilesPerRow` of them across and as many rows as fit in its height (a 256 x 16 atlas with 16 tiles is one row of 16 x 16 tiles), tile 0 at the top left, tiles counted along the rows. Create it with the flags colour + alpha + masked (1+2+4)
  so alpha tested tiles (leaves) work; avoid pure black, the mask colour.
- Edits are applied to the meshes by `VoxUpdate` (call it every frame) or `VoxFlush`; changing many blocks costs one rebuild per section.

## Commands
```
world = VoxCreateWorld(atlas, tilesPerRow [, seed])      VoxFreeWorld world       entity = VoxWorldEntity(world)

VoxDefineBlock world, id, name$
VoxBlockTiles world, id, top, bottom, side               VoxBlockFaceTile world, id, face, tile   ; faces: 0 +X 1 -X 2 +Y 3 -Y 4 +Z 5 -Z
VoxBlockSolid world, id, state                           VoxBlockTransparent world, id, state     ; neighbours' faces show through it
VoxBlockLiquid world, id, state                          VoxBlockAlpha world, id, alpha#          ; liquids and transparent blocks blend

id = VoxGetBlock(world, x, y, z)                         VoxSetBlock world, x, y, z, id [, meta]  ; y outside 0..255 is air / ignored
VoxGetMeta(world, x, y, z)                               VoxSetMeta world, x, y, z, meta
VoxFillBox world, x1, y1, z1, x2, y2, z2, id             y = VoxHeight(world, x, z)               ; highest solid block (liquids ignored), -1 if none

VoxUpdate world [, camera [, maxSections]]               ; rebuild changed sections: all, or at most maxSections, nearest the camera first
VoxFlush world                                           ; rebuild all changed sections now

VoxFaceCount(world)  VoxSectionCount(world)  VoxChunkCount(world)  VoxDirtySections(world)
n# = VoxNoise2D(x#, z# [, scale#, octaves, seed])        ; fractal gradient noise, 0..1, deterministic for a seed
```

## Terrain generation: noise objects, biomes, caves, trees

Everything is configured with named settings, so a recipe is a few lines and nothing needs recompiling. Settings are case-insensitive.

```
n = VoxNoiseNew([seed])            VoxNoiseSet n, "setting", value#      v# = VoxNoiseGet(n, "setting")      VoxNoiseFree n
v# = VoxNoiseSample2D(n, x#, z#)   v# = VoxNoiseSample3D(n, x#, y#, z#)      ; 0..1 (before bias/amp/min/max), deterministic
```
Noise settings: `seed`, `octaves` (1..16, default 4), `scale` (blocks per feature, 64), `gain` (amplitude of each octave relative to the last, 0.5), `lacunarity` (frequency
step, 2), `ridged` (0..1: sharp mountain ridges), `billow` (0..1: rounded, cloud like), `warp` (distance the sample point is pushed by another noise: twisted, river like
shapes) with `warpScale`, `power` (above 1 flattens lows and sharpens peaks), `terraces` (steps, 0 = off), `bias` and `amp` (`bias + noise * amp`), `min`/`max` (clamp),
`invert` (1 flips), `scaleY` (vertical stretch of 3D noise). `amp 0` with a `bias` gives a constant: handy to pin the climate when testing a biome.

```
b = VoxBiomeNew("name")  or  b = VoxBiomePreset("plains|forest|desert|mountains|tundra|jungle|taiga")      VoxBiomeFree b
VoxBiomeSet b, "setting", value#     v# = VoxBiomeGet(b, "setting")
VoxBiomeBlock b, "slot", blockId     id = VoxBiomeGetBlock(b, "slot")     VoxBiomeNoise b, noise      ; a height noise of its own (else the world's detail noise)
```
A biome lives where the climate is near its `temperature` and `humidity` (0..1, radius `radius`). Its ground: `base` (height above sea level) plus the noise swung by `amplitude`,
`fillerDepth` blocks of filler under the top, `snowLine` (height above sea where the snow block starts, 0 = never), `caves` (1/0), and trees: `treeDensity` (chance per column),
`treeKind` (0 none, 1 oak: ball of leaves, 2 pine: cones, 3 cactus: a column), `treeMin`/`treeMax` height. The blocks per slot are what gives each biome its look: block ids, whose
atlas tiles are the textures (or the material numbers in a smooth world, see `VoxMaterial`): slots `surface`, `filler`, `stone`, `beach` (near the sea), `underwater`, `snow`, `log`,
`leaves`. An unset slot uses the next best: filler, beach, underwater and snow fall back to the surface, stone to the filler. The presets only set climate, shape and trees.

```
VoxGenInit world, seed                    VoxGenSet world, "setting", value#      VoxGenNoise world, "role", noise    n = VoxGenGetNoise(world, "role")
VoxGenAddBiome world, biome               VoxGenClearBiomes world
columns = VoxGenerate(world, x1, z1, x2, z2)                                 ; fills the rectangle (cube or smooth world), caves and trees included
biome = VoxBiomeAt(world, x, z)   h# = VoxGenHeight(world, x, z)   t# = VoxGenClimate(world, x, z, 0 temperature | 1 humidity)
```
`VoxGenInit` makes default noises for the roles `temperature`, `humidity` (scale 360 / 300, contrast stretched with `amp 1.8`, `bias -0.4` so the extreme biomes are reached), `continent` (shifts all heights up and down by `continentAmp`), `detail` (the default
height noise) and `cave`/`cave2` (3D); replace any with `VoxGenNoise` and tune it with `VoxNoiseSet`. World settings (`VoxGenSet`): `sea` (level, 24), `blend` (how sharply biomes
separate: heights are blended with weights by climate distance, so there are no cliffs at the borders; higher = sharper, 3), `continentAmp` (0), `beachWidth` (1.5),
`scale` (1: a factor on every length of the recipe, so 2 gives features, heights, sea level, caves and trees twice as big, from the same seed: the same landscape at twice the block count per side; combine with `VoxSetScale 0.5` for a finer world of the same size), `caveMode` (0 none, 1 caverns where the cave noise is above `caveThreshold` 0.64, 2 tunnels where both cave noises are within `caveWidth` 0.05 of 0.5), `caveMinY` (3), `caveRoof` (4 blocks of
ground left above caves), `waterBlock` (a liquid block filled up to the sea level; in smooth worlds the water goes into the block layer, in the cells above the ground). Smooth worlds get fractional heights and smooth cave walls; their trees, plants and water are blocks of the block layer (below), not density, so they are not smoothed. The result depends only on the seed, settings and coordinates: generating a world in several rectangles (e.g. chunk by chunk while streaming) gives the same ground as in one,
trees included (a tree rooted just outside a rectangle still puts its leaves into it).

## Demo: the voxel world (`examples/voxel/world.bb`)
An endless landscape that uses most of the engine at once: terrain generated chunk by chunk as you move (`VoxStream` + `VoxGenerate`), eight biomes tens of chunks wide (the
climate noises are 450 blocks in size, so a biome is about 130 blocks across on average and blends into its neighbours), hills, lakes, tunnel caves, trees and cacti, day and night,
a lantern and three coloured orbs as real point lights drawn by `voxel.fx`, lamp blocks, digging (left click) and building (right click, 1-9 for the block), a biome minimap, and `M` to
switch the same world between cubes and smooth terrain (textured, lit, with the block layer for trees and water). `, .` make the biomes smaller or bigger, `B` a new seed.
Everything you dig or build is **saved**: after each edit the chunks it touched are written with `VoxSaveChunk` to `world_save/chunks_<mode>_<seed>_<biome size>/`, and when the engine asks for a chunk
(`VoxNextRequest`) the demo loads its file with `VoxLoadChunk` if there is one and generates it otherwise. `world_save/meta.txt` keeps the seed, biome size, mode, your position, view and the time of
day, so the next run continues where you left off (`NEW=1` deletes the save). This is the pattern for any streamed world: save a chunk when it changes (the engine drops chunks without notice), prefer the
file to the generator.

## Demo: all the modes on one landscape
`examples/voxel/modes.bb` (run it from its folder): walk or fly over one landscape and switch between the modes with the number keys 1-5 (each is generated the first time
you choose it). `AREA=256` in the environment makes the landscape bigger; `BENCH=1` generates every mode, flies a fixed camera path over each and prints its FPS.

Measured with `BENCH=1 AREA=256`, 1280 x 720, vsync off, on a 2019 Intel Mac with an AMD Radeon GPU (a 256 x 256 block landscape, every mode lit by the shader except smooth):

| Mode | FPS | Faces | Sections | Generated in |
|---|---|---|---|---|
| 1 Cubes | 267 | 407,566 | 756 | 0.7 s |
| 2 Cubes + greedy | 266 | 262,409 | 756 | 0.8 s |
| 3 Cubes + LOD | 288 | 51,926 | 756 | 0.6 s |
| 4 Fine cubes (0.25) + greedy + LOD | 13.5 | 715,659 | 37,397 | 38 s |
| 5 Smooth | 626 | 121,904 | 759 | 0.3 s |

How to read it: fewer faces did not raise the FPS of modes 1-3, so at this size the cost is not the vertices but the pixel shader (modes 1-4 run the lit voxel shader with four dynamic
lights per pixel; smooth uses the fixed pipeline) and the per-frame work for each section. Mode 4 has 16 times the blocks and 50 times the sections: its limit is the number of
meshes drawn per frame (about 37,000), not the faces, so bigger sections or batching distant ones into fewer meshes is the next thing to do for fine worlds.
With the default 128 x 128 landscape modes 1-3 all reach about 700 FPS (they are limited by per-frame overhead), fine cubes 47 and smooth 833.

## Modes and scale
```
world = VoxCreateWorld(atlas, tilesPerRow [, seed [, mode]])    ; mode 0 = cubes (blocks), 1 = smooth; the mode is fixed when the world is created
VoxSetScale world, s#            s# = VoxGetScale(world)         ; size of a block in world units (default 1)
```
The mode decides what a cell holds and how it is meshed; other values are refused with a runtime error. The scale only changes the size of the world's entity in the scene: everything the engine takes or returns in block coordinates
(`VoxSetBlock`, `VoxStream`, `VoxMoveBox`, `VoxRaycast`, `VoxPick` ...) stays in blocks. A finer world is therefore the same program with a smaller
scale and finer generation (sample the noise at `blocks per old block` times the density, more octaves for extra detail): cost grows with the cube of
the refinement, so keep the loaded radius in chunks (`VoxStream`) small when the blocks are small.

## Smooth worlds (mode 1)
```
w = VoxCreateWorld(0, 1, seed, 1)                                  ; no atlas: smooth worlds are coloured by material
VoxMaterial world, id, topR,topG,topB, sideR,sideG,sideB           ; colours (0..255) of faces looking up / steep faces; blended by slope
VoxSetDensity world, x,y,z, density [, material]                   ; density 0..255: 128 and more is solid; material 1 if not given
VoxFillDensity world, x1,y1,z1, x2,y2,z2, density [, material]     ; fill a box (for the solid inside of the ground)
VoxGetDensity(world, x,y,z)   VoxGetMaterial(world, x,y,z)
```
A cell holds a density and a material; the surface is where the density crosses 128, meshed by surface nets (smooth normals from the density gradient, colours
from the material palette lit by the sun: `VoxSetSun` re-bakes them). Sampling a height `h#` as `density = 128 + (h# - y - 0.5) * 110` for the few cells around the
surface (255 below, 0 above) gives rolling terrain finer than the grid. Everything else is shared with cube worlds: chunks, `VoxStream`, `VoxUpdate`/`VoxFlush`,
`VoxSave`/`VoxLoad` (the world must be created with the same mode), picking (`VoxRaycast`) and collision (`VoxMoveBox`, `VoxBoxFree`), which here use the surface itself: the density is blended
between the lattice points, and ground is wherever the blend is 128 or more. A ray stops at the real surface (`VoxHitDistance` is exact; `VoxHitX/Y/Z` is the cell
behind the hit point, `VoxHitNX/NY/NZ` the dominant axis of the surface normal). A box is tested at points at most 0.4 blocks apart, moves in steps of 0.2 and
is placed exactly on the surface by halving. Grounded boxes walk up rises of up to 0.6 blocks and stay on the ground down slopes, so slopes need no jump code. A box
that overlaps the ground (after an edit) cannot move except upwards. Features thinner than 0.4 blocks can be missed by a box.
- Smooth worlds also have **textures, lighting and levels of detail**:
  - `VoxMaterialTile world, material, topTile, sideTile` gives a material atlas tiles (-1 = plain colour). Create the world with the atlas and `VoxSetEffect world, fx` (`voxel.fx`, technique
    `SolidSmooth`): the surface is textured from its world position along all three axes and blended by slope, so steep ground does not stretch; one tile repeat covers one block. The slope
    shading and the light multiply the tile. A triangle whose corners belong to different materials uses one of them (the tile cannot be blended between materials).
  - `VoxSetLighting world, True` lights smooth worlds like cube worlds: sky light falls straight down through air (cells with density under 128), block light comes from `VoxBlockLight` emitters
    (define the block id first), and the surface samples the light around each vertex. With an effect the shader applies it per pixel (day/night by `VoxSetSun`, dynamic lights); without one it is
    baked into the vertex colours.
  - Ambient occlusion: `VoxSetAO world, strength` (0..1, default 0.7) darkens pits, creases and the ground under overhangs, from the density around each vertex.
  - `VoxSetLOD world, near, levels` works in smooth worlds: distant chunks sample the density every 2 or 4 cells, and skirts (strips hanging down from the open edges at the chunk sides) hide the
    cracks between levels. Picking and collision always use the real density.
- **The block layer** gives smooth worlds block shapes, liquids and greedy meshing. A smooth world owns a hidden cube world (made on first use; `VoxBlockLayer(world)` gives its handle) that is
  drawn with it as a child entity and follows its effect, lighting, sun and levels of detail. `VoxSetBlock`, `VoxGetBlock`, `VoxFillBox`, `VoxGetMeta`/`VoxSetMeta` and `VoxHeight` on a smooth
  world work on that layer (the terrain itself is `VoxSetDensity`/`VoxGetDensity`/`VoxGetMaterial`), and the block types you define on the world (`VoxDefineBlock`, `VoxBlockTiles`,
  `VoxBlockBox`, `VoxBlockCross`, `VoxBlockLiquid`, `VoxBlockLight` ...) serve both. So everything a cube world does with blocks works on top of smooth ground: slabs and stairs, flowers,
  torches, glass, water, `VoxSetMeshing world, 1` (greedy: merges the layer's faces; needs the effect). They take part in the world like terrain: `VoxRaycast`/`VoxPick`/`VoxMoveBox`/`VoxBoxFree` hit
  the solid boxes (a slab is solid in its lower half, a flower or water is not), `VoxHitBlock` tells which block, light is shared (a block stops the terrain's sky light, a torch lights the
  terrain), `VoxSetDensity` on a cell clears the block in it, and `VoxSave`/`VoxLoad` store the layer after the terrain (file version VOX3; VOX1 and VOX2 files still load). The layer's faces
  are counted by `VoxFaceCount(VoxBlockLayer(world))`. A block's tile is the atlas tile you give it, like in a cube world. The layer's faces next to terrain are not trimmed, and its lighting
  is the cube world's (smooth per vertex with ambient occlusion between blocks).
- A cell is meshed from its 8 corner densities, so a change re-meshes the 26 neighbouring sections too. The mesh of a section needs its neighbours above and below to
  exist: the engine creates them when a density is set.

## Greedy meshing
```
VoxSetMeshing world, 1        ; 0 = every face (default), 1 = greedy
```
Faces of whole solid blocks that are lit the same all over (flat ground in the sun, the side of a wall) are merged into rectangles, one slice at a time. Faces with
different light at their corners (ambient occlusion at edges), water and glass, partial blocks and plants stay single. On the demo ground and wall the face count falls to about a sixth.
- Needs the shader effect (`VoxSetEffect` with `voxel.fx`): a merged quad repeats an atlas tile, so the mesh carries local texture coordinates and the tile in the alpha of the vertex
  colour and the technique `SolidGreedy` (in `voxel.fx`; your own shader needs it too) finds the tile. Without an effect, or in a smooth world, it is refused. Atlases of up to 255 tiles.
- The picture is the same as without it (the test compares them pixel by pixel; a handful of pixels land on the neighbouring texel). It combines with `VoxSetLOD` (coarse
  faces use the same vertex format).

## Levels of detail
```
VoxSetLOD world, near, levels        ; levels 1 = off (default), 2 or 3
```
Chunks within `near` chunks of the camera are meshed block by block; the next ring (`near` chunks wide) with blocks two at a time, then four. The camera is the one
passed to `VoxUpdate world, camera` (or the `VoxStream` centre when none is given); a chunk that changes ring gets a new mesh, budgeted by `VoxUpdate`'s
`maxSections` like any other change. A coarse cell takes the highest block of its group (the surface never sinks below the real one); coarse meshes are flat
shaded with the sun (no ambient occlusion), leave out plants and treat partial blocks as whole ones. Faces on the border between chunks of different
levels are always drawn on both sides, so there are no holes at the seams. Only the meshes are coarse: blocks, picking, collision, saving and lighting are untouched.
On a 288 x 288 block terrain with `VoxSetLOD world, 3, 3` the face count falls from about 518,000 to 49,000 for the same view.

## Block shapes
A block is a whole cube unless its type says otherwise:
```
VoxBlockBox world, id, x1#, y1#, z1#, x2#, y2#, z2#      ; one box, in fractions of the cell: a bottom slab is 0,0,0, 1,0.5,1; a fence post 0.375,0,0.375, 0.625,1,0.625
VoxBlockAddBox world, id, x1#, y1#, z1#, x2#, y2#, z2#   ; another box for the same block: stairs are 0,0,0,1,0.5,1 plus 0,0.5,0.5,1,1,1
VoxBlockCross world, id, state                           ; a plant: two crossed diagonal planes (tile of the +X face); give it VoxBlockSolid 0
VoxBlockFull world, id                                   ; back to a cube
```
- The texture of a box face shows the part of the tile the face covers (a half height slab shows the lower half of the side tile).
- A face on the border of the cell is hidden by a **full opaque** neighbour only; a face inside the cell (the top of a slab) always shows. Two identical
  single box blocks side by side hide their coinciding faces. A cube next to a partial block shows the side the partial block leaves open.
- Collision and `VoxMoveBox`/`VoxBoxFree` use the real boxes of solid blocks; picking (`VoxRaycast`/`VoxPick`) hits the boxes, and a plant as a box
  inset from the cell (0.15..0.85 wide, 0.8 high). A solid plant collides as that box too.
- No rotation by metadata: define one id per orientation (four stair blocks, say). Partial blocks do not count as occluders for ambient occlusion;
  for light they absorb like any block of their kind (set `VoxBlockAbsorb` if a slab should let light through).

## Picking and collision
```
hit = VoxRaycast(world, ox#, oy#, oz#, dx#, dy#, dz#, maxDist#)     ; origin and direction in block coordinates; the direction need not be unit length
hit = VoxPick(world, entity, maxDist#)                              ; the same, from an entity (a camera) along its forward axis, honouring the world entity's transform
VoxHitX() VoxHitY() VoxHitZ()      ; the block that was hit        VoxHitNX() VoxHitNY() VoxHitNZ()   ; normal of the face entered (place a block at hit + normal)
VoxHitBlock()  VoxHitDistance#()   ; its id, and the distance along the ray

VoxMoveBox world, x#, y#, z#, hx#, hy#, hz#, dx#, dy#, dz#          ; move a box (centre, half sizes) by a vector, stopping at solid blocks
VoxMoveX#() VoxMoveY#() VoxMoveZ#()  VoxMoveHit()  VoxMoveGround() ; new centre; hit bits 1=x 2=y 4=z blocked; ground = landed on something
ok = VoxBoxFree(world, x#, y#, z#, hx#, hy#, hz#)                   ; 1 if the box overlaps no solid block
```
Rays pass through air and liquids and stop at any other block (also see-through ones). Boxes are blocked by blocks whose type is solid (the default; liquids are not).
`VoxMoveBox` resolves y first, then x, then z, so a box slides along walls and lands on floors; the stored result is valid until the next call. Gravity and
jumping are the program's job (see the demo): feed the vertical speed in as dy and zero it when `VoxMoveGround()` or a y hit says so.

## Endless worlds: streaming and generation
Blitz has no function pointers, so the engine cannot call your generator. Instead it keeps a queue of chunks it wants and you poll it:
```
VoxStream world, x#, z#, loadRadius, unloadRadius       ; call every frame with the player's position (block coordinates); radii in chunks
While VoxNextRequest(world)                             ; nearest chunk first; limit the loop (or time) to spread the work over frames
    cx = VoxRequestX(world) : cz = VoxRequestZ(world)   ; the chunk covers blocks cx*16 .. cx*16+15 (same for z)
    ...fill it with VoxSetBlock / VoxFillBox...
    VoxChunkDone world, cx, cz                          ; marks it generated (needed when it stays empty, e.g. open sky)
Wend

VoxChunkLoaded(world, cx, cz)   VoxUnloadChunk world, cx, cz   VoxPendingChunks(world)
```
- Chunks within `loadRadius` that do not exist are queued; chunks beyond `unloadRadius` (at least `loadRadius+1`) are removed with their meshes, and
  requests that fell out of range are dropped. Keep the hysteresis so a player on the border does not make chunks flicker in and out.
- Generate from the world coordinates only (e.g. `VoxNoise2D(x, z, ...)`) so neighbouring chunks line up. Write blocks only inside the chunk being
  generated: a block set in a chunk that was not requested creates that chunk as if it had been generated (the demo keeps trees away from chunk edges).
- A chunk's faces towards a chunk that is not loaded are shown (it counts as air); they disappear as the neighbour loads.
- **Unloading throws the chunk's blocks away**, including player edits: save the chunk first (below).

## Saving and loading
```
ok = VoxSave(world, path$)               ; every loaded chunk into one file
ok = VoxLoad(world, path$)               ; every chunk of the file (replaces the chunks that are loaded)
ok = VoxSaveChunk(world, cx, cz, path$)  ; one chunk (0 if it is not loaded)
ok = VoxLoadChunk(world, cx, cz, path$)  ; that chunk from a file (0 if the file does not hold it, is missing or damaged)
```
All return 1 on success. The file holds block ids and metadata (run length coded) per chunk. **Block types are not saved**: define them with
`VoxDefineBlock` as usual before or after loading, the ids keep their meaning. Light is not saved, it is calculated again. A streaming program saves a chunk
before it unloads and tries `VoxLoadChunk` before generating (one file per chunk, e.g. `world/c_<cx>_<cz>.vox`).

## Lighting and shaders
```
VoxSetLighting world, True            ; sky light + block light per block, smooth light and ambient occlusion in the meshes (off by default)
VoxBlockLight world, id, level        ; the block emits light, 0..15 (torch, lava, glowstone)
VoxBlockAbsorb world, id, amount      ; extra light lost passing through the block, 0..15 (default: 15 opaque, 1 liquid, 0 see-through)
VoxSetSun world, level#               ; daylight 0 (night) .. 1 (noon)
VoxSetEffect world, effect            ; draw with a shader effect (e.g. examples/voxel/voxel.fx, loaded with xLoadFXFile); 0 = fixed pipeline
VoxGetSkyLight(world, x,y,z)  VoxGetBlockLight(world, x,y,z)   ; 0..15, current as of the last VoxUpdate/VoxFlush
VoxPendingLight(world)                ; chunks still to be lit
```
- **Light model.** Sky light is 15 in every cell open to the sky straight above and spreads sideways and down; block light starts at an emitter's level.
  Both lose 1 per block plus the absorption of the block entered, and never exceed 15. A chunk's light is computed from the blocks of the 3 x 3 chunks around it
  (light cannot travel further than 15 blocks) from scratch each time a block nearby changes, so there is never light that outlives its source.
  Chunks that are not loaded count as open air. Edits only rebuild the sections whose light actually changed.
- **In the mesh.** Every vertex gets the average of the 4 cells in front of its corner (so light is smooth), Minecraft-style ambient occlusion from the two
  side cells and the diagonal one, and the face shade. The colour holds shade x occlusion; sky and block light are in the second texture set (u = sky, v = block).
- **Without an effect** the light is baked into the vertex colours (the sun included: `VoxSetSun` then rebuilds every mesh, so change it rarely).
- **With an effect** nothing is baked: `VoxSetEffect` attaches the effect to every section surface (technique `Solid` to the opaque one, `Blend` to the other),
  sets its `atlas` texture and keeps its `sun` constant up to date. Day and night cost no mesh rebuilds. `voxel.fx` combines the atlas, the vertex colour and the
  light per pixel (daylight colour, moonlight colour and level, warm block light, alpha test for leaves, camera fog) and documents the constants you can change
  with `xSetFXFloat` / `xSetFXVector` (`skyColor`, `nightColor`, `nightLevel`, `blockColor`). It is a normal HLSL effect: copy it to change the look.
  Free the effect only after `VoxSetEffect world, 0`. Effects live in the Xors3D layer, so `Include "xors3d/Xors3d.bb"` for `xLoadFXFile`.
- **Ambient light and dynamic point lights** (with an effect, as in `voxel.fx`): the engine's `AmbientLight` is added as a floor under all other light, scaled by the
  effect's `ambientAmount` (0 by default, so existing scenes are unchanged). The first four lights of the scene (`CreateLight 2`, `LightColor`, `LightRange` = radius,
  parent them to anything that moves) are added on top of the baked sky and block light with a squared distance falloff and a facing term. They cast no shadows and
  are not blocked by terrain (a lantern shines through a wall), unlike the baked block light, which is blocked correctly; use emitting blocks for static lamps and engine
  lights for things that move. `examples/voxel/lit_landscape.bb` uses all three together.
- **Streamed worlds with lighting** show a chunk once its 8 neighbours are loaded (its light and its border faces depend on them), so the visible area is one chunk smaller
  than the load radius. Define block types (emission, absorption) before the world is filled; they are read when chunks are lit.

## Limits and notes
- Each section mesh stays far below the engine's 65,535-vertex surface limit (worst case 49,152 vertices), which is why meshing is per section.
- No saving yet. `VoxSectionCount` counts sections that contain blocks; sections holding only light data are not counted.
- Design notes and the plan for the next slices: `.ai/DECISIONS.md` X24.
