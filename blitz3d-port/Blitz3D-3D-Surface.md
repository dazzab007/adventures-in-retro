# Blitz3D 3D commands: Surface

The original Blitz3D command reference for this group, with the status in this port. Types: `%` integer, `#` float, `$` string.

## CreateSurface

`CreateSurface ( mesh[,brush] )`  


**Parameters**

- mesh - mesh handle
- brush (optional) - brush handle

Creates a surface attached to a mesh and returns the surface's handle.






Surfaces are sections of mesh which are then used to attach triangles to. You  must have at least one surface per mesh in order to create a visible mesh, however  you can use as many as you like. Splitting a mesh up into lots of sections allows  you to affect those sections individually, which can be a lot more useful than  if all the surfaces are combined into just one.

```blitzbasic
Graphics3D 640,480


SetBuffer BackBuffer()





mesh = CreateMesh()


surf = CreateSurface(mesh)





v0 = AddVertex (surf, -5,-5,0,  0  ,0)


v1 = AddVertex (surf,  5,-5,0,  1  ,0)


v2 = AddVertex (surf,  0, 5,0,  0.5,1)





tri = AddTriangle (surf,v0,v2,v1)





cam = CreateCamera()


MoveEntity cam, 0,0,-7





RenderWorld


Flip





WaitKey


End
```

## PaintSurface

`PaintSurface surface,brush`  


**Parameters**

- surface - surface handle
- brush - brush handle

Paints a surface with a brush.






This has the effect of instantly altering  the visible appearance of that particular surface, i.e. section of mesh, assuming  the brush's properties are different to what was applied to the surface before. 






See also: PaintEntity, PaintMesh.

## ClearSurface

`ClearSurface surface,[clear_verts][,clear_triangles]`  


**Parameters**

- surface - surface handle
- clear_verts (optional) - true to remove all vertices from the specified surface,  false not to. Defaults to true.
- clear_triangles (optional) - true to remove all triangles from the specified  surface, false not to. Defaults to true.

Removes all vertices and/or triangles from a surface.






This is useful for  clearing sections of mesh. The results will be instantly visible. 






After clearing a surface, you may wish to add vertices and triangles to it  again but with a slightly different polygon count for dynamic level of detail  (LOD).

## FindSurface

`FindSurface ( mesh,brush)`  


**Parameters**

- mesh - mesh handle
- brush - brush handle

Attempts to find a surface attached to the specified mesh and created with  the specified brush. Returns the surface handle if found or 0 if not.






See  also: CountSurfaces, GetSurface.

## AddVertex

`AddVertex ( surface,x#,y#,z#[,u#][,v#][,w#] )`  


**Parameters**

- surface - surface handle
- x# - x coordinate of vertex
- y# - y coordinate of vertex
- z# - z coordinate of vertex
- u# (optional) - u texture coordinate of vertex
- v# (optional) - v texture coordinate of vertex
- w# (optional) - w texture coordinate of vertex - not used, included for future expansion

Adds a vertex to the specified surface and returns the vertices' index number,  starting from 0.






x,y,z are the geometric coordinates of the vertex, and u,v,w are texture mapping coordinates.






A vertex is a point in 3D space which is used to connect edges of a triangle together. Without any vertices, you can't have any triangles. At least three  vertices are needed to create one triangle; one for each corner. 






The optional u, v and w parameters allow you to specify texture coordinates for a vertex, which will determine how any triangle created using those vertices will be texture mapped. The u, v and w parameters specified will take effect on both texture coordinate sets (0 and 1). This works on the following basis: 






The top left of an image has the uv coordinates 0,0. 



The top right has coordinates 1,0



The bottom right is 1,1.



The bottom left 0,1. 






Thus, uv coordinates for a vertex correspond to a point in the image. For example, coordinates 0.9,0.1 would be near the upper right corner of the image. 






So now imagine you have a normal equilateral triangle. By assigning the bottom left vertex a uv coordinate of 0,0, the bottom right a coordinate of 1,0 and the top centre 0.5,1, this will texture map the triangle with an image that fits it.






When adding a vertex its default color is 255,255,255,255.

```blitzbasic
Graphics3D 640,480


SetBuffer BackBuffer()





mesh = CreateMesh()


surf = CreateSurface(mesh)





v0 = AddVertex (surf, -5,-5,0,  0  ,0)


v1 = AddVertex (surf,  5,-5,0,  1  ,0)


v2 = AddVertex (surf,  0, 5,0,  0.5,1)





tri = AddTriangle (surf,v0,v2,v1)





cam = CreateCamera()


MoveEntity cam, 0,0,-7





RenderWorld


Flip





WaitKey


End
```

## AddTriangle

`AddTriangle ( surface,v0,v1,v2 )`  


**Parameters**

- surface - surface handle
- v0 - index number of first vertex of triangle
- v1 - index number of second vertex of triangle
- v2 - index number of third vertex of triangle

Adds a triangle to a surface and returns the triangle's index number, starting  from 0.






The v0, v1 and v2 parameters are the index numbers of the vertices  created using AddVertex. 






Depending on how the vertices are arranged, then the triangle will only be  visible from a certain side. Imagine that a triangle's vertex points are like  dot-to-dot pattern, each numbered v0, v1, v2. If these dots, starting from v0,  through to V2, form a clockwise pattern relative to the viewer, then the triangle  will be visible. If these dots form an anti-clockwise pattern relative to the  viewer, then the triangle will not be visible. 






