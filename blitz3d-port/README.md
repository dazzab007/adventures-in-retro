# Blitz3D for macOS and Windows x64

The classic Blitz3D language and runtime on **macOS (Intel)** and **Windows x64**, with a compatibility layer for the **Xors3D** engine, modern rendering commands and a **voxel / terrain engine**. Graphics use SDL3 and OpenGL 3.3 (Vulkan, Direct3D 12 and Metal back ends are being added behind the same interface). The 32-bit Direct3D 7 build is unchanged.

## The command set

| Part | Commands | Pages |
|---|---|---|
| Blitz3D 2D and general commands | 351 documented | [Basic](Blitz3D-2D-Basic.md), [Maths](Blitz3D-2D-Maths.md), [String](Blitz3D-2D-String.md), [Text](Blitz3D-2D-Text.md), [Input](Blitz3D-2D-Input.md), [Bank](Blitz3D-2D-Bank.md), [File](Blitz3D-2D-File.md), [File/Stream](Blitz3D-2D-File-Stream.md), [Network](Blitz3D-2D-Network.md), [TCP (Network)](Blitz3D-2D-TCP-Network.md), [UDP (Network)](Blitz3D-2D-UDP-Network.md), [DirectPlay](Blitz3D-2D-DirectPlay.md), [DirectShow](Blitz3D-2D-DirectShow.md), [Sound/Music](Blitz3D-2D-Sound-Music.md), [Graphics](Blitz3D-2D-Graphics.md), [Image](Blitz3D-2D-Image.md), [Time](Blitz3D-2D-Time.md), [System](Blitz3D-2D-System.md), [Debug](Blitz3D-2D-Debug.md) |
| Blitz3D 3D commands | 238 documented | [Global](Blitz3D-3D-Global.md), [Texture](Blitz3D-3D-Texture.md), [Brush](Blitz3D-3D-Brush.md), [Mesh](Blitz3D-3D-Mesh.md), [Surface](Blitz3D-3D-Surface.md), [Camera](Blitz3D-3D-Camera.md), [Light](Blitz3D-3D-Light.md), [Pivot](Blitz3D-3D-Pivot.md), [Sprite](Blitz3D-3D-Sprite.md), [MD2](Blitz3D-3D-MD2.md), [BSP](Blitz3D-3D-BSP.md), [Plane](Blitz3D-3D-Plane.md), [Mirror](Blitz3D-3D-Mirror.md), [Terrain](Blitz3D-3D-Terrain.md), [Listener/Audio](Blitz3D-3D-Listener-Audio.md), [Entity Movement](Blitz3D-3D-Entity-Movement.md), [Entity Animation](Blitz3D-3D-Entity-Animation.md), [Entity Control](Blitz3D-3D-Entity-Control.md), [Entity State](Blitz3D-3D-Entity-State.md), [Entity Collision](Blitz3D-3D-Entity-Collision.md), [3D Maths](Blitz3D-3D-3D-Maths.md), [Graphics Mode](Blitz3D-3D-Graphics-Mode.md) |
| Xors3D compatibility | 1034 (996 implemented) | [overview](Xors3D-Overview.md) |
| Modern rendering (Gfx) | 16 | [Gfx-Modern-Commands](Gfx-Modern-Commands.md) |
| Voxel / terrain (Vox) | 93 | [Voxel-Commands](Voxel-Commands.md), [Voxel-Guide](Voxel-Guide.md) |
| ENet networking | 39 | [ENet-Networking](ENet-Networking.md) |

## Guides

- [Command conventions](Command-Conventions.md)
- [Architecture](Architecture.md): layers from BASIC source to back ends and how the back end is chosen
- [Models and animation](Asset-Commands.md): glTF/FBX, PBR, clips, crossfades, shadows
- [Samples pack](Samples-Pack.md): all Xors3D samples, a voxel world and a menu with F10/F11/F12 and a tour
- [Developer guide](Developer-Guide.md): building, testing, Windows CI, adding commands
- [Other runtime commands](Blitz3D-Other-Commands.md)

Generated from the sources by `tools/gen_wiki.py`; do not edit these pages by hand (edit the sources and regenerate).
