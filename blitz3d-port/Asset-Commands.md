# Models and animation (glTF, GLB, FBX)

Modern model loading with PBR materials, skeletal animation (clips from the same or another file, crossfades, layers, masks, additive), morph targets, bone attachments, sky based lighting and sun shadows. `LoadAnimMesh` and `LoadMesh` pick the importer by extension. Not on the 32-bit Direct3D build. Design and stages: `docs/asset-pipeline-plan.md`.

```
 Modern model and animation commands: glTF / GLB / FBX models with PBR materials and skeletal animation (see docs/asset-pipeline-plan.md).
 Not on the 32-bit Direct3D build.
   LoadAnimMesh / LoadMesh accept .gltf .glb .fbx (the loaders live in asset/, no renderer dependency).
   LoadAnimClip(file$,index=0)         clip handle from a model or animation file; clips are bound to a model's skeleton by joint name when played
   ClipFileCount(file$)                clips in a file
   ClipCount(model) GetClip(model,i) FindClip(model,name$)   the clips that came with a model
   ClipName$(clip) ClipLength#(clip)
   PlayClip model,clip,speed#=1,loop=True,layer=0    CrossFade model,clip,seconds#,layer=0    StopClip model,layer=0,fade#=0
   SetClipWeight model,layer,w#   SetClipSpeed model,layer,s#   SetClipTime model,layer,t#   ClipTime#(model,layer)   SetLayerAdditive model,layer,on
   CreateBoneMask(model)  SetBoneMask mask,bone,weight#,recursive=True  SetLayerMask model,layer,mask  FreeBoneMask mask
   FindBone(model,name$)  BoneName$(model,bone)  BoneCount(model)  AttachToBone entity,model,bone,x#=0,y#=0,z#=0   (offset in the bone's own axes)
   SetPBR mesh,r#,g#,b#,metallic#,roughness#   give an ordinary mesh (CreateMesh, CreateCube ...) PBR lighting and shadows: colour 0..1 (times its vertex colours and texture 0), do not FreeEntity it afterwards
   SetPBRTextures mesh,normalTexture,metalRoughTexture,occlusionTexture   texture handles from LoadTexture (0 = none)
   AddModelPart model,file$      skin another model file (clothes, armour, hair) onto the same skeleton
   MorphCount(model) MorphName$(model,i) FindMorph(model,name$) SetMorphWeight model,i,w#
   PBRSky zr#,zg#,zb#, hr#,hg#,hb#, gr#,gg#,gb#   zenith, horizon and ground colours of the sky that lights and reflects in every model (image based lighting)
   PBRSun dx#,dy#,dz#, r#,g#,b#, intensity#     direction towards the sun, colour and brightness of its glint and ambient contribution
   PBRShadows size   PBRShadowParams distance#,bias#,normalBias#,strength#   PBRRenderShadows camera,light
                      sun shadows: size is the shadow map's side in pixels (0 = off); call PBRRenderShadows once per frame before RenderWorld with the directional light that casts them
   PBRIBL amount#   PBRTonemap mode,exposure#   strength of the sky light (1 = as set), output curve (0 linear, 1 ACES + gamma, 2 gamma)
   The classic lights (CreateLight) light the models in addition; AmbientLight does not affect them.
 Animation time: UpdateWorld(elapsed) advances models by elapsed/60 seconds (elapsed 1 = one frame at 60 Hz, as for the classic animation commands).
```

Demo: `samples/Source/Blitz3D/Assets/CharacterShowcase.bb` (needs the model packs in `models/`).