The reason for having one-sided triangles is that it reduces the amount of  triangles that need to be rendered when one side faces the side of an object  which won't be seen (such as the inside of a snooker ball). However, if you  wish for a triangle to be two-sided, then you can either create two triangles,  using the same set of vertex numbers for both but assigning them in opposite  orders, or you can use CopyEntity and FlipMesh together.

```blitzbasic
Graphics3D 640,480


SetBuffer BackBuffer()





mesh = CreateMesh()


surf = CreateSurface(mesh)





v0 = AddVertex (surf, -5,-5,0,  0  ,0)


v1 = AddVertex (surf,  5,-5,0,  1  ,0)


v2 = AddVertex (surf,  0, 5,0,  0.5,1)





tri = AddTriangle (surf,v0,v2,v1)





cam = CreateCamera()


MoveEntity cam, 0,0,-7





RenderWorld


Flip





WaitKey


End
```

## VertexCoords

`VertexCoords surface,index,x#,y#,z#`  


**Parameters**

- surface - surface handle
- index - index of vertex
- x# - x position of vertex
- y# - y position of vertex
- z# - z position of vertex

Sets the geometric coordinates of an existing vertex.






This is the command  used to perform what is commonly referred to as 'dynamic mesh deformation'.  It will reposition a vertex so that all the triangle edges connected to it,  will move also. This will give the effect of parts of the mesh suddenly deforming.

## VertexNormal

`VertexNormal surface,index,nx#,ny#,nz#`  


**Parameters**

- surface - surface handle
- index - index of vertex
- nx# - normal x of vertex
- ny# - normal y of vertex
- nz# - normal z of vertex

Sets the normal of an existing vertex.

## VertexColor

`VertexColor surface,index,red#,green#,blue#[,alpha#]`  


**Parameters**

- surface - surface handle
- index - index of vertex
- red# - red value of vertex
- green# - green value of vertex
- blue# - blue value of vertex
- alpha# - optional alpha transparency of vertex (0.0 to 1.0 - default: 1.0)

Sets the color of an existing vertex.






NB. If you want to set the alpha individually for vertices using the alpha# parameter then you need to use EntityFX 32 (to force alpha-blending) on the entity.




See also: EntityFX.

## VertexTexCoords

`VertexTexCoords surface,index,u#,v#[,w#][,coord_set]`  


**Parameters**

- surface - surface handle
- index - index of vertex
- u# - u# coordinate of vertex
- v# - v# coordinate of vertex
- w# (optional) - w# coordinate of vertex
- coord_set (optional) - co_oord set. Should be set to 0 or 1.

Sets the texture coordinates of an existing vertex.

## CountVertices

`CountVertices ( surface )`  


**Parameters**

- surface - surface handle

Returns the number of vertices in a surface.

## CountTriangles

`CountTriangles ( surface )`  


**Parameters**

- surface - surface handle

Returns the number of triangles in a surface.

## VertexX

`VertexX# ( surface,index )`  


**Parameters**

- surface - surface handle
- index - index of vertex

Returns the x coordinate of a vertex.

## VertexY

`VertexY# ( surface,index )`  


**Parameters**

- surface - surface handle
- index - index of vertex

Returns the y coordinate of a vertex.

## VertexZ

`VertexZ ( surface,index )`  


**Parameters**

- surface - surface handle
- index - index of vertex

Returns the z coordinate of a vertex.

## VertexNX

`VertexNX# ( surface,index )`  


**Parameters**

- surface - surface handle
- index - index of vertex

Returns the x component of a vertices normal.

## VertexNY

`VertexNY# ( surface,index )`  


**Parameters**

- surface - surface handle
- index - index of vertex

Returns the y component of a vertices normal.

## VertexNZ

`VertexNZ# ( surface,index )`  


**Parameters**

- surface - surface handle
- index - index of vertex

Returns the z component of a vertices normal.

## VertexRed

`VertexRed# ( surface,index )`  


**Parameters**

- surface - surface handle
- index - index of vertex

Returns the red component of a vertices color.

## VertexGreen

`VertexGreen# ( surface,index )`  


**Parameters**

- surface - surface handle
- index - index of vertex

Returns the green component of a vertices color.

## VertexBlue

`VertexBlue# ( surface,index )`  


**Parameters**

- surface - surface handle
- index - index of vertex

Returns the blue component of a vertices color.

## VertexAlpha

`VertexAlpha# ( surface,index )`  


**Parameters**

- surface - surface handle 
- index - index of vertex

Returns the alpha component of a vertices color, set using VertexColor




See also: VertexRed, VertexGreen, VertexBlue, VertexColor.

## VertexU

`VertexU# ( surface,index [,coord_set] )`  


**Parameters**

- surface - surface handle
- index - index of vertex
- coord_set (optional) - UV mapping coordinate set. Should be set to 0 or 1.

Returns the texture u coordinate of a vertex.






See also: VertexV, VertexTexCoords

## VertexV

`VertexV# ( surface,index [,coord_set] )`  


**Parameters**

- surface - surface handle
- index - index of vertex
- coord_set (optional) - UV mapping coordinate set. Should be set to 0 or 1.

Returns the texture v coordinate of a vertex.






See also: VertexU, VertexTexCoords

## VertexW

`VertexW# ( surface,index )`  


**Parameters**

- surface - surface handle
- index - index of vertex

Returns the texture w coordinate of a vertex.

## TriangleVertex

`TriangleVertex ( surface,triangle_index,corner )`  


**Parameters**

- surface - surface handle
- triangle_index - triangle index
- corner - corner of triangle. Should be 0, 1 or 2.

Returns the vertex of a triangle corner.
