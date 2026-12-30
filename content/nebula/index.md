+++
title = 'Nebula'
date = 2026-02-06T00:00:00-00:00
draft = false
+++

## Introduction

![Nebula Logo Dark](nebula_logo_dark.png)

Nebula is a game engine for .NET, built around a GPU driven renderer using modern bindless techniques. It uses D3D12 on Windows and Metal on macOS.

If you are new here, start with the [tutorials](/nebula/tutorials/). They build a small game step by step, and show how to use the most common components. This page describes how everything behaves, and why we made it that way. To look up what a type can do, there is the [API reference](/nebula/api/).

### Overview

These are the parts that you will use the most. Everything else on this page belongs to one of them:

| | Description |
| -- | -- |
| `NebulaEngine` | Opens the window and runs the game. Has all of the other parts, such as `Assets`, `Physics`, `Audio` and `Network` |
| `IApp` | Your game. The engine calls its methods in a [fixed order](#order-of-a-frame) |
| `World` | All [entities](#entities) and their components. This is where most of a game happens |
| `Scene` | Entities and assets that belong together, such as a level, so that they can be [removed together](#scenes) |
| `AssetManager` | Loads [assets](#assets) and hands out a `Handle` for each |
| `SceneRenderer` | Draws the world, along with its lights, sky and [effects](#post-processing) |

Create materials with your own shaders, effects and pipelines within `IApp.Initialize`. Everything works the same without this while you develop, but [published games](#published-games) only contain the shaders of what exists by then.

## Minimum Requirements

On Windows, Nebula makes use of dynamic resources, D3D12 Feature Level 12_0 and Shader Model 6.6. This places hard minimum system requirements on the engine.
The recommended requirements bring in support for Enhanced Barriers. These are not currently used, but may become minimum requirements in the future.

| GPU | Minimum | Recommended |
|---|---|---|
| AMD | GCN4 | RDNA1 |
| Nvidia | Maxwell2 | Maxwell2 |
| Intel | Gen11 | Xe-HPG |
| Qualcomm | X1 | X1 |

On x86_64 we require more than the .NET 11 baseline, as physics steps are around 7% faster with AVX2. Any CPU from Intel Haswell (2013) or AMD Zen (2017) onwards should have this, apart from some budget Pentium and Celeron models. Published games will not start without it. On arm64 we use the .NET 11 baseline.

| CPU | Minimum |
|---|---|
| x86_64 | x86-64-v3 (AVX2) |
| arm64 | armv8.0-a + LSE |

Windows 10, 1909 is required (or Windows Server 2022). Please pay attention to the required revision numbers.

| Windows | Version | Revision |
|---|---|---|
| Windows 10 | 1909 | 1350 |
| Windows 10 | 2004 | 789 |
| Windows 10 | 20H2 | 789 |

On macOS we require version 14 and a GPU which supports Metal 3 with tier 2 argument buffers. Every Mac with Apple Silicon has one, as do some of the later Intel models. The engine will tell you on startup if yours does not.

## Technical Limits

The below table describes the technical limits of Nebula, you will most likely encounter GPU / CPU bottlenecks before you reach these limits.

| Area | Limit | Notes |
|---|---|---|
| Meshes | 16,384 | |
| Mesh LODs | 65,536 | Four for each mesh when all meshes are used. A single mesh can use up to 8 |
| Vertices | 256 MB | About 4.2 million static or 2.8 million skinned vertices. Positions are also stored separately in another 128 MB |
| Indices | 128 MB | About 33.5 million indices |
| Instances | 262,144 | All of them can be visible at once, and GPU memory is only used for those that exist. Those that share a mesh and material are drawn together |
| Skinned Instances | 1,024 | Up to 256 bones each |
| Materials | 65,536 | |
| Material Shaders | 65,536 | Each one has 4 pipelines that are compiled when the game starts, and 2 more for each custom mesh type it is used with, so in practice the loading time is what limits this. Materials can share a shader, with up to 64 bytes of parameters each |
| Mesh Types | 32 | Each mesh type has 4 pipelines per pass (128 in total), one for each combination of cutout and double sided materials |
| Lights | 1,024 | One is reserved for the sun. Pixels only check the lights that reach their part of the view, so many small lights are a lot cheaper than large ones |
| Sun Shadow Cascades | 4 | 2048 x 2048 each, or 1024 x 1024 with a lower [graphics quality](#graphics-quality) |
| Spot Light Shadows | 64 | At once, 16 by default (see `MaxLightShadows`). The spot lights which are largest on screen are used first. Point lights do not cast shadows yet |
| Particles | 262,144 | Shared by all emitters. New particles are not emitted while this is full |
| Particle Emitters | 1,024 | |
| Physics Bodies | 65,536 | |
| Assets | 65,536 | For each type of asset |
| Buffer & Texture Descriptors | 65,535 | A single buffer or texture can use more than one of these |
| Gizmos | 16,384 | Up to 2,048 of each type can be visible at once |


## Useful Resources

- https://asawicki.info/articles/state_of_gpu_hardware_2025.php


## Design Goals

Nebula is designed as a modern bindless GPU driven rendering engine. These are the ideas behind most of the decisions we make:

- **GPU driven**: Everything in the scene is stored in large persistent buffers on the GPU. The GPU decides what is visible and sets up its own draw calls, the CPU only sends what has changed. See [Renderer](#renderer)
- **Bindless**: Resources point towards each other via indices, instead of being bound before each draw. See [Bindless](#bindless)
- **Few pipelines**: Pipeline counts are kept low, and all shaders share a single root signature. See [Mesh Types & Pipelines](#mesh-types--pipelines)
- **Fast by default**: Instancing, levels of detail and culling happen automatically, there's nothing to set up for them in your game
- **No garbage**: The engine should not allocate any managed memory while running a frame, as this leads to pauses from the garbage collector. We try to keep allocations low everywhere else as well

## Renderer

Nebula uses a clustered forward renderer. Every surface is drawn and lit in a single pass, with a depth pre pass in front of it so that we only light the pixels which end up on screen. We use this over a deferred
renderer as it works well with MSAA, allows for [materials with their own shading](#custom-material-shaders) (such as water), and does not need a large set of textures to store every surface property.

The `SceneRenderer` brings all of this together. Create one within `IApp.Initialize`, add at least one [effect](#post-processing), and call its `LateUpdate`, `Render` and `Resize` methods from the matching ones in your app.

### Bindless

In a more traditional renderer you would bind the textures, material and mesh before each draw. This means the CPU has to be involved in every single draw, and that objects can only be drawn together when they
share everything. In Nebula nothing is bound per object. All of the data is already on the GPU, and shaders follow a chain of indices to find what they need:

1. The draw provides an id, which is used to look up the instance in the visible instances (see [Draw Ids](#draw-ids))
2. The **Instance** contains the transform, and points to a mesh, material and optional bone matrices
3. The **Mesh** contains where its vertices start in the global vertex buffer. The vertex shader reads these itself, there is no input layout
4. The **Material** contains its properties, along with the descriptor index of each texture and sampler

All meshes share a global vertex and index buffer (inspired by id Tech and other modern renderers). This means objects with completely different meshes and textures can be part of the same `DrawIndexedInstancedIndirectMulti` call. The CPU issues
one of these for each pipeline in a pass, instead of one draw for each object.

Because of this, every shader can also share a single root signature. This follows a similar approach to Frostbite and Cyberpunk 2077:

| Register | Contents |
|---|---|
| `b0` | 128 byte root constant, this is mostly the descriptor indices of the global buffers |
| `b1` | A single number that each indirect command can set for itself |
| `b2` and up | Constant buffers. For the scene these are the camera, shadow data and lights |

See [Descriptor Heaps & Descriptor Handles](#descriptor-heaps--descriptor-handles) for how to use this in your own shaders, and [Global Buffers](#global-buffers) for what each buffer contains.

### Passes

These are the passes that make up a frame, in order. The labels are what you will find in the debug view, or in a tool such as RenderDoc or PIX.

| Pass | Label | Description |
|---|---|---|
| Culling | `Nebula::Pass::Dispatch` | A compute shader checks every instance against the view of the camera and each shadow cascade, and selects a level of detail |
| Build Draws | `Nebula::Pass::BuildDraws` | Turns every group of visible instances into an indirect draw, see [Automatic Instancing](#automatic-instancing) |
| Light Culling | `Nebula::Pass::LightCulling` | Finds which lights reach each part of the view, see [Light Clusters](#light-clusters) |
| Sun Shadows | `Nebula::Pass::Shadow0` to `Shadow3` | Draws depth from the direction of the sun, once for each cascade. The last one covers the largest area, so it usually takes the longest |
| Light Shadows | `Nebula::Pass::LightShadow` | Draws depth from each spot light with shadows. These are culled in batches of 4, with a `LightDispatch` and `LightBuildDraws` pass before each |
| Depth Pre Pass | `Nebula::Pass::Pre` | Draws only the depth of the scene |
| Color | `Nebula::Pass::Color` | Draws the sky and the scene with all of its lighting, followed by transparent objects. Also outputs normals for use in effects |
| Transparent | `Nebula::Pass::Transparent` | Draws transparent objects, only when one of them needs the depth of what is behind it (such as water). Otherwise they are part of the color pass |
| Gizmos | `Nebula::Pass::Gizmos` | Draws debug shapes on top of the scene |
| Post Processing | `Nebula::Pass::` and the name of the effect | Runs the chain of effects. Particles are drawn part way through this |
| Upscale | `Nebula::Pass::Upscale` | Only on low [quality](#graphics-quality), where the scene is smaller than the window |

Effects with more than one pass have a name for each. Bloom makes the image smaller with `BloomDown0` to `BloomDown5` and larger again with `BloomUp4` to `BloomUp0`, before `Bloom` adds it to the scene. A blur has `Horizontal` and `Vertical` at the end, and `UIBackdropDown` and `UIBackdropUp` are for the frosted glass of the UI.

Passes with the same name are added up in the GPU debug window. We always measure these, as it only takes around 0.06 ms of CPU time each frame, and makes no measurable difference on the GPU.

A few of these deserve more of an explanation.

#### Depth Pre Pass

Lighting a pixel is by far the most expensive part of drawing it, so we don't want to do this for something that is then covered by another object. The pre pass uses a much smaller shader that for most meshes only reads positions (these have
[their own buffer](#vertex-positions)), and leaves us with the depth of the closest surface for every pixel. The color pass can then skip everything behind it.

Materials with a cutout are the exception, as we have to read their texture to know which parts are there. This also only happens in the pre pass. The color pass draws a cutout pixel only when its depth is exactly the
same. When MSAA is enabled the pre pass also decides how many samples are covered, which gives leaves and fences smooth edges.

Depth is reversed, so 1 is at the near plane and 0 is far away. Floating point numbers are most precise close to 0, and perspective moves almost all of the precision towards the near plane. Reversing it makes these two
cancel each other out, so there is much less z-fighting in the distance. Keep this in mind when writing your own effects, a larger depth is closer to the camera. Shadow maps are not reversed.

#### Transparent Objects

Blending only gives the correct result from back to front, which doesn't work with instances that are grouped by mesh and material. Because of this transparent objects are not culled or grouped on the GPU, they are instead
sorted on the CPU and each is a draw of its own. This makes them a lot more expensive than opaque objects. If a texture is either fully visible or not there at all, use a cutout material instead.

Double sided transparent objects are drawn twice, first the back faces and then the front. The back of an object is always behind its front, so there's no need to sort its triangles.

#### Reading Depth

Water changes with the depth of what is below it, so it needs to read the depth of the scene while being drawn. A pass can't read the depth that it is also writing to, so when any visible object needs this we finish the color pass
first and resolve the depth, and then draw all transparent objects in a pass of their own. They have to stay together, as otherwise they would not be blended in the right order. Scenes without any of these skip this entirely.

Surfaces that bend light (such as water and solid glass) also need the color of what is behind them. For these we keep a copy of the color pass, which is only made while one of them is visible. This copy only has what is solid, as the transparent objects are drawn after it.

### Cameras

What is on the screen comes from the entity with a `Camera3D`. Give it a `Transform3D` and a `Projection` as well, by default it has perspective. The aspect ratio is updated by the renderer before each frame, so you can create a camera or replace its projection at any time.

The camera isn't always where its entity is. In first person the entity is at the feet of the player, and an orbit camera is some distance away from what it looks at. Use `GetPosition` when you need to know where it looks from, such as for a ray cast:

```csharp
ref var camera = ref entity.Get<Camera3D>();
var origin = camera.GetPosition(entity.Get<Transform3D>());

if (engine.Physics.CastRay(origin, camera.GetForwardDirection(), maxDistance: 3f, out var hit)) Use(hit.Entity);
```

There are two components that move a camera:

| Component | Description |
| -- | -- |
| `CameraController` | Orbits around a point, for editors and looking at things. Set `IsActive` to `false` while a menu is open |
| `FirstPersonController` | Looks around with the mouse and walks with a [`CharacterController`](#characters). Only does so while the cursor is captured, see `engine.Window.CaptureCursor` |

A child of the camera moves along with it and turns left and right, but does not look up and down. This is because the transform of a player is also used for its body, which should not tip over when looking at the ground. For anything that should stay at the same place on the
screen, such as what a player holds, use `AttachedToCamera` instead:

```csharp
lantern.Add(new AttachedToCamera(camera, new Vector3(0.5f, -0.35f, -1.1f), Quaternion.Identity));
```

The position is to the right, up and back from the camera, and without a rotation -Z points to where it looks. This is applied after everything has been updated, so it never lags a frame behind. The `NearPlane` of the camera is 0.1 by default, lower it if parts of what you hold are cut off.

### Orthographic Cameras

The projection of a camera is either a `PerspectiveProjection` or an `OrthographicProjection`. The latter shows everything at the same size no matter how far away it is, which is what you want for a map or an isometric game:

```csharp
Projection.Orthographic(new OrthographicProjection { Height = 20f })
```

`Height` is how much of the world is visible from top to bottom in world units, and the width follows from the size of the window. Moving the camera closer makes nothing larger, so change the height to zoom instead (`CameraController` does this for you). The
position of the camera still matters, as anything behind it is not drawn. Place it far enough away for everything to be in front of it.

A few parts of the renderer work differently without perspective:

- Levels of detail only depend on the size of an object and `Height`, as the distance has no influence on the size on screen
- The shadow cascades all cover the same distance. With perspective the closest ones are much shorter, as that is where shadows need the most detail
- The camera looks in the same direction everywhere, so the sky behind the scene is a single color

A camera can also look straight down. There is no up in the world to turn the image by in this case, so the yaw of the camera decides what is at the top of the screen.

### 2D Games

There is no separate renderer for 2D. A sprite is a flat mesh with an unlit material, seen by an orthographic camera, so everything else in the engine still works with it. A few things are different from a 3D game:

- Set the `Sampler` of materials to `SamplerType.NearestClamp`, pixel art is blurry otherwise.
- Set `IsToneMapped` to `false` on the `HDREffect`. It makes bright light fit on the screen, which also changes the colors of everything that isn't light. Without it you get exactly the colors of your textures. Leave out `BloomEffect` as well, unless you want white things to glow.
- `GetRay` on the camera gives you what is below the mouse. Without perspective the origin is already the position in the world. It works for 3D as well, pass the result to `CastRay` to find out what was clicked.

If you draw on the CPU, such as for a map or a simulation, `WritePixels` replaces everything in a texture. This can be done in every frame:

```csharp
engine.GraphicsContext.WritePixels(texture, colors);
```

The Falling Sand scene of the playground does all of this. We don't have a way to draw a lot of small sprites from one texture yet.

### Automatic Instancing

Objects that look the same are drawn with a single instanced draw. There is nothing to set up for this: add entities with a `Renderable` as usual, and the engine finds out which of them can be drawn together.

Objects end up in the same draw if they share all of these:

- **Mesh**: The same `Handle<Mesh>`. Each level of detail is a draw of its own.
- **Material**: The same `Handle<PbrMaterial>`. Two materials with the same values still count as different ones.
- **Pipeline**: Follows from the type of the mesh (such as static or skinned) and the kind of material, so it's always the same if the other two are.

Skinned objects are drawn together as well, even if each plays another animation. Transparent objects are not, as they have to be drawn in order from back to front.

This matters most for the depth and shadow passes, where the number of draws is the limit rather than the pixels. To get the most out of it, create a material once and use its handle for many objects, instead of creating one for each object. Objects that share nothing still work, each is then a draw of its own.

If you write a vertex shader, don't use `SV_InstanceID` to find the instance. In Direct3D it starts at 0 for every draw and ignores the first instance, see [Draw Ids](#draw-ids) for what to use instead.

### Levels of Detail

Objects that are small on screen are drawn with fewer triangles. This is automatic as well:

- **Built-in shapes**: Spheres, capsules and cylinders get levels with half as many segments each.
- **Imported models**: Static and skinned models are simplified while loading, up to 4 levels by default (`LodCount` for static models). Skinned models also keep what they need to bend at their joints.

A simpler level is used once it is less than about half a pixel away from the full mesh, so the switch should not be visible. The size on screen, field of view and resolution are all taken into account. Shadows [use the same level](#what-casts-shadows) as the camera.

Use `DetailScale` on the `SceneRenderer` to trade quality for speed. Lower values than 1 switch to simpler levels earlier, and `float.PositiveInfinity` always draws the full mesh.

### Mesh Types & Pipelines

Pipelines are managed by the `RenderPipelineRegistry`, available as `Pipelines` on the `SceneRenderer`. Each pipeline is registered for a combination of:

- **Pass**: `Scene`, `Pre`, `Shadow`, `LightShadow` or `Transparent`
- **Mesh Type**: Which kind of vertices the mesh has
- **Material Variant**: If the material is a cutout, double sided, both or neither

The built-in mesh types register the following:

| Mesh Type | Scene | Pre | Shadow & Light Shadow | Transparent |
|---|---|---|---|---|
| Static | 4 variants | 4 variants | 4 variants | Front & back |
| Skinned | 4 variants | 4 variants | 4 variants | Front & back |
| Billboard | Yes | - | - | - |

When we talk about a mesh type we really only care about what its vertices look like. The `VertexLayoutRegistry` keeps a mapping between a number and a vertex layout, so meshes only have to store the number. This is why
types are defined as an enum with an underlying type of `uint`, the generics are only needed when registering and not while rendering. It also allows the GPU to work with them, as the pipeline of an instance is just another number.

We only create new variants for something the hardware needs to know upfront, such as which faces to cull. Everything else is a flag on the material which the shader checks. Fewer pipelines means fewer state changes and less to compile.

Within a pass, pipelines are drawn in the order they were registered. Billboards always stay last, as they are blended with what is behind them.

### Custom Mesh Types

A vertex of a static mesh is 64 bytes. This has everything that most meshes need, but is a waste for something like a meadow with a million vertices. You may also want to move vertices on the GPU, such as grass in the wind.
For both of these you can add a mesh type with vertices of your own. They are then drawn like any other mesh, with materials, lights, shadows, instancing and culling.

It takes a vertex, an enum for the type and a processor which knows where the position is:

```csharp
public enum MyMeshType : uint
{
    // 0 to 2 are used by the built-in types
    Grass = 3,
}

[StructLayout(LayoutKind.Sequential)]
public struct GrassVertex
{
    public Vector3 Position;
    public uint Color;
}

public sealed class GrassVertexProcessor : IVertexProcessor
{
    public uint VertexStride => (uint)Unsafe.SizeOf<GrassVertex>();

    // How far the shader moves the vertices
    public float MaxMovement => 0.5f;

    public void UnpackPositions(ReadOnlySpan<byte> rawBuffer, Span<Vector4> positions)
    {
        var vertices = MemoryMarshal.Cast<byte, GrassVertex>(rawBuffer);
        for (var i = 0; i < vertices.Length; i++) positions[i] = new Vector4(vertices[i].Position, 1f);
    }
}
```

The shader has a single function, which turns your vertex into one that the engine understands. Everything it returns is in the world, so this is also where the transform of the entity is applied:

```slang
#include "Nebula/Shaders/Scene/mesh.slang"

struct GrassVertex
{
    float3 position;
    uint color;
};

MeshVertex getVertex(MeshVertexInput input)
{
    let vertex = input.load<GrassVertex>();

    MeshVertex output;
    output.position = input.instance.toWorld(float4(vertex.position, 1.0)).xyz;
    output.position.x += 0.3 * vertex.position.y * sin(scene.time * 2.0 + output.position.x);

    output.normal = float3(0.0, 1.0, 0.0);
    output.tangent = float3(1.0, 0.0, 0.0); // Only for normal maps
    output.uv0 = float2(0.0);
    output.color = float4(vertex.color & 0xFF, (vertex.color >> 8) & 0xFF, (vertex.color >> 16) & 0xFF, 255.0) / 255.0;

    return output;
}
```

Register the type in `IApp.Initialize`, right after creating the `SceneRenderer`. Published games only contain the shaders of what exists by then. From there it's the same as with any other mesh:

```csharp
_sceneRenderer.RegisterMeshType<GrassVertex, MyMeshType>(MyMeshType.Grass, new GrassVertexProcessor(), "Assets/Shaders/grass.slang");

var grass = engine.Assets.Add(MeshData.Create("grass", MyMeshType.Grass, vertices, indices));
engine.World.CreateRenderable("grass", grass, material, Transform3D.Identity);
```

We could have asked for a vertex shader in each pass instead, but then the depth pre pass, the shadows and the scene all need to agree on where a vertex is. If they are off by the smallest amount there will be holes in the mesh, or a shadow
that doesn't move. With a single function they can't be different, and your game doesn't need to know how any of our passes work. There are a few things to look out for:

- Always return the same position within a frame. Use `scene.time` for anything that moves, it doesn't change between passes.
- Set `MaxMovement` when the shader moves vertices. Culling happens before your shader runs, so without this a mesh will disappear while a part of it is still on the screen.
- `input.getParameters<T>()` returns what was passed to `SetMeshParameters` on the material, such as how strong the wind is. This works with any material, but the fields [aren't checked](#checking-parameters). It's separate from `SetParameters`, which is for the [shader of the material](#custom-material-shaders), so that a glass flag can have both.
- The size of a vertex has to be a multiple of 4 bytes, as this is what shaders can read.
- To load your type from model files, implement `PackVertices` as well and set the `type` in your [asset options](#asset-options) to the name in the enum. These also get [levels of detail](#levels-of-detail), while a mesh from `MeshData.Create` only has the [ones you give it](#a-million-blades-of-grass).
- Materials with a [custom shader](#custom-material-shaders) work as well. The vertices come from the shader of your type and the pixels from the one of the material, so neither has to know about the other. These pipelines are created when something is first drawn with that combination.
- There can be up to 32 mesh types, including the built-in ones. Each one adds 18 pipelines, but only the ones that are used will be created.

The Custom Meshes scene of the playground has a meadow and some flags which share a type with 16 bytes for each vertex.

##### A Million Blades of Grass

It's best to put many small things into one mesh. The meadow has patches of 2 by 2 meters with 450 blades each, so a million blades are only 2,304 instances. There are three different patches which are turned in four ways, so all of the vertices together take less than a megabyte.
An instance for each blade also works, but there can only be 262,144 of them and every one has to be culled. With the same 217,000 blades a frame takes 5.4 ms like this, instead of 3.8 ms with patches.

Give the mesh levels of detail, as most of the blades are far away. They share the vertices and each has its own range of the indices:

```csharp
// The first 9,000 indices are all of the blades, the others have fewer that are wider
MeshLodData[] lods = [new(0, 9000, 1f), new(9000, 1500, 0.26f), new(10500, 750, 0.11f)];

var grass = engine.Assets.Add(MeshData.Create("grass", MyMeshType.Grass, vertices, indices, lods));
```

The last value is how large the mesh has to be on the screen, where a bounding sphere with a radius of 1 is half of the height. Below that the next level is used, and the value of the first one is ignored. It can be more than 1 for something next to the camera. The engine can't do this part for you, as simplifying a blade of grass only makes it disappear.

Blades are visible from both sides, so set `IsDoubleSided` on the material. The normal of the back is usually turned around, which makes half of the blades dark when all normals point up. `KeepsNormals` turns that off, and is a lot cheaper than having each triangle twice.

Set `UsesSmallShadowFilter` as well. The [shadows of the sun](#filtering--bias) are smoothed by reading 64 texels for each pixel, or half of that when none of them are in a shadow. Nearly every pixel of a meadow is next to one, so at 4K this is about half of the color pass.
With this setting only 16 are read. The edges are a bit sharper, but these are too small to see on a blade of grass. It works for any material, so leaves can use it too.

These are the times of the scene on an RTX 3070 at 1080p, including the shadows and all effects:

| Distance | Blades | Instances | Frame |
| -- | -- | -- | -- |
| 48 m | 1,036,800 | 2,304 | 3.2 ms |
| 96 m | 4,147,200 | 9,216 | 3.6 ms |
| 192 m | 16,588,800 | 36,864 | 4.0 ms |
| 480 m | 103,680,000 | 230,400 | 7.6 ms |

The last one is close to the most instances there can be. More blades in each patch would go further, until the triangles are what takes the time.

##### An Endless Meadow

The grass covers the whole landscape, but there are only patches in a square around the camera. When the camera moves to the next patch, the row that is now too far behind it is moved to the front. We only change the `Transform3D` of these, so nothing is created or removed while walking around.
The GPU already skips everything outside of the view, so there is no need to know where the camera is looking.

There are two things that hide this from the player. How a patch is turned only depends on where it is, so the same grass is there when you come back. The shader also makes the blades lower the closer they are to the limit, as whole patches would appear at once otherwise. It uses `scene.cameraPosition`, which is the same in every pass:

```slang
let height = saturate(4.0 - 4.0 * length(position.xz - scene.cameraPosition.xz) / wind.distance);
```

The hills are a normal mesh that is made from a height map, and the same heights are used for physics with `PhysicsShape.CreateHeightField`. Each patch is tilted to lie on the ground below it. This only works because a patch is small and always within one square of the height map, a larger one would float above the ground in some places.

##### Your Own Pipelines

If you want something to be drawn in a completely different way, register the vertices with the `VertexLayoutRegistry` and add a `SlangRenderPipeline` for each pass it should be part of. This is what `RegisterMeshType` does for you:

```csharp
var layouts = engine.World.UniformProvider.GetUniform<VertexLayoutRegistry>();
layouts.Register<TerrainVertex, MyMeshType>(MyMeshType.Terrain, new TerrainVertexProcessor());

_sceneRenderer.Pipelines.RegisterPipeline(RenderPassType.Pre, MyMeshType.Terrain, new TerrainDepthPipeline(engine, logger));
_sceneRenderer.Pipelines.RegisterPipeline(RenderPassType.Scene, MyMeshType.Terrain, new TerrainPipeline(engine, logger));
```

Materials will use the pipeline without a variant if there isn't one registered for theirs.

### Wireframe

Set `IsWireframe` on the engine to only draw the edges of triangles, in any scene and with any material. This makes it easy to see when a level of detail changes, or if a mesh has a lot more triangles than it needs. How triangles are filled is a part of the pipeline, so the ones in use are created again when this changes. That frame takes a bit longer, which is fine for something that is only for debugging. The sky, billboards, particles and shadows stay as they are.

### Graphics Quality

A laptop with an integrated GPU has a fraction of the speed of a desktop, so the same settings can't work well on both. `engine.Quality` changes the parts of the renderer that take the most time on a slow GPU:

| | Low | Medium | High |
| -- | -- | -- | -- |
| Resolution of the scene | 2/3 of the window | Full | Full |
| Multisampling | 2x | 2x | 4x |
| Sun shadow maps | 1024 x 1024 | 1024 x 1024 | 2048 x 2048 |
| Samples for the shadow of the sun | Up to 16 | Up to 64 | Up to 64 |
| Shadow maps of all other lights | 2048 x 2048 | 2048 x 2048 | 4096 x 4096 |
| Samples for ambient occlusion | 8 | 16 | 16 |

By default this is low for integrated GPUs and high for everything else. Set `Quality` within your `EngineConfig` to choose it yourself, or change it at any time from your settings menu. The UI is always drawn at the full resolution of the window, as small text would be hard to read otherwise.

We only have three steps on purpose. Each combination of settings has to look good and be tested, which is not possible if all of them can be changed on their own. What a game can choose freely are the effects, see [Turning Effects On & Off](#turning-effects-on--off).

The exception is `engine.IsMultisampled`, which turns off multisampling no matter the quality. Use this for anything flat such as a 2D game made of images, as there are no edges to make smooth. Without it we also draw directly to the depth texture that effects read, so there is no copy to make at the end of the color pass. A copy is only needed while something [reads the depth](#reading-depth) as it is drawn.

### Lights

A light is an entity with a `LightComponent`. There are three types of them, each with a method that creates it:

| Type | Description |
| -- | -- |
| `Directional` | Reaches everything from the same direction, use this for the sun. The first one in the world is the sun of the [sky](#sky) and has [shadows](#sun-shadows) |
| `Point` | Shines in all directions |
| `Spot` | A cone towards where the entity faces, which is +Z without a rotation. Can have [shadows](#light-shadows) |

```csharp
world.CreateLight("sun", LightComponent.Directional(color, intensity: 2.5f), new Vector3(-0.5f, -1f, -0.3f));
world.CreateLight("bulb", LightComponent.Point(color, intensity: 6f, range: 12f, radius: 0.1f), position);
world.CreateLight("lamp", LightComponent.Spot(color, intensity: 20f, range: 15f, outerAngle: 40f, innerAngle: 20f) with { CastsShadows = true }, position, pointingDown);
```

- A directional light has no position, so it shines along the one of its transform. Only the direction of it matters and not how long it is, without any it shines straight down
- The `Range` is where a light has completely faded out, at a quarter of it the light has about half of its brightness. Keep it as short as you can, a light that does not reach a pixel costs almost nothing
- The `Radius` is how large the light itself is. Larger lights have larger highlights and a softer edge between the lit and the dark side of an object, but aren't any brighter

On top of these there is a light that comes from everywhere, which you can set with `AmbientColor` and `AmbientIntensity` on the `SceneRenderer`. Without it anything that no light reaches would be black.

### Sky

Without a sky everything behind the scene is black. Set one on the `SceneRenderer`, and change its colors at any time to follow the time of day:

```csharp
sceneRenderer.Sky = new Sky
{
    ZenithColor = new Vector3(0.1f, 0.28f, 0.7f),
    HorizonColor = new Vector3(0.5f, 0.68f, 0.9f),
    StarBrightness = 0f,
};
```

This is a simple gradient with the sun and stars on top of it. The sun is always where the directional light comes from and has the same color, so you only need to move the light. `SunSize` is how large it is, and `SunGlow` how much brighter the sky is around it.

With a low `SunVisibility` the sun is behind clouds: it glows less in both the sky and the fog, and has a weaker lens flare. The light on objects does not change with it, as only your game knows how much of it should come through the clouds.

The sky also does not light the scene by itself, so change the ambient light together with it. Set `HasHorizon` to `false` when there is no ground, such as in space.

### Particles

Fire, smoke, rain and sparks are made of particles. Add a `ParticleEmitter` to an entity, or use `CreateParticles`:

```csharp
world.CreateParticles("smoke", new ParticleEmitter
{
    Rate = 14f,
    MinAge = 3f,
    MaxAge = 5f,
    MinVelocity = new Vector3(0.1f, 1f, -0.1f),
    MaxVelocity = new Vector3(0.4f, 1.5f, 0.1f),
    MinSize = 0.5f,
    MaxSize = 0.9f,
    EndScale = 3.5f,
    FadeIn = 0.25f,
    StartColor = new Vector4(0.2f, 0.2f, 0.2f, 0.22f),
    EndColor = new Vector4(0.3f, 0.3f, 0.3f, 0f),
}, position);
```

| Settings | What They Change |
| -- | -- |
| `Rate`, `MinAge`, `MaxAge` | How many there are per second, and how long each of them lasts |
| `Shape`, `ShapeSize` | Where they start |
| `MinVelocity`, `MaxVelocity`, `Spread` | How they start to move. The velocity rotates together with the entity, and `Spread` moves them away from its center |
| `GravityScale`, `Drag`, `Turbulence` | What moves them after that. With a negative gravity they rise |
| `MinSize`, `MaxSize`, `EndScale` | How large they are, and how much of this is left at the end |
| `StartColor`, `EndColor`, `FadeIn` | Their color and opacity. More than 1 makes them glow |
| `Spin`, `Stretch` | Turns them, or makes them as long as the way they move, such as for sparks and rain |
| `Collides`, `Bounce`, `MaxAgeAfterHit` | What happens when they hit something. A short `MaxAgeAfterHit` is good for drops of water that splash |
| `Softness` | From which distance to a surface they fade out, as there would be a hard line where the two meet otherwise |
| `IsAdditive` | Adds them to what is behind instead of covering it. Use this for anything that glows |
| `Texture` | What they look like, a soft circle by default |

`Burst` emits a number of particles at once, such as for an explosion. An emitter with a `Rate` of 0 does nothing except for its bursts.

Particles only exist on the GPU. The CPU sends how many new ones there are and nothing else, so an emitter with ten thousand particles costs your game as much as one with ten. There are a few things that follow from this:

- Your game can't know where a particle is. If something has to be hit, use a body or a ray cast for it and particles only for how it looks
- Collisions use the depth of the scene, which only has what the camera can see. Particles will fall through anything that is hidden behind something else
- Particles stay in the world when their emitter moves or is deleted, so the smoke of a rocket is left behind it. For something that has to move with an entity, such as a muzzle flash, use a small mesh instead
- Lights have no effect on particles. Match their color to how bright the scene is, or smoke will glow at night

`sceneRenderer.Particles.Clear` removes all of them at once, which you want to do when switching between levels.

### Custom Material Shaders

Not everything looks like a physically based material. A `MaterialShader` replaces how a material is drawn with a fragment shader of your own, for things such as stylised water, force fields or holograms. This only works for objects that
are not solid at the moment. Solid ones are culled and drawn by the GPU, and also have to be part of the depth pre pass and the shadows, so a custom shader there would need a lot more than a single fragment shader.

The water that comes with the engine is one of these as well. Most games want their water to look a certain way, so you are able to replace it with your own. To use ours:

```csharp
var water = engine.Assets.Add(MaterialShader.CreateWater());

var material = new PbrMaterial("lake")
{
    Shader = water,
    DiffuseColor = new Vector4(0.02f, 0.16f, 0.2f, 0.7f), // The alpha is how much is hidden after one meter
    Roughness = 0.1f,
};

material.SetParameters(new WaterParams { FoamDepth = 0.3f });

var lake = engine.Assets.Add(material);
```

There is foam wherever the water is not as deep as `FoamDepth`, such as along the shore and around anything that floats. It only knows how deep the water is along the view, so there is no foam on the far side of an object with steep
sides. Foam is off by default, as water like a glass of it or a clean pool does not have any.

To write your own, create a `MaterialShader` with the path to your file. This one is a force field that glows where it touches something:

```csharp
[StructLayout(LayoutKind.Sequential, Pack = 4)]
public struct ForceFieldParams
{
    public Vector3 Color;
    public float GlowDistance;
}

// ...

var forceField = engine.Assets.Add(new MaterialShader("ForceField", "Assets/Shaders/force_field.slang") { ReadsDepth = true });

var shield = new PbrMaterial("shield") { Shader = forceField, IsDoubleSided = true };
shield.SetParameters(new ForceFieldParams { Color = new Vector3(0.2f, 0.6f, 1f), GlowDistance = 0.5f });
```

`material.slang` has everything else, including the vertex shader:

```slang
#include "Nebula/Shaders/Scene/material.slang"

struct ForceFieldParams
{
    float3 color;
    float glowDistance;
};

[shader("fragment")]
FragmentOutput fragmentMain(VertexOutput input)
{
    let params = resources.getParameters<ForceFieldParams>(input.materialIndex);

    let glow = saturate(1.0 - length(getRayBehind(input)) / params.glowDistance);
    let alpha = lerp(0.1, 0.9, glow);

    FragmentOutput output;
    output.color = float4(params.color * alpha, alpha);
    output.normal = packViewNormal(input.worldNormal);

    return output;
}
```

These are available in your shader:

| Name | Description |
|---|---|
| `resources.materials[input.materialIndex]` | Everything that is set on the `PbrMaterial`, such as its color and textures |
| `resources.getParameters<T>(input.materialIndex)` | The struct from `SetParameters`, which can be up to 64 bytes. The fields need the [same names and types](#checking-parameters), in the same order |
| `createSurface` & `getLighting` | The same lighting as any other material, with shadows and all of the lights that reach it |
| `getRayBehind(input)` | The way from the surface to what is solid behind it. This is what makes foam, soft edges and deeper water possible |
| `getBentPixel(input, offset)` | For surfaces that bend light, the pixel to use for what is behind them. The offset is how far to the side it looks, in world units. Anything in front of the surface is never used |
| `getPixelBelowWater(input, flatNormal, normal)` | The same for water, where the difference between the two normals is how much the ripples bend what is below. Can be used instead of `getBentPixel` |
| `getColorBehind(pixel)` | The color of what is solid at that pixel. `getRayBehind` can also take a pixel, so that the depth matches the color |
| `scene.time` | For anything that moves |

There are three settings, all of them are off by default:

- `ReadsDepth` is needed for `getRayBehind`. It moves all transparent objects to [a pass of their own](#reading-depth) while one of these is visible, so leave it off if you don't need the depth.
- `ReadsColor` is needed for `getColorBehind`, and includes `ReadsDepth`. It makes a copy of the screen while one of these is visible, which takes around 0.04 ms at 1080p on our test machine.
- `WritesDepth` is for surfaces that hide most of what is behind them, such as water. Effects such as fog and SSAO will then use the surface instead of what is behind it. Nothing else transparent is visible through it, so these are drawn before the other transparent objects.

##### Checking Parameters

The struct in C# and the one in the shader only share their bytes, so with a different order the shader would read the wrong values without any error. That's why we compare the two during development, as soon as both are known. It's an error if they are different, and says which field is wrong:

```
The parameters of a material are different from the ones in its shader 'Star': StarParams has 'float CellCount' where Star in the shader has 'float speed'.
```

- Names have to be the same as well, except for upper and lower case. Two numbers that were swapped would look right otherwise.
- When you change the struct in a shader while the game is running, the previous version stays in use until both are the same again.
- `float`, `int`, `uint`, `Vector2` to `Vector4`, `Quaternion`, `Matrix4x4` and enums can be compared. For anything else only the name is. Use a `uint` for a `bool`, as they don't have the same size.
- A single number or vector works without a struct, and only its type is compared.
- `getParameters` has to be in the file of the shader itself and not in one that it includes. The struct can be anywhere.
- Published games don't check any of this, as their shaders were already compiled.

This is only for the shader of a material. The parameters of [effects](#custom-effects) and those that a [custom mesh type](#custom-mesh-types) reads aren't compared yet.

##### Good To Know

- The color has to be multiplied by the alpha already (premultiplied). An alpha of 0 with a color adds light, which works well for glowing things.
- Create your shaders within `IApp.Initialize`, as [published games](#published-games) only include those that exist by then. Changes are picked up while the game is running in development builds.
- Many materials can share the same shader, each with its own parameters.
- Watch out for `pow` with a negative number and dividing by zero, as the result is not a number and shows up as a black pixel. The dot product of two normalized vectors can be slightly more than 1, so use `saturate` before something like `pow(1.0 - facing, 3.0)`. Bloom ignores these pixels, otherwise a single one would turn into a large black square.
- It works with static and skinned meshes, and with your own [mesh types](#custom-mesh-types). Billboards are drawn as if there was no shader.
- When using `getColorBehind` your shader draws what is behind the surface itself, so return an alpha of 1. Otherwise it would be visible twice.
- Only what is solid and on the screen can be seen through a surface that bends light. Other transparent objects behind it will be missing, and what is outside of the screen is a mirror image of what is on it.
- The offset for `getBentPixel` should get smaller for things right behind the surface, otherwise objects that go through it look torn apart. The depth at the bent pixel can be a lot smaller than the one at your own pixel, so `getPixelBelowWater` looks up the depth again after bending, and bends less if needed.

The Materials scene in the playground has stylised water next to the water of the engine, along with balls of solid glass and a larger version of the force field, if you'd like to see some larger examples.

### Post Processing

The scene is drawn to an HDR texture (`RGBA16Float` by default) with MSAA (4x on high [quality](#graphics-quality)), and is never shown directly. A chain of effects is responsible for turning this into the final image, so you will always need at least one. This is generally
`HDREffect`, which maps the scene to the range of colors a display can show.

Effects are executed in the order they are added:

```csharp
var effects = sceneRenderer.PostProcessing;

effects.AddAmbientOcclusion(engine);
var fog = effects.Add(new FogEffect(engine) { Distance = 200f });
effects.Add(new BloomEffect(engine));
effects.Add(new LensFlareEffect(engine));
effects.Add(new HDREffect(engine));
```

Every effect has a name and named inputs. The `SceneColor` input is what the scene looks like so far, so an effect that has it continues from the one before. Any other input uses the texture with the same name. This means that you can add, remove or reorder most
effects without changing the others.

To read something else, map the input to the name of a texture or another effect before adding it. For example, this is how the blur for ambient occlusion works, as it should blur the occlusion and not the scene:

```csharp
var blur = new BilateralFilterEffect(engine, "SSAOBlur");
blur.MapInput(BilateralFilterEffect.Inputs.SceneColor, "SSAO");
effects.Add(blur);
```

An effect with a mapped `SceneColor` is not part of the image, so the next effect will continue from the one before it instead.

The renderer provides `SceneColor`, `SceneDepth`, `SceneNormal` and `SSAORot` (random rotations for ambient occlusion). None of these are multisampled.

These effects are included, listed in the order they should be added:

| Effect | Description |
|---|---|
| `SSAOEffect` | Screen space ambient occlusion, finds corners and creases using the depth and normals of the scene |
| `BilateralFilterEffect` | A blur that keeps edges. This removes the noise from ambient occlusion |
| `SSAOCombineEffect` | Darkens the scene with the ambient occlusion. `AddAmbientOcclusion` adds all three of these |
| `FogEffect` | Fades the scene into a color with distance, and glows towards the sun |
| `BloomEffect` | Makes bright areas glow. This has to come before `HDREffect`, as there is nothing brighter than white afterwards |
| `LensFlareEffect` | Glare, rays and lens reflections around the sun. This comes after `BloomEffect`, otherwise the flare itself would glow |
| `HDREffect` | Maps the scene to colors that a display can show |
| `RetroEffect` | An alternative to `HDREffect` with a retro look |

Particles are drawn in the middle of this chain. They don't write any depth or normals, so ambient occlusion and fog would treat them as if they were the surface behind them. To avoid this we draw them on top of the output of the last effect that
works on surfaces (ambient occlusion and fog), and let the remaining effects such as bloom apply to them.

Effects don't create the texture they draw to, the chain provides it. A full size HDR texture is quite large (around 37 MB at 2880x1620), and most of them are only read by the next effect. To save memory we give the same texture to multiple effects,
as long as nothing still needs what was in it before. This includes `SceneColor`. In general this means:

- **Outputs are temporary:** Don't keep the `OutputTexture` of an effect around, a later effect may have drawn over it. If an effect needs the output of an earlier one, map it as an input, and the chain will keep it until then.
- **Names are unique:** Adding two effects with the same name will throw, as the name is how other effects find the output.
- **The last effect has no texture:** It draws directly to the window, so its `OutputTexture` is `null`.

#### Turning Effects On & Off

An effect can be turned off at any time, for a setting or because only some of your scenes use it:

```csharp
sceneRenderer.PostProcessing.SetEnabled(fog, false);
```

It is then skipped entirely and costs nothing on the GPU. Any effect that reads its output gets its first input instead, so the rest of the chain does not have to know about it. This is why the first value of the `Inputs` enum should be the image that an effect
changes. Effects such as `SSAOEffect` don't change an image but create something new, turn these off together with whatever reads them.

Effects can also skip themselves if their settings mean they would not change anything. For example, fog with a `Distance` of 0 or bloom with an `Intensity` of 0 is not drawn at all, so you don't need to turn these off yourself. Your own effects can do the same by overriding
`HasEffect`. This should only depend on settings and not on what the camera is looking at, as the chain may need different textures every time it changes. Ambient occlusion can't know if a scene has any use for it, so turn it off for 2D games.

The last effect that is on draws to the window. This allows for alternatives, add both `HDREffect` and `RetroEffect` and only turn on one of them.

#### Sun & Fog

The sky is brighter around the sun, as the air spreads some of its light (`SunGlow` of the `Sky`). Fog is the same air, so `FogEffect` adds the same glow to its color when looking towards the sun. If it didn't, distant mountains in front of the sun would
stand out from the sky behind them. Particles have their own fog, which does the same. You only need to set the `Color` of the fog to the `HorizonColor` of the sky, the rest comes from the sun in your scene.

#### Lens Flares

`LensFlareEffect` draws a flare around the sun, for as much of the sun as is visible. It needs a `Sky` and a directional light. What it looks like is up to the `Style`, there are two to start with:

- `LensFlareStyle.Realistic` (the default) is a soft glare with hardly visible rays, there is hardly any sign of a lens.
- `LensFlareStyle.Stylised` has flat shapes with hard edges, a star around the sun and a line of hexagons.

A style is a record, so you can start with one of them and only change what you need:

```csharp
effects.Add(new LensFlareEffect(engine)
{
    Style = LensFlareStyle.Realistic with { Streak = 0.5f, Ghosts = 0.05f, GhostSides = 6 },
});
```

If you need something that a style can't do, pass your own shader to the constructor. By including `flare.slang` you get how much light of the sun is visible and where it is, so you only need to draw the flare. This one draws rings around the sun:

```slang
#include "Nebula/Shaders/PostProcessing/flare.slang"

[shader("fragment")]
float4 fragmentMain(VertexQuadOutput input) : SV_Target {
    let sun = getVisibleSun();
    let offset = getCentered(input.uv0) - sun.position;

    // Rings around the sun, that get weaker further away
    let distance = length(offset);
    let rings = step(0.5, frac(distance * 12.0)) * saturate(1.0 - distance * 2.0);

    return getSceneColor(input) + float4(sun.color * rings * 0.3, 0.0);
}
```

How much of the sun is visible is the same for the whole screen, so we only work it out once per frame and draw it to a texture with two pixels. The first one takes 32 samples within the disc of the sun, and checks if there is anything in front of it. Smoke has no depth,
so the color is compared to how bright the sun should be as well. The result is blended with the one from the last frame, otherwise the flare would flicker when the sun is behind leaves.

The sun is small, so with only this the flare would be gone in an instant once the sun moves behind a mountain. In reality the sky around the sun is very bright as well. That's what the second pixel is for, it takes another 32 samples of the sky around the sun. The glare uses this one (`getVisibleGlow` in a shader),
so it already gets weaker when the sun comes close to a mountain, and some of it is left for a while after the sun is gone. The rays and reflections need a small bright light, so they only use the sun itself.

Both also store the middle of what is visible. When the sun is half behind a mountain, the flare comes from the half that we can see and not from a point behind the rock.

If you have a day and night cycle, only turn off the light once the sun is fully below the horizon. The brightness of the sun in the sky and its flare come from the light, so otherwise the sun would fade out before it has set.

This only knows about what is on the screen, so the flare fades out when the sun leaves it. There is also no flare with an orthographic camera, as the sun is in the same direction everywhere.

#### Custom Effects

To write your own effect, inherit from `PostProcessEffect<TInputs, TParam>`. `TInputs` is an enum with the textures it reads, and `TParam` is a struct that is passed to the shader. This one makes the corners of the image darker:

```csharp
public sealed class VignetteEffect : PostProcessEffect<VignetteEffect.Inputs, VignetteEffect.VignetteParams>
{
    public float Strength { get; set; } = 0.8f;

    public VignetteEffect(NebulaEngine engine) : base(engine, "Vignette") => Pipeline = CreatePipeline("Assets/Shaders/vignette.slang");

    protected override void RebuildParams(IReadOnlyDictionary<string, GpuTexture> availableTextures)
    {
        var color = GetInput(Inputs.SceneColor, availableTextures);

        Params = new VignetteParams { ColorTexture = color.GetDescriptorIndex(DescriptorType.ShaderRead), Strength = Strength };
        Dependencies = [GpuDependency.Read(color)];
    }

    public enum Inputs
    {
        SceneColor,
    }

    [StructLayout(LayoutKind.Sequential, Pack = 4)]
    public struct VignetteParams
    {
        public DescriptorHandle<GpuTexture> ColorTexture;
        public float Strength;
    }
}
```

The vertex shader comes from `quad.slang`, which covers the whole screen, so you only need to write the fragment shader:

```slang
#include "Nebula/Shaders/Assets/core.slang"
#include "Nebula/Shaders/Assets/quad.slang"
#include "Nebula/Shaders/Assets/resources.slang"

struct VignetteParams
{
    DescriptorHandle<Texture2D> colorTexture;
    float strength;
};

uniform ConstantBuffer<VignetteParams> params : CONSTANT_DATA;

[shader("fragment")]
float4 fragmentMain(VertexQuadOutput input) : SV_Target
{
    float3 color = params.colorTexture.Sample(SamplerType::LinearClamp.handle, input.uv0).rgb;
    float2 offset = input.uv0 - 0.5;

    return float4(color * saturate(1.0 - dot(offset, offset) * 2.0 * params.strength), 1.0);
}
```

It can then be added to the chain like any other effect. There are a few things to keep in mind:

- An effect draws to the same format as the scene by default. If it can be the last one, such as an alternative to `HDREffect`, pass `engine.SurfaceFormat` to the base constructor.
- `RebuildParams` is called every frame, right before the effect is drawn, so it must not allocate. Setting `Dependencies` copies them into the same array each time, so the `[...]` above is fine. There is no flag for when a setting has changed, as it would be easy to forget and save close to nothing.
- If your effect uses depth or normals, return `true` for `IsForSurfaces` so particles are drawn after it.
- To turn depth into a distance, override `SetProjection` and pass `M33` and `M43` of the projection to the shader, along with whether `M44` is 0 (which means that it has perspective). `getViewDistance` in `core.slang` does the rest, for both kinds of cameras.
- If your effect depends on the sun, override `SetSun`. It's called every frame with the direction of the sun relative to the camera, its light, and how large it is. `TryGetScreenPosition` turns this into a position on the screen.
- Override `DrawDebugUI` to show settings in the debug view.
- If you need textures of your own (such as for blurring in multiple passes), override `ProcessToTarget`, `OnWindowResize` and `Destroy`. `BloomEffect` is a good example of this.

#### Stencils

A stencil is a number from 0 to 255 for each pixel. One pipeline writes it, and another then only draws where it has a certain value. This is useful for lines around objects, or for a portal where another place should only be visible within its frame.

A texture needs the format `Depth32FloatStencil8` to have one. The depth of the scene is `Depth32Float`, as nothing in the engine uses a stencil and it would take up to twice the memory. An effect that needs one creates its own texture:

```csharp
// Marks the pixels of an object
var mark = new DepthInfo
{
    Format = GpuTextureFormat.Depth32FloatStencil8,
    DepthCompare = GpuCompareFunction.GreaterEqual,
    Stencil = new GpuStencilState { PassOperation = GpuStencilOperation.Replace },
};

// Draws a larger object, but not where it was marked
var outline = new DepthInfo
{
    Format = GpuTextureFormat.Depth32FloatStencil8,
    DepthCompare = GpuCompareFunction.Always,
    DepthWriteEnabled = false,
    Stencil = new GpuStencilState { Compare = GpuCompareFunction.NotEqual },
};
```

`Replace` writes the number that was set with `pass.SetStencilReference(1)`, and `NotEqual` compares with the same one. It goes back to 0 at the start of each pass.

- The stencil of a pass is read only by default. Set `StencilReadOnly` to `false` in the `GpuDepthTarget` to write or clear it, and `StencilStoreOp` to `Store` if a later pass needs it.
- All pipelines of a pass need the format of its depth texture, also those that don't use the stencil.
- Shaders can only read the depth of such a texture. If a pass does this while testing against it, both the depth and the stencil have to be read only.
- With multisampling, only the depth is resolved.

`HighlightEffect` in the playground draws lines around objects this way, and also shows what is behind a wall. It moves 16 copies of an object in different directions instead of making it larger, so that the line has the same width everywhere. The Highlights scene shows what it looks like.

### Descriptor Heaps & Descriptor Handles

CPU only staging descriptor heaps are not used, resources are allocated directly to GPU visible heaps, and indexed within the shader. This does not apply to RTV and DSVs.

It's important that we don't free these resources while the GPU is using them, otherwise we will encounter undefined behavior. It's also especially important that we don't mess up what type of index we point towards. Disposing a resource only releases it once the GPU has finished with it.

Whenever a buffer or texture is created in Nebula, one or more descriptors are assigned to the resource based on its usage. These descriptors are stored in a universal GPU visible descriptor heap - and are cleaned up when safe. Samplers have a heap of their own.

You can obtain the internal index to a resource descriptor by calling the `GetDescriptorIndex(DescriptorType type)` method on the resource. 

Depending on the value of `DescriptorType` it will retrieve the following:

- **Constant**: CBV
- **ShaderRead**: SRV
- **ShaderWrite**: UAV

If the resource has not been setup with the appropriate usages, an exception will be thrown. An exception will also be thrown if attempting to access `Constant` on textures.

It's important to note that this index is only valid as long as the resource is alive, descriptor indices are reused as needed.

Resources are accessed within GPU shaders via descriptor handles. Nebula provides two different types of descriptor handles depending on your goals.

#### `DescriptorHandle<T>`

`DescriptorHandle`s are a one-to-one match with the `DescriptorHandle` of Slang. They provide type safety both in C# and Slang itself, at the expense of double memory usage (2 uints vs 1 uint). In most cases you should be fine to use this, and the extra type safety is a massive benefit.

If you are short for space (e.g. a push/root constant), then Nebula provides `LiteDescriptorHandle<T>`.

Usage:

1. First define the descriptor in a struct (in this example we are creating a push constant)

```csharp
[StructLayout(LayoutKind.Sequential, Pack = 4)]
private struct ComputeConstants
{
    public DescriptorHandle<GpuBuffer> IndirectArgsBufferIndex;
    public DescriptorHandle<GpuBuffer> IndirectCountBufferIndex;
}
```

2. Next grab the descriptor indices from your resources you wish to access in the shader

```csharp
var computeConstants = new ComputeConstants
{
    IndirectArgsBufferIndex = indirectArgsBuffer.GetDescriptorIndex(DescriptorType.ShaderWrite),
    IndirectCountBufferIndex = indirectCountBuffer.GetDescriptorIndex(DescriptorType.ShaderWrite),
};
pass.SetConstant(ref computeConstants);
```

3. In your shader you can access as following

```slang
#include "Nebula/Shaders/Assets/core.slang"

struct ComputeConstants
{
    DescriptorHandle<RWStructuredBuffer<IndirectCommand>> indirectArgsBuffer;
    DescriptorHandle<RWStructuredBuffer<uint>> indirectCountBuffer;
};

uniform ConstantBuffer<ComputeConstants> constant : CONSTANT_DATA;

[shader("compute")]
[numthreads(1, 1, 1)]
void main(uint3 dispatchThreadID : SV_DispatchThreadID)
{
    constant.indirectArgsBuffer[0].mdiConstant = 0;
    constant.indirectArgsBuffer[0].drawArgs.indexCount = 3;
    constant.indirectArgsBuffer[0].drawArgs.instanceCount = 1;
    constant.indirectArgsBuffer[0].drawArgs.firstIndex = 0;
    constant.indirectArgsBuffer[0].drawArgs.baseVertex = 0;
    constant.indirectArgsBuffer[0].drawArgs.firstInstance = 0;

    constant.indirectCountBuffer[0] = 1;
}
```

#### `LiteDescriptorHandle<T>`

A LiteDescriptorHandle is simply a wrapper around a single uint32 value. Within your shader code you'll specify uint within structs and use `.view<T>` to access the underlying resource. No type checking is done!

Usage:

1. First define the descriptor in a struct (in this example we are creating a push constant)

```csharp
[StructLayout(LayoutKind.Sequential, Pack = 4)]
private struct ComputeConstants
{
    public LiteDescriptorHandle<GpuBuffer> IndirectArgsBufferIndex;
    public LiteDescriptorHandle<GpuBuffer> IndirectCountBufferIndex;
}
```

2. Next grab the descriptor indices from your resources you wish to access in the shader

```csharp
// Implicit conversion from DescriptorHandle to LiteDescriptorHandle
// C# type validation still available
var computeConstants = new ComputeConstants
{
    IndirectArgsBufferIndex = indirectArgsBuffer.GetDescriptorIndex(DescriptorType.ShaderWrite),
    IndirectCountBufferIndex = indirectCountBuffer.GetDescriptorIndex(DescriptorType.ShaderWrite),
};
pass.SetConstant(ref computeConstants);
```

3. In your shader you can access as following

```slang
#include "Nebula/Shaders/Assets/core.slang"

struct ComputeConstants
{
    // Note how these are raw uints
    uint indirectArgsBufferIndex;
    uint indirectCountBufferIndex;
};

uniform ConstantBuffer<ComputeConstants> constant : CONSTANT_DATA;

[shader("compute")]
[numthreads(1, 1, 1)]
void main(uint3 dispatchThreadID : SV_DispatchThreadID)
{
    // Note the usage of .view<T>()
    RWStructuredBuffer<IndirectCommand> indirectArgs = constant.indirectArgsBufferIndex.view<RWStructuredBuffer<IndirectCommand>>();
    RWStructuredBuffer<uint> indirectCount = constant.indirectCountBufferIndex.view<RWStructuredBuffer<uint>>();

    indirectArgs[0].mdiConstant = 0;
    indirectArgs[0].drawArgs.indexCount = 3;
    indirectArgs[0].drawArgs.instanceCount = 1;
    indirectArgs[0].drawArgs.firstIndex = 0;
    indirectArgs[0].drawArgs.baseVertex = 0;
    indirectArgs[0].drawArgs.firstInstance = 0;

    indirectCount[0] = 1;
}
```

## Shadows

### Sun Shadows

The sun reaches everything in the scene, so a single shadow map would either run out of detail up close or not reach very far. Instead we use cascaded shadow maps (CSM). What the camera sees is split by distance into 4
cascades, each with a shadow map of its own (2048 x 2048 on high [quality](#graphics-quality)). The closest cascade covers a small area in a lot of detail, while the last one covers most of the view.

The first directional light is used as the sun, and is the only one with shadows. With the default `ShadowDistance` of 200 the cascades end at roughly 9, 24, 61 and 200 units from the camera. Lowering this distance will give you more detailed shadows, as the same
shadow maps have to cover less.

There are a few things we do to keep shadows stable, as they would otherwise flicker with every movement of the camera:

- Each cascade covers a sphere around its part of the view. A sphere is the same size from every direction, so turning the camera does not change the scale of the shadow map
- Cascades only move by whole texels, so an edge of a shadow always falls on the same texels
- The shadow map is rotated around the direction of the sun. With a low sun horizontal edges would otherwise line up with the rows of the shadow map, which shows up as steps along the shadow

Objects between the sun and a cascade still need to cast a shadow into it, no matter how far away they are. For this reason we don't cull anything towards the sun, and clamp the depth of anything outside the shadow map instead of clipping it.

Close to the edge of a cascade we blend into the next one to hide the change in detail. Set `ShowShadowCascades` on the `SceneRenderer` to color each cascade, this makes it a lot easier to see what is going on.

### Light Shadows

Spot lights cast shadows when `CastsShadows` is set on their `LightComponent`. Point lights don't support shadows yet, as they would need to be drawn in all directions.

Every light with shadows means drawing part of the scene again, so we limit how many there are at once (16 by default, see `MaxLightShadows`). Each frame we pick the lights which are the largest on screen, and give these the most detail. All of them share a single
texture (see [Shadow Data](#shadow-data) for the sizes). If they don't all fit, the largest get smaller first.

If a light is important to your game but often small on screen, increase its `ShadowPriority`. A value of 2 will treat the light as if it was twice as large. When there are more lights than we can draw shadows for, the shadows of the least important ones fade
out, so that they don't suddenly disappear when another light takes their place.

The same as with the sun, shadow maps are rotated around the direction of the light. A street lamp that points straight down would otherwise line up with the street, and the shadow of its pole would have steps along it.

### Filtering & Bias

A shadow map only contains one depth per texel, so reading it directly gives hard and blocky edges. Both types of shadows use percentage-closer filtering (PCF), where we compare against several texels and average the result:

- **Sun**: Up to 64 texels around the position, or 16 on low [quality](#graphics-quality). We check half of these first and stop if none of them are in shadow, which is the case for most of the screen
- **Lights**: A weighted 5 x 5 area, using 9 samples with hardware filtering

A surface can also end up in its own shadow, as a texel covers an area while only storing a single depth (shadow acne). The usual fix is to move the surface towards the light by a fixed bias, but this leads to a gap between an object and its shadow (peter panning). For the sun
we instead work out how the depth changes along the surface, and compare each texel to where the surface would be at that texel. This leaves a tiny bias of 0.005 units, with a little extra for the texels further away from the center. Spot lights move the position along the normal of the surface, by more for larger texels and steeper angles.

### What Casts Shadows

- Opaque and cutout objects cast shadows, using the texture of the material for the latter
- Transparent objects (which includes everything with a [custom shader](#custom-material-shaders)), billboards and particles do not
- Every instance has a `CastsShadows` flag, which is on by default. Pass `castsShadows: false` to `CreateRenderable` to turn it off
- Shadows are drawn with the same level of detail that the camera uses, otherwise objects would cast shadows on themselves

## Global Buffers

These core buffers are used throughout Nebula. A subset of these are passed to the graphics shader via a root constant.

The vertices, vertex positions, indices, bone matrices, material parameters, instances, and almost everything that is written while culling (the visible instances, visible counts, draw groups, draw arguments and draw ids) are sparse buffers. We reserve the full size for them (see [Technical Limits](#technical-limits)), but GPU memory is only added in chunks of 1 MB once that part is needed. Most scenes only use a small part of these buffers, so this saves well over 400 MB without having to lower the limits. Memory that has been added is kept, even if the meshes or instances that needed it are gone.

### Meshes

Provides information necessary for the global vertices buffer to render a mesh (`VertexStride`, and `VertexByteOffset`), and where its positions start in the vertex positions buffer (`PositionOffset`). Also contains bounding information for compute based culling (`BoundingSphereCenter` and `BoundingSphereRadius`).

Points towards one or more mesh lods for actual index data  for rendering the mesh as various levels of detail (via `LodCount` and `LodBaseIndex`).

### MeshLODs

Provides information necessary for interpretation of the global index buffer (`IndexElementOffset` and `IndexElementCount`).

Also contains `ScreenSizeThreshold` used to determine when the LOD should be active, see [Levels of Detail](#levels-of-detail).

### Vertices

Global byte buffer containing all vertices of varying strides. 

### Vertex Positions

Global Vector4 buffer containing position data for all vertices. Used during depth pre-pass and shadow mapping to reduce memory bandwidth within the shaders.

### Indices

Global `uint` buffer containing all indices.

### Instances

Every instance in the scene will have an item in this buffer. This determines where a mesh should be rendered alongside the material, optional skinning transforms, flags and the draw group.

An instance is 80 bytes. To keep it this small we leave out the last column of the model matrix, as it's always the same, and don't store a matrix for the normals. The vertex shader calculates this from the model matrix instead (see `toWorldNormal` in `buffers.slang`), which is fast enough to make no measurable difference. It also means that the CPU doesn't have to invert a matrix for each object that moves.

The render pipeline can override the pbr material if needed (in that case, just set it to 0).

### Visible Scene Instances

The indices of the instances that are visible in the scene, written by the culling compute shader. Each draw group has a range that is large enough for all of its instances at every level of detail, as we only know which level they use once they are culled. The ranges are right after each other, so the size of this depends on how many instances there are and not on `MaxInstances`.

### Visible Shadow Instances

The same for shadows. Each cascade has all of these ranges, and starts where the one before it ends.

Spot lights use the same buffer once the shadows of the sun have been drawn. We go through these in batches of 4 (one for each cascade), as having enough space for every light at once would take up a lot of memory. This also applies to the visible counts, the shadow draw arguments and the draw counts.

### Materials

PBR based material properties. Textures and samplers are referenced by their descriptor index.

### Material Parameters

What was passed to `SetParameters` and `SetMeshParameters`, 64 bytes for each, at the same index as the material. Only a [custom shader](#custom-material-shaders) or a [custom mesh type](#custom-mesh-types) reads these. They are not a part of the material itself, as every pixel reads its material and a larger struct makes the color pass up to 28% slower,
even in scenes that don't use any custom shaders.

### Lights

All lights within the scene, the first one is always the sun. This is a constant buffer, as reading several lights for each pixel is a lot faster from one. This also limits how many lights there can be, as a constant buffer can be 64 KB at most.

The `Range` of a point or spot light is where it ends. It fades out towards that, and is at about half brightness at a quarter of it.

### Light Clusters

Which lights reach each part of what the camera sees, written by the light culling compute shader (clustered forward rendering). The view is split into 16 x 9 x 24 cells, which get deeper with the distance to the camera.

Each cell has a bit for every light, so there is no limit to how many lights can overlap. In front of those is one more number with a bit for each group of 32 lights, so that pixels can skip the empty ones. The sun isn't part of this, as every pixel checks it.

### Shadow Data

Everything needed to look up shadows within a shader. This is a constant buffer which contains the view projection matrix of each cascade, along with up to 64 spot lights which currently have shadows.

All spot lights share a single shadow map atlas (4096 x 4096 on high [quality](#graphics-quality), 2048 x 2048 otherwise). Each light gets a square within this based on how large it is on screen, between 128 x 128 and 1024 x 1024.

### Scene

Per frame data such as the camera matrices, camera position, time, ambient light and sky colors. This is a constant buffer that is bound as a CBV, instead of being passed via the root constant.

The ambient light is what reaches a surface even if no light shines on it. Set it with `AmbientColor` and `AmbientIntensity` on the `SceneRenderer`.

### Bone Matrices

Bone transforms for skinning. Each skinned instance has space for 256 matrices, with the instance pointing towards the first one.

### Draw Groups

The instances that are drawn together, see [Automatic Instancing](#automatic-instancing). Each has a pipeline, a mesh, how many instances there are, and where its range starts within the visible instances. This is calculated on the CPU, and only uploaded when it changes.

### Visible Counts

How many instances of each draw group are visible, for each level of detail in the scene and in each shadow cascade. The culling compute shader counts these, and the one that builds the draws turns each that isn't 0 into a draw.

### Scene Draw Arguments

The draw arguments for the scene, written by the compute shader that builds the draws. This is shared by all pipelines, see [Draw Offsets](#draw-offsets) for how much room each gets.

### Shadow Draw Arguments

The draw arguments for shadows, with the same room again for each cascade.

### Draw Offsets

Where the draws of each pipeline start within the draw arguments. This is calculated on the CPU from the draw groups of each pipeline. A group needs at most one draw for each level of detail, and never more than it has instances, so there is always enough room.

### Draw Counts

How many draws there are for each pipeline, which all passes write to. 
The first 8 counts are reserved for specialized passes.

The next block of `MaxPipelines` is reserved for the draws of the scene.

Afterwards there is a block of `MaxPipelines` for each shadow cascade.

### Draw Ids

Counts up from 0, with a number for each of the visible scene instances. More are added once there are more instances. It is bound as a per instance vertex buffer, which unlike `SV_InstanceID` starts at the first instance of the draw. The vertex shader uses it to look up its instance in the visible instances.

## Entities

Everything in the world is an entity with components, for which we use [Frent](https://github.com/itsBuggingMe/Frent). You can create them with any components you like, but there are helpers for the most common ones:

```csharp
var world = engine.World;

var house = world.CreateRenderable("house", mesh, material, Transform3D.Identity.WithTranslation(position));
var crate = world.CreateBody("crate", crateMesh, wood, transform, new PhysicsBody(shape, BodyType.Dynamic) { Mass = 20f });
var lamp = world.CreateLight("lamp", LightComponent.Point(color, intensity: 2f, range: 10f), new Vector3(0f, 3f, 0f), parent: house);
```

| Helper | Creates |
| -- | -- |
| `CreateRenderable` | Shows a mesh. It is a static mesh, unless you pass another [mesh type](#mesh-types--pipelines) |
| `CreateBody` | The same, but as a part of the [physics](#physics) |
| `CreatePivot` | Something that can't be seen, to move or hide all of its children at once |
| `CreateLight` | A light. As a directional light has no position, it shines along the one you give it |
| `CreateParticles` | A particle emitter |
| `CreateSound` | Something that can only be heard |
| `CreateSkinnedModel` | A model with a skeleton, which is moved by an [animation](#animation) |
| `InstantiateModel` | An entity with a child for every mesh in a model file |

These return a normal entity, so add whatever else it needs afterwards.

### Components That Update

A component is a struct with some data. If it implements one of the update interfaces of Frent, its `Update` method runs once per frame for every entity that has it:

```csharp
public record struct Spin(float Speed) : IUniformUpdate<Time, Transform3D>
{
    [Update]
    public readonly void Update(Time time, ref Transform3D transform) =>
        transform.Rotation *= Quaternion.CreateFromAxisAngle(Vector3.UnitY, Speed * time.DeltaTime);
}
```

The interface decides what the method gets: other components of the same entity (`IUpdate`), the entity itself (`IEntityUpdate`), a uniform (`IUniformUpdate`), or both of the latter (`IEntityUniformUpdate`). A uniform is something that exists once for the whole world, such as `Time` or the `PhysicsWorld`.
Entities without all of the other components will throw an exception, so [require](#required-components) them.

`IInitable` and `IDestroyable` add an `Init` and a `Destroy`, for when the component is added and removed. Use these for anything that is not garbage collected, such as releasing an asset.

### Order Of A Frame

What a frame does always happens in the same order. Knowing this helps when something seems to be a frame late:

| | Step | Good For |
| -- | -- | -- |
| 1 | Loaded assets and network messages arrive | |
| 2 | `IApp.EarlyUpdate`, then `[EarlyUpdate]` | Telling the physics what to do |
| 3 | Physics runs, as many steps as are needed | |
| 4 | `IApp.Update` | Most of your game, such as reading [events](#events) |
| 5 | Physics moves the transforms of its bodies | |
| 6 | `[Update]` | Components, which see where everything is in this frame |
| 7 | Cameras turn, and what is attached to them follows | |
| 8 | Changes are sent over the network | |
| 9 | Transforms and visibility of children are worked out | |
| 10 | `IApp.LateUpdate`, then `[LateUpdate]` | Sending data to the GPU. `GlobalTransform` is up to date from here on |
| 11 | All events are removed, and `IApp.Render` draws the frame | The scene, and then the UI |

A `GlobalTransform` that you read before step 10 is the one of the previous frame. Changing a `Transform3D` in step 10 or later will only be visible in the next one.

### Required Components

Some components do nothing without others. A `Renderable` can only be drawn if we know where it is, if it's visible and what the GPU needs to know about it. Having to list all of these every time is easy to get wrong, and missing one means that nothing shows up without any error. Because of this
a component can require others, which are added by themselves if they are missing:

```csharp
// Also gets a GlobalTransform, Visibility, and everything the renderer needs
var house = world.Create(new EntityName("house"), Transform3D.Identity, new Renderable(mesh, material));
```

You can do the same for your own components. Do this once, before creating any entities which use them:

```csharp
world.Require<Enemy, Health>(() => new Health(100));
world.Require<Enemy, Target>();
```

- Required components can require others as well. A `FirstPersonController` requires a `Camera3D`, which in turn requires a `Transform3D`, `Projection` and `Frustum`
- Anything you add yourself is kept, a required component never replaces it
- If a required component is removed later on it stays removed

They are added right after an entity is created or a component is added to it. You might be tempted to do this in the `Init` of a component instead, but don't. Adding a component moves the entity to a different place in memory, while others might still be in the middle of their own `Init`. Whatever they set after that is lost.

Checking for missing components costs around 15 ns per entity, and adding three of them around 300 ns. This is why `CreateRenderable` adds everything itself, as there can be many thousands of those.

### Parents & Children

Add `ChildOf` to an entity to make it move together with another one, or pass a `parent` to one of the helpers. The transform is then relative to the parent, and hiding the parent also hides its children.

Children are always deleted together with their parent. This includes children which are created in the same query that deletes the parent, no matter which of the two happens first. To move a child to another parent, remove its `ChildOf` and add a new one.

### Scenes

A `Scene` owns entities and assets that belong together, such as a level or a menu. Disposing it removes all of them:

```csharp
var level = new Scene(engine);

var mesh = level.Assets.Load<Mesh>("Assets/Models/house.glb");
var material = level.Assets.Add(new PbrMaterial("house"));

level.Add(world.CreateRenderable("house", mesh, material, Transform3D.Identity));

// Once we leave the level
level.Dispose();
```

There is no such thing as the current scene. Any number of them can exist at the same time, so a menu can be on top of a level, and a large world can be split into parts that are loaded and removed as you walk around. Anything that is not in a scene stays around, which is what you want for something like the player.

- Only add the parent, as its children are deleted with it
- To get rid of a single entity just delete it, the scene will forget about it
- `Remove` takes an entity out of the scene without deleting it, for example to move it to another one

When switching between levels, some assets are often used by both. Dispose the old scene last, so that these stay loaded instead of being read from disk again:

```csharp
// Makes space first, as both levels at once could be too much
level.DeleteEntities();

var next = CreateNextLevel();
level.Dispose();
```

## Multithreading

Work that is done for each object is spread over up to 8 threads: updating transforms and visibility, preparing the instances for the GPU, and sampling animations. This includes entities with a parent (`ChildOf`). Everything a game does in its own update runs on a single thread.

Games can use the same for their own systems with `RunParallel`, which splits the entities of a query over the threads and returns once all of them are done. The work is a struct that implements `IComponentJob`, with the components as spans:

```csharp
using Nebula.Threading;

public struct MoveJob : IComponentJob<Transform3D, Velocity>
{
    public required float DeltaTime;

    public readonly void Execute(int first, Span<Transform3D> transforms, Span<Velocity> velocities)
    {
        for (var i = 0; i < transforms.Length; i++)
        {
            transforms[i].Translation += velocities[i].Value * DeltaTime;
        }
    }
}

// ...

var query = world.CreateQuery()
    .With<Transform3D>()
    .With<Velocity>()
    .Build();

var job = new MoveJob { DeltaTime = deltaTime };
query.RunParallel<MoveJob, Transform3D, Velocity>(ref job);
```

A few things to look out for:

- `Execute` is called from multiple threads at once, all with the same job. Only change the components you are given, and use `Interlocked` for anything that is shared, such as a total.
- Don't create or delete entities, and don't add or remove components.
- `first` is the index of the first of these entities within the query, for example to write results to an array.
- Queries with up to 1,024 entities run on the calling thread, as waking up others would take longer. Set `batchSize` to something lower if each entity is a lot of work, animations use 4.

Work that isn't about entities can use `JobPool.Run` with an `IRangeJob`. Neither allocates, so both can be used in every frame.

## Events

Events tell other parts of a game that something happened, without either side having to know about the other. An event is a normal struct, which you send to the world and which anyone can read:

```csharp
public readonly record struct DoorOpened(Entity Door);

world.Send(new DoorOpened(door));

foreach (ref readonly var opened in world.Read<DoorOpened>())
{
    PlaySound(opened.Door);
}
```

We use this over callbacks as those run in the middle of whatever sent them. A callback that deletes an entity while physics or a query is still going through them leads to bugs that are hard to find. With events, you decide when to handle them and can change anything while doing so. Reading also doesn't remove an event, so any number of systems can react to the same one.

All events are removed at the end of the frame, right before it is rendered. This means that something which reads events has to run every frame and after whatever sends them, as it will miss them otherwise. Each type has its own list that keeps its memory, so sending does not allocate once there was a frame with as many events. Events can only be sent and read from the main thread.

### Events Between Two Entities

Many events are about two entities, such as a player that touched a coin. Which of the two comes first is often random, and most of the time you only care about one kind of entity. For events that implement `IPairEvent`, you can pass a component as well:

```csharp
foreach (var collision in world.Read<CollisionStarted, Breakable>())
{
    if (collision.ImpactSpeed > 5f) collision.Self.Delete();
}
```

This only returns events where one of the entities has the component, and that entity is always `Self`. If both have it you get the event twice, once from each side. Entities which were deleted in the meantime are skipped, but only for `Self`. Check `Other.IsAlive` before you use the other one.

## Physics

We use [Jolt](https://github.com/jrouwe/JoltPhysics) for physics, which always moves in steps of 1/60 of a second. Transforms are interpolated between the last two steps, so movement stays smooth at any frame rate. Jolt itself is hidden behind our own types and games can't use it directly, as otherwise every update or change of the library would also have to be made in each game.

An entity takes part in physics once it has a `PhysicsBody`. How heavy it is depends on the size of its shape unless you set `Mass`, which is worth doing for anything that is hollow (a crate of 1 cubic meter would weigh a ton otherwise). Physics runs before your update while transforms are only moved afterwards, use `GetPose` if you need to know where a body is in the current frame, such as for a camera that follows it.

```csharp
entity.Add(new PhysicsBody(PhysicsShape.CreateBox(new Vector3(1f, 2f, 1f)), BodyType.Dynamic)
{
    Mass = 20f,
    Friction = 0.6f,
    Bounciness = 0.3f,
});

entity.Get<PhysicsBody>().Velocity = new Vector3(0f, 5f, 0f);
```

The type decides who moves the entity:

| Type | Description |
| -- | -- |
| `Static` | Never moves by itself, such as the ground or a wall. Changing its transform puts it somewhere else right away. |
| `Dynamic` | Physics moves it, and its transform follows. Changing the transform has no effect, use `Teleport` instead. |
| `Kinematic` | Follows its transform and pushes whatever is in the way, such as a door or a lift. Nothing can stop it. |

### Shapes

A `PhysicsShape` can be a box, sphere, cylinder, capsule, mesh or height field. Sizes are always the full size and not half of it, except for a radius. Many bodies can use the same shape, which is worth doing as it saves both memory and the time to create them.

The scale of the transform is not applied to shapes, so create them in the size that you need. A mesh with a size of 1 has to be given its size twice:

```csharp
var size = new Vector3(1f, 2f, 1f);

world.CreateBody("crate", cube, wood, Transform3D.Identity.WithScale(size), new PhysicsBody(PhysicsShape.CreateBox(size), BodyType.Dynamic));
```

There are a few reasons why we don't apply it for you:

- Not every shape can be scaled. A sphere or a capsule that is stretched in one direction is neither of them anymore, and physics can't simulate it
- The scale often has nothing to do with the real size. A model that was made in centimeters may need a scale of 0.005, and its shape would have to be made in the units of that model
- Changing the scale of an entity would have to create a new shape each time, which is far too slow for something that grows or shrinks smoothly

This is also the case for the shape that is generated from a mesh (the `physics` [option](#asset-options)). It has the size of the mesh, so it only matches what you see if the entity has a scale of 1.

`Combine` creates one shape out of several, with `WithOffset` to put each of them where it belongs. Meshes and height fields only work for static bodies. A mesh needs at least one triangle with an area, creating the shape throws an exception otherwise.

### Ray Casts

`engine.Physics` finds what is in a direction with `CastRay`:

```csharp
if (engine.Physics.CastRay(origin, direction, maxDistance: 200f, out var hit) && hit.Entity.Has<Health>())
{
    hit.Entity.Get<Health>().CurrentAmount -= 10;
}
```

This only finds the closest entity with a `PhysicsBody`. A `CharacterController` is not a body, so rays go through characters. They go through triggers as well.

The engine also has `Audio`, `Network` and `Time`. Components don't have the engine, but all of these are uniforms as well. Ask for them in the update of your component, or get them in `Init` with `self.World.UniformProvider.GetUniform<PhysicsWorld>()`.

### Collisions & Triggers

Physics sends [events](#events) when entities start or stop touching each other:

| Event | Description |
| -- | -- |
| `CollisionStarted` | Two entities hit each other. Has the `Position`, the `Normal` that `Self` is pushed towards, and the `ImpactSpeed`. |
| `CollisionEnded` | They don't touch anymore, or one of them was deleted. |
| `TriggerEntered` | Something is now inside of a trigger. `Self` is the trigger, unless you read it for a component of the other one. |
| `TriggerExited` | It left again, or one of them was deleted. |

A trigger is a body that others go through, such as a coin or the area that opens a door. Set `IsTrigger` when creating it:

```csharp
coin.Add(new PhysicsBody(PhysicsShape.CreateSphere(0.5f), BodyType.Static) { IsTrigger = true });

foreach (var entered in world.Read<TriggerEntered, Coin>())
{
    if (entered.Other.IsAlive && entered.Other.Has<Player>()) entered.Self.Delete();
}
```

Triggers notice dynamic and kinematic bodies as well as characters, but not static bodies or other triggers. They can be moved like any other body.

There is only one event for each pair of entities, no matter how many triangles or parts of their shapes touch. Jolt reports these separately and from several threads, so we collect them during a step and send the events after it. They are sorted, so the same simulation always sends them in the same order.

Bodies fall asleep once they stop moving, which saves a lot of time. For Jolt they also stop touching each other when that happens, which would mean that a trigger thinks everything inside of it left after a second. We ignore this, so a collision only ends if the entities really moved apart.

`ImpactSpeed` is how fast the two moved towards each other. It does not say how much of an effect that had, a heavy vehicle barely notices a crate at the same speed. Take the `Mass` of both into account if that matters, such as for the volume of a sound.

Physics runs after `EarlyUpdate`, so read these events in any of the later updates. There can be several steps in one frame, or none at all.

### Fast Bodies

Physics moves in steps, and only looks at where a body is at the end of each. A small ball that is thrown hard moves further than its own size in a single step, so it can be in front of a wall in one and behind it in the next. The ground is even easier to miss, as a height field is only a surface with nothing below it.

Set `IsFast` when creating the body to also check what is in between. This takes longer to simulate, so only use it for what really is small and fast:

```csharp
ball.Add(new PhysicsBody(PhysicsShape.CreateSphere(0.15f), BodyType.Dynamic) { Mass = 5f, IsFast = true });
```

### Characters

People don't move like boxes. They stop as soon as they want to, don't fall over, and walk up a stair instead of bumping into it. A `CharacterController` takes care of all this:

```csharp
entity.Add(new CharacterController(height: 1.8f, radius: 0.3f));

ref var character = ref entity.Get<CharacterController>();
character.TargetVelocity = direction * 4f;
if (wantsToJump) character.Jump();
```

It keeps walking until `TargetVelocity` is set to something else, and `IsOnGround` tells you if it's standing on something. The transform is at its feet, so that it can be placed on the ground without having to know how tall it is.

There are no controls in here, as an enemy needs to walk as well. For a player add a `FirstPersonController`, which reads the keys and sets the velocity for you.

A character stands still on a slope. Gravity would slowly pull it down even when it's told not to move, so we only apply gravity while it's in the air. It does stay on the ground when walking down a slope or stairs. The physics moves it up a whole stair at once, which we spread over a few steps so that the camera doesn't jump.

To move a character somewhere else use `Teleport`, or add a `TransformRequest` to its entity. Changing the transform has no effect, as the character sets it again in the same frame.

### Joints

Joints hold two bodies together. `AddPointJoint` lets both turn around a point, like the links of a chain. `AddDistanceJoint` keeps them within a distance of each other, like a rope. A joint is removed when you dispose it or when one of its entities is deleted, so you do not have to keep track of them.

### Vehicles

Adding a `Vehicle` to an entity which already has a dynamic `PhysicsBody` puts it on wheels. The body stays a normal one, so everything else that works with bodies works with vehicles as well.

```csharp
var car = world.CreatePivot("car", Transform3D.Identity.WithTranslation(position));

car.Add(new PhysicsBody(shape, BodyType.Dynamic) { Mass = 1300f });
car.Add(new Vehicle(new VehicleSettings
{
    EngineTorque = 320f,
    Axles =
    [
        new VehicleAxle { Position = new Vector3(0.8f, 0.2f, 1.35f), MaxSteerAngle = 0.6f },
        new VehicleAxle { Position = new Vector3(0.8f, 0.2f, -1.35f), IsDriven = true, HasHandBrake = true },
    ],
}));
```

The front is along the positive Z axis. Each axle has two wheels, `Position` is where the suspension of the left one is attached and the right one is mirrored. There can be any number of axles, and each decides if it steers, is driven by the engine or has a hand brake.

A vehicle has no controls of its own, as the same component should work for a player, an AI or something that is sent over the network. Set these whenever they change:

| Field | Range | Description |
| -- | -- | -- |
| `Throttle` | -1 to 1 | Brakes first if the vehicle is moving the other way, and then drives in that direction. |
| `Steering` | -1 to 1 | From left to right. This is applied right away, so smooth it yourself if it comes from a keyboard. |
| `Brake` | 0 to 1 | |
| `HandBrake` | 0 to 1 | Only for axles with `HasHandBrake`. |

`Speed`, `EngineRpm`, `Gear` and `WheelSlip` tell you what the vehicle is doing, for example to change the pitch of the engine or to play a sound when the tyres slide.

To see the wheels, add children with a `VehicleWheel`. They follow the suspension, steer and spin. The index counts through the axles with the left wheel first, so 0 and 1 are the first axle, 2 and 3 the second. Their models should have the axle along the X axis. Children inherit the scale of their parent, so leave the scale of the vehicle at 1 and scale the model of its body instead.

A few things to look out for:

- **Friction**: Grip depends on both the tyres and the ground, and bodies only have a friction of 0.2 by default. Vehicles will slide as if they are on ice, unless you set the `Friction` of roads to about 1.
- **Torque**: If the wheels spin for a long time when starting to drive, then the engine is too strong for the grip of the tyres. Lower `EngineTorque`, or drive more axles.
- **Center of mass**: Vehicles fall over easily if their weight is in the middle of the shape. Use `WithCenterOfMassOffset` on the shape to move it down, as engines and wheels are at the bottom in real ones too.
- **Moving it**: Use `PhysicsBody.Teleport` to place a vehicle somewhere else, changing its transform has no effect as physics owns it.

## Animation

A `SkinnedModel` is a mesh with a skeleton, and an `AnimationClip` moves the bones of one. They can come from different files, as a clip finds its bones by name. `World.CreateSkinnedModel` creates an entity from both, which has an `AnimationPlayer`:

```csharp
var player = new AnimationPlayer(idle) { IsPlaying = true };
var character = world.CreateSkinnedModel("character", model, material, transform, player);
```

A bone moves in a straight line from one key to the next, or stays where it is until the next key if the file says that it is stepped. Curves (`CUBICSPLINE` in glTF) also become straight lines, as Assimp drops their tangents. Bake them to more keys in your modelling tool if you can see the difference.

### Blending

To switch to another clip, call `Play`. This blends from the current pose to the new clip, as a character that is suddenly in another pose looks broken:

```csharp
ref var player = ref character.Get<AnimationPlayer>();

player.Play(isRunning ? run : idle);

// A shorter fade, and stay in the last pose at the end
player.Play(jump, fadeDuration: 0.1f, loop: false);
```

- `Play` does nothing if the clip is already playing, so you can call it every frame with whatever the character should be doing.
- It can switch again before a fade is done. We keep up to 3 previous clips for this, so that there is no jump in the movement. If there are more the oldest is left out, by then there is hardly anything left of it.
- Switching back to a looping clip that is still fading out will continue it, instead of starting again. Otherwise the legs would be in a different place when a character only stops for a moment.
- If the new clip hasn't loaded yet, the previous one continues until it has.
- `PlaybackSpeed` applies to all of the clips and also the fade. With a speed of 0 nothing moves at all.
- Set `CurrentClip` (or use a `fadeDuration` of 0) to switch at once. This is what you want when a character is moved somewhere else, where nobody can see the change.

Position, rotation and scale of each bone are blended on their own and only then turned into a matrix. Blending the matrices would be faster, but bones get shorter while they turn. Every clip in a fade has to be sampled, so a character costs about twice as much during one.

The whole skeleton always plays the same clips. There are no masks yet (such as waving while running), and no blending by a value such as the speed of a character.

## Audio

Sounds are loaded like any other [asset](#assets). There are two ways to play one:

```csharp
var steps = engine.Assets.Load<AudioSource>("Assets/Audio/step.wav");

// Once, either everywhere or at a position
engine.Audio.Play(click);
engine.Audio.PlayAt(steps, position, volume: 0.5f, pitch: 1.1f);

// For as long as the entity exists
world.CreateSound("river", new AudioPlayer(river) { IsLooping = true, MinDistance = 4f }, position);
```

Use `PlayAt` for anything short that only has to be started. There can be 64 of these at once, any more are skipped. Changing the `pitch` a little each time is an easy way to make footsteps sound less like a machine.

An `AudioPlayer` belongs to an entity. It moves together with it and stops when it's deleted, and everything except for the sound itself can be changed at any time, such as the pitch of an engine. Set `IsSpatial` to `false` for music, which should be the same everywhere.

What the player hears depends on where the `AudioListener` is, so add one to your camera. There can only be one at a time. A sound is at its full volume up to its `MinDistance` and half as loud at twice of that, so large things should have a larger one. `engine.Audio.Volume` changes everything at once, for the settings menu.

If a computer has no audio device then nothing is heard, but sounds still go on and end as usual. Your game doesn't have to check for this.

## Networking

`engine.Network` shares entities between players, using [LiteNetLib](https://github.com/RevenantX/LiteNetLib). One of the players is the host and the others join. An entity is shared by adding `Networked` to it:

```csharp
var network = engine.Network;

// Before connecting, and in the same order for everyone
network.RegisterKind("player", (world, player) => CreateCharacter(world, player));
network.SyncComponent<Health>();

network.Host(); // Or network.Join("192.168.0.10")

// Everyone else now creates a "player" as well, which follows this one
entity.Add(new Networked("player"));
```

Only the player that added an entity can change it, for everyone else it's a copy (`IsRemote`). This means that your own character reacts to your keys right away, without having to wait for the host. The copies are gone once the entity is deleted or its player leaves.

How an entity looks is not sent, only its kind. Each player creates it in their own way, so your own character can be a camera while the others see a person.

### Synced Components

`Transform3D` is always synced, for any others call `SyncComponent`. We compare them 30 times per second and only send what has changed:

- A component is sent the way it is in memory, so it can't contain references, handles or entities. Those mean something else on every computer
- While something is moving, changes are sent in a way where they can get lost, as the next one is on its way already. Once it stops we send where it ended up and make sure that this arrives, so what everyone has is the same in the end
- Others are shown 100 ms in the past. This way there is nearly always a newer position to move towards, and movement stays smooth even if one gets lost
- Pass an `Interpolator` for components of your own that should change smoothly, and `isValid` to check what others send. Whoever sends something wrong is disconnected

### Messages

For things that happen once, such as a line in a chat, there are messages:

```csharp
network.RegisterMessage<ChatMessage>((player, message) => Show(player, message));

network.SendToHost(message);
network.SendToOthers(message);
```

These always arrive, in the order they were sent. When something is up to everyone, such as the time of day, let the host own it and have the others ask for a change with `SendToHost`. The host and a player without a connection handle this right away, so a game that is played alone uses exactly the same code.

### Large Worlds

Don't send what everyone can create on their own. The Procedural World scene of the playground is an island with thousands of triangles that rockets can dig tunnels into, but only these are shared:

- The number that the island is created from, together with the time and the weather. This is a component on an entity of the host
- A few values for each hole, which are its position, direction and size. These take 10 bytes, and everyone cuts the hole into their own ground

Each hole is an entity instead of a message, as those who join later get all entities of the host but none of the earlier messages. Rockets are messages, since they are gone by then. Everyone sees them explode right away, but only the host decides where there is a hole. If each player did this there would be small differences, and after a while someone would stand on ground that isn't there for the others.

For this to work the same values must always create exactly the same thing. We round them before they are used for the first time, so the host doesn't have more digits than everyone else. Holes also must not depend on the order they are cut in.

### Connections

The host uses UDP port 7777 by default. Within the same network this just works (once the firewall is told to allow it), but playing over the internet needs the port to be forwarded to the host. Players who have registered something else can't join, as they would not understand each other.

If the levels of your game share different things, call `ClearRegistrations` when a level starts and register what that level needs. This way nobody can join a level from another one.

`Connected`, `Disconnected`, `PlayerJoined` and `PlayerLeft` tell you what is going on, and `Ping` how long an answer from the host takes.

Nothing is encrypted and there is no protection against cheating, as each player decides on their own what their entities do. This is fine for playing with friends, but not for a competitive game.

## Input

`Input` has the keys and mouse buttons. It's updated once at the start of each frame, so everything within a frame sees the same:

```csharp
// Once for each press
if (Input.WasPressed(Key.Space)) character.Jump();

// For as long as it's held
if (Input.IsDown(Key.LeftButton)) Shoot();

// -1, 0 or 1
vehicle.Steering = Input.GetAxis(Key.A, Key.D);
```

There is also `WasReleased`. A key can be pressed and let go within a single frame, which happens more than you would think when a game runs at 30 FPS. In this case `WasPressed` and `WasReleased` are both true and `IsDown` is false, so use `WasPressed` for anything that must not be missed.

All keys are up while the input is meant for something else: another app, the UI or the debug windows. If a key is still held afterwards then `IsDown` is true again, but it doesn't count as a new press. Otherwise closing a text field with Enter would also use whatever else is on that key.

### Key Bindings

Every method takes a `KeyBinding`, which is a key with an optional alternative. A `Key` is converted to one by itself. Keep these in your settings if players should be able to change them, the [UI](#controls) has a `KeyButton` for this:

```csharp
var forward = new KeyBinding(Key.W, Key.Up);

if (Input.IsDown(forward)) Accelerate();
```

`FirstPersonController` and `CameraController` have their bindings in `Keys`. A binding of `Key.None` turns something off:

```csharp
ref var controller = ref camera.Get<FirstPersonController>();

controller.Keys = controller.Keys with { Jump = Key.RightButton, Run = Key.None };
```

A `Key` is what a key means and not where it is, so WASD is in a different place on a French keyboard. This is one more reason to let players change them.

Gamepads are not supported yet.

## Window & Text Input

`engine.Window.ToggleFullscreen` switches between a window and covering the whole display, Alt+Enter does the same in every game. This is always borderless and never exclusive fullscreen, so switching to another app is instant and the resolution of the display doesn't change.

[`Input`](#input) is about the keys themselves, which is what you want for controls. It doesn't know which character they type, as this also depends on Shift and other keys. For text there is `TextField`, which our [UI](#user-interface) shows and passes the characters on to:

```csharp
private readonly TextField _name = new(maxLength: 32);

// Within your UI
if (_ui.TextField("Name"u8, _name, "Your name"u8)) SaveName(_name.Text);
```

This returns true when Enter is pressed. Typing starts when the field is clicked or reached with the keys, and ends with Enter, Escape or a click somewhere else. Set `IsActive` to start or end it yourself, such as for a chat that opens with a key. It works like any other text field: you can select with the mouse or Shift, and Ctrl+A, C, X and V do what you expect. All keys except for F1 to F24 are up for `Input` in the meantime, so the player doesn't walk away while typing a W.

The default font only contains the characters of ASCII, so `TextField` ignores all others for now.

### Other Operating Systems

Nebula runs on Windows (x64 and arm64) and macOS (Apple Silicon and Intel). Games don't need any code for this: `Window` and `Key` are our own types, and only a few places know which system they are on. `Platform` and `GraphicsBackend` choose what is used:

| | Windows | macOS |
| -- | -- | -- |
| Window and input | `Nebula.Windowing.Win32` | `Nebula.Windowing.Mac` |
| Graphics, behind `IGraphicsContext` | `Nebula.Graphics.D3D12` | `Nebula.Graphics.Metal` |

Shaders are written once in Slang, which compiles them to DXIL or Metal. Assets are cooked for the system that you publish for. The playground can take a picture of all of its scenes, which we compare between the two to find out if one of them draws something differently.

This is why there is a `Key` instead of the `VirtualKey` of Windows: it would be in the code of every game, and none of them could be moved to another system. A window converts its own messages to keys, characters and movement of the mouse, and the engine never gets to see a message. A test goes through all of the code to make sure that it stays this way, as a call to Windows is easily added without noticing.

## User Interface

A `UIContext` is all you need for menus and everything else that is on top of the world. There are no objects for buttons or panels to keep in sync with your game. You describe the whole UI in every frame instead, and a control returns right away whether it was used:

```csharp
private UIContext _ui = default!;
private float _volume = 0.8f;
private bool _isMuted;

public void Initialize(NebulaEngine engine) => _ui = new UIContext(engine);

// At the end of your rendering, once everything else is in the surface texture
_ui.BeginFrame();

using (_ui.Panel("Settings"u8, new() { Width = 400, Padding = 24, Gap = 12, Direction = Direction.Down }))
{
    _ui.Heading("Settings"u8);
    _ui.Text($"Volume: {_volume * 100f:0}%");
    _ui.Slider("Volume"u8, ref _volume, 0f, 1f);
    _ui.Toggle("Muted"u8, "Muted"u8, ref _isMuted);

    if (_ui.Button("Save"u8, new() { Kind = ButtonKind.Primary })) Save();
}

_ui.EndFrame(surfaceTexture);
```

Everything that opens something is closed at the end of its `using`. Sizes are for a window that is `ReferenceSize` large (1920 x 1080), and are scaled for all others. Call `Dispose` once you don't need it anymore.

The User Interface scene of the playground shows everything there is.

### Layout

`Element` is a plain box, and `ElementStyle` describes how it looks and where its children go. They are placed next to each other, or below each other with `Direction.Down`. A `Size` is one of these:

- `Fit` is as large as the children, which is the default
- `Grow` takes up what is left, and shares it with others that do
- `Fraction` is a part of the parent
- A number is always that large

`Floating` takes an element out of the layout and attaches it to the window or its parent, such as for a crosshair. With `AttachedTo` it can be any other element, which has to be added before it. A higher `Layer` is above others. Also set `IsClickThrough` if it shouldn't keep the cursor away from what is below it.

`AspectRatio` keeps the ratio between the sides if you only set one of them, and `LinesBetween` adds a line between all children. `Opacity` makes an element more transparent together with everything in it. Letters and boxes are still drawn one by one, so you can see a panel through the buttons on it.

### Images

`Image` shows a texture, and `ElementStyle.Image` puts one behind the content of an element. A `UIImage` can also have a `Tint`, or a `Region` to only show a part of the texture. This way all of your icons can be in a single one:

```csharp
_ui.Image(new UIImage(TextureRef.FromHandle(_icons)) { Region = new ImageRegion(64, 0, 64, 64), Tint = _ui.Theme.Accent }, 32, 32);
```

Set `Borders` for the frame of a panel. Its corners keep their size and only what is between them is stretched, so the same small texture works for a panel of any size. `BorderScale` makes them larger.

### Controls

There are `Button`, `Toggle`, `Checkbox`, `RadioGroup`, `Tabs`, `Slider`, `Stepper`, `Dropdown`, `TextField`, `KeyButton`, `ProgressBar` and `RadialProgress`. For texts there are `Title`, `Heading`, `GroupLabel`, `Text` and `Hint`, and for everything around them `Panel`, `Well`, `FrostPanel`, `ScrollArea`, `Section`, `Tooltip` and `Dialog`. Nothing behind a dialog can be pressed.

`Notify` shows a short message in the corner of the window for a few seconds. It's the only thing you call once instead of in every frame, so you can do so from anywhere in your game.

Each control needs a `UIId` that no other one has, as this is how we find it again in the next frame. Use `new UIId("Item"u8, index)` within a loop. A button uses its text if you don't give it one.

A press counts as soon as the mouse button is down, and belongs to the control it started on until it's released. This is why a slider can be dragged with the cursor far away from it, and why nothing else reacts in the meantime.

Your game reads the same mouse, so scrolling through a list would also zoom the camera behind it. `UsesMouse` tells you when to leave the mouse to the UI:

```csharp
camera.Get<CameraController>().IsMouseActive = !_ui.UsesMouse;
```

This is while the cursor is on something visible, an `Element` that only arranges others doesn't count. While a button is held it stays with where it was pressed, so turning the camera doesn't stop once the cursor reaches a panel. It only changes with a frame of the UI, so don't leave out `BeginFrame` and `EndFrame` when there is nothing to show.

### Keyboard

Every control can be used without a mouse. Tab and Shift+Tab go through them in the order they were added, the arrow keys move to the closest one in a direction, and Enter or Space press it. The left and right keys change a slider or a stepper instead. Lists scroll to what has the focus, and it can't leave a dialog or an open dropdown.

Your game has the same keys, so each press belongs to either the UI or the game until it's let go. The arrow keys, Enter and Space are only for the UI once something has the focus, which starts with Tab and ends with Escape or a click. In a dialog the arrow keys start it as well, as there is nothing else to move. While the cursor is captured the game gets all of them. You don't have to check any of this, a key that the UI has used is up for `Input` and isn't passed on to `KeyUp`.

Escape is still for your game to close a dialog, as only your game knows whether it can be closed. Use `Focus` if a menu should start with a certain control.

### Appearing & Disappearing

Frosted panels, dialogs, lists and tooltips fade in and out, except for frosted panels inside of another panel. Those are often replaced by another one at the same place (such as with tabs), and you would see both of them at once. You don't have to do anything for this, leave them out as usual when they are closed. For any other element, set a `Transition`, which can also have an offset to slide in from:

```csharp
if (_isOpen)
{
    using (_ui.Panel("Inventory"u8, new() { Width = 400, Transition = new(new Vector2(0f, 20f)) })) DrawInventory();
}
```

The UI is described again in every frame, so there is nothing left of a panel once your game doesn't add it anymore. We keep what was last drawn of it instead, and fade that out. It's only a picture, so it can't be pressed by accident while it disappears. [Clay](#clay) has transitions as well, but it would need the texts of a panel for longer than the frame they are for.

`Transition.None` turns it off for a panel, and `TransitionDuration` of the theme is how long it takes.

### Themes

The look is inspired by [Tokamak](https://nicco.love/tokamak/design/). There are only a few surfaces, and each of them has a purpose:

- Pastel is for panels that stay. It's opaque, with a hint of the accent color
- A well is a step deeper, for lists, fields and tracks
- Frost is like frosted glass, for what is only there for a moment or on top of the game
- Glaze is for everything that can be pressed. The cursor lights it up before it gets there, so you can see what reacts to it

Light comes from the top left. The borders of panels are brighter there, and a little at the opposite corner, like the edge of a sheet of glass. Buttons have the same but fainter, as there are a lot more of them. Switches have an even border instead, as the knob doesn't look like it's in the center if one side is brighter. Set `IsReflective` for an element of your own that should look like this.

The corners of a control follow those of what it's in. With a small `Padding`, such as in a list, they get smaller so that the gap is the same all the way around.

Colors fade, and everything that moves does so with a spring that never goes too far. It keeps its speed if the target changes on the way, so quickly switching something back and forth doesn't look broken.

`UITheme.CreateDark` makes a theme from a single accent color. It's a record, so you can change parts of it:

```csharp
_ui.Theme = UITheme.CreateDark(UIColor.FromHex(0x7A4CF0)) with { ControlRadius = 4 };
```

The default font is [Inter](https://rsms.me/inter/), slightly bolder than usual as thin letters are hard to read on something dark. All digits have the same width, so a number that changes doesn't move what is next to it. The debug windows use the font that comes with ImGui instead, where every letter has the same width.

A font can have several textures, which are the pages of its `.fnt` file. This is for fonts with more characters than fit in one, and letters are left out while their page is loading.

Letters such as "AV" are closer together than others, as there would be a gap between them otherwise. This is called kerning, and uses the `kerning` lines of a `.fnt` file if it has any. Our font has none for digits, so that numbers keep their width. Pairs with a space are ignored in every font, because Clay measures words one by one.

The game is blurred behind frost, which `IsFrosted` does for any element with a transparent background. We only blur the finished image once per frame, and not at all while no frost is visible. Only the parts behind frost are blurred, along with enough of what is around them for it to look the same as if we had blurred everything. A small panel is therefore a lot cheaper than one that covers the whole window. This means that only the game is behind it and never another element, as we would have to blur everything again for each layer of the UI. Lists and tooltips are nearly opaque because of this: they are mostly on top of panels, and would look like a hole in them.

### Clay

The layout is calculated by [Clay](https://github.com/nicbarker/clay), but it's internal and your game never sees it. Otherwise its types would be in the code of every game, together with its rules: a text has to stay at the same address until the frame is drawn, which is easy to get wrong in C# and only fails sometimes. `UIContext` copies all texts, so you can use an interpolated string or a `stackalloc`. A test makes sure that nothing of Clay is public.

A frame of the UI leaves nothing for the garbage collector. This includes `Text` with numbers in an interpolated string.

## Assets

### Classes & Types

#### `Assets<T>`

The assets storage is a generic collection that contains all assets for a specific asset type `T`.
Assets are ref counted and accessed via a `Handle<T>`. We also support the concept of a default asset for
cases where an asset cannot be found or is invalid.

In most cases you won't need to use this directly, as the `AssetManager` can add, load, query and release assets of any type. The storage is still useful
when you need to go through every asset of a type, and can be found with `World.UniformProvider.GetUniform<Assets<T>>()`.

#### `Handle<T>`

A lightweight reference to an asset stored in `Assets<T>`. Instead of directly accessing and storing assets
we use handles. Handles also allow us to dynamically replace the asset backing the handle (such as hot reloading).

A handle is only a number (4 bytes), which means it can be copied and compared for free. The downside is that a handle does not keep its asset loaded, this is up to whoever
loaded the asset (see [Releasing Assets](#releasing-assets)).

#### `AssetManager`

The AssetManager is the single place to work with assets of any type, and is available as `engine.Assets`:

- **Load / LoadAndWait**: Loads an asset from disk
- **Add**: Adds an asset that you created in code, such as a material or a [shape](#simple-shapes)
- **TryGet**: Gets the asset behind a handle
- **GetState**: Tells you if an asset is still loading, or if it failed
- **Release**: Releases an asset once you no longer need it

If provided with the same path+type it will return the same `Handle<T>`, ensuring resources are only loaded once. Internally the asset manager will add the asset
to an appropriate asset storage via `Assets<T>`.

There are two ways to load an asset:

- **Load**: Returns a handle straight away, and loads the asset in the background. In most cases this is what you want.
- **LoadAndWait**: Waits until the asset has loaded. This can easily take longer than a frame, so it should only be used during startup.

Both use the options from `assets.json` (see [Asset Options](#asset-options)).

It's important to note that a handle does not guarantee the asset is there, as it may still be loading. Use `TryGet` whenever you need the asset itself, this will return
false until the asset has loaded. If you need to know why, `GetState` will return one of the following:

- **None**: The handle does not point to anything, or the asset has been removed
- **Loading**: The asset is not there yet, but will be later under the same handle
- **Loaded**: The asset is ready to use
- **Failed**: The asset could not be loaded, the reason will be in the log

If an asset fails to load, the handle will point towards the default asset for that type instead (if there is one). For textures this is a checkered texture, and for fonts
this is the default font. All other types act as if there was no asset. Once the file on disk is fixed, the handle will pick up the real asset.

#### `AssetGroup`

A collection of handles that belong together, such as everything within a level. Use this to find out when all of them have loaded (for a loading screen), and to release them
all at once when they are no longer needed (see [Releasing Assets](#releasing-assets)). Every [scene](#scenes) has one.

#### `AssetProvider<TAsset, TData, TOptions>`

The asset provider is registered for each supported asset type. It is responsible for the actual loading of the asset.

It can also "cook" assets into files which published games can load without any processing (see [Published Games](#published-games)).

When providing a custom asset you will need to implement an asset provider for your type (see [Custom Assets](#custom-assets)).

### Simple Shapes

Not every mesh has to come from a file. `MeshData` has methods for simple shapes, which are added the same way as any other asset:

```csharp
var cube = engine.Assets.Add(MeshData.Cuboid(Vector3.One));
var ball = engine.Assets.Add(MeshData.Sphere(Vector3.One, segments: 32));
```

There is also a `Plane`, `Capsule`, `Cylinder` and `Quad`, the last one is for [billboards](#mesh-types--pipelines). The size is always the full size and not half of it, so a sphere of `Vector3.One` has a radius of 0.5.

`MeshData.Line` is a thin box between two points, for things such as a rope or a beam. Every line is a mesh of its own, so for many of them use a `Cuboid` and stretch each with its transform.

A `MeshData` is only the vertices and indices, before any of it is on the GPU. This is also what is read from a model file, so from here on both take the same path and a shape doesn't need to know anything about the engine. Its memory is used again for the next one once it has been added,
which means that each `MeshData` can only be added once. To show the same shape multiple times share the handle instead, this also lets them be drawn [together](#automatic-instancing).

For anything else there is `MeshData.Create`, which takes your own vertices and indices. These can be a `Vertex3D` or the vertices of a [custom mesh type](#custom-mesh-types).

Round shapes have simpler versions of themselves for when they are small on the screen, see [Levels of Detail](#levels-of-detail).

### Background Loading

Loading an asset can take a long time, decoding a large image or processing a mesh takes far longer than we have in a single frame. To avoid the game freezing, we split loading
into two steps:

1. **Read**: Runs on one of a few background threads. The file is read and all of the expensive work is done here, such as decoding images or generating LODs.
2. **Create**: Runs on the main thread at the start of a frame. This takes the result of the first step and creates the actual asset, which generally means uploading it to the GPU.

We only spend a small amount of time per frame on the second step (2ms by default, see `AssetManager.MaxTimePerFrame`). At least one asset is always created per frame, so
a single very large texture can still take longer than this.

Usage:

1. First load the assets you need, in this example we use an `AssetGroup` so that we can show a loading screen

```csharp
var level = new AssetGroup(engine.Assets);
var mesh = level.Load<Mesh>("Assets/Models/house.glb");
var texture = level.Load<GpuTexture>("Assets/Textures/house.png");
```

2. Next use the handles to setup your scene. There is no need to wait for anything here

3. In your update loop you can check how far along we are

```csharp
if (!level.IsFinished)
{
    // From 0 to 1, based on the number of assets
    ShowLoadingScreen(level.Progress);
}
```

The loading screen is entirely optional. Handles can be used before their asset has loaded, and Nebula will deal with this for you:

- **Entities** are drawn once their mesh and all the textures of their material have loaded
- **Skinned Models** are drawn once they have loaded, this is also when their animation starts
- **Audio Players** will start their sound from the beginning once it has loaded
- **Particle Emitters** will start once their texture has loaded
- **UI** will leave out images, and use the default font for any text
- **Sounds** played with `engine.Audio.Play` or `PlayAt` are skipped. These are for short sounds such as a footstep, where being late would be worse than not hearing it

This does not apply when you need the asset itself. For example: `InstantiateModel` or creating a `PhysicsShape` from a mesh all require the asset to have loaded,
so you'll need to check for this first.

When running headless nothing is loaded in the background. This is to ensure every run gives the same result.

### Releasing Assets

Assets are reference counted. Every call to `Load` or `LoadAndWait` counts as a reference, even if the asset was already loaded by something else. An asset stays in memory until all of
its references have been released.

Entities and materials hold their own references to the meshes, materials and textures they use, so releasing yours will not remove anything that is still in the scene. To show something else on an existing entity use `SetMesh` or `SetMaterial` on its `Renderable`. These will
release the previous asset and hold on to the new one.

The easiest way to manage this is to load everything through the `Assets` of a [scene](#scenes), which releases them together with its entities. This is an `AssetGroup`, which you can also use on its own:

```csharp
var level = new AssetGroup(engine.Assets);
var mesh = level.Load<Mesh>("Assets/Models/house.glb");

// Assets created in code can be added as well, the group will release them from now on
var material = level.Add(new PbrMaterial("house") { DiffuseTexture = level.Load<GpuTexture>("Assets/Textures/house.png") });

// Once we leave the level
level.Dispose();
```

When switching between levels, load the new level before disposing the old one. Any assets used by both will stay loaded, instead of being read from disk again.

If you are not using a group, call `engine.Assets.Release` once for every time you loaded the asset. Assets which are never released will stay loaded until the game closes, this
is fine for anything you always need. Both of these also work while an asset is still loading.

Audio players, animation players and particle emitters do not hold references of their own. Their sounds, animations and textures are plain values, so that you can swap an animation or texture at any time
without having to think about references. Make sure to keep the assets they use loaded for as long as they are around.

### Assets That Fail To Load

When a file is missing or damaged we log the reason, and continue with something that is easy to spot. A game that is a bit broken is a lot easier to work on than one that doesn't start:

| Asset | Shown instead |
|---|---|
| Texture | A pink and black pattern (`GpuTexture.Missing`) |
| Mesh, Skinned Model | A box with sides of 1 unit (`Mesh.Missing`). This has the material and scale of the object, so it can be very small if your model was made in centimeters |
| Font | The default font |

Everything else is left out, a missing sound is silent and a missing animation doesn't play. Use `GetState` to find out if an asset has failed, or `FailedCount` of an `AssetGroup` for many of them.

This is different when publishing, as a damaged file will stop the build. It's better to find out about these before your players do.

### Asset Options

How a file should be loaded is set in `Assets/assets.json`. This is the only place to set these options, they cannot be passed in code. Published games contain assets which have already been processed with these options,
so keeping them in one file ensures that development builds and published games always load an asset in the same way. The file contains a list of rules for each
type of asset. Every rule that matches a file is applied in order, so later rules replace the options of earlier ones:

```json
{
  "textures": [
    { "files": "Textures/*", "mips": "all" },

    // Directions, not colors
    { "files": "*_normal.png", "srgb": false }
  ],
  "meshes": [
    { "files": "Models/house.glb", "physics": true }
  ]
}
```

`files` is the path within `Assets`, where `*` matches any characters (including folders).

`textures` have the following options:

| Option | Default | Description |
|---|---|---|
| `srgb` | `true` | If the image contains colors. Set this to `false` for normal maps, roughness and any other values. |
| `mips` | `1` | The number of mip levels, including the image itself. Use `"all"` to go down to a single pixel. Without mips, textures will flicker in the distance. |
| `compress` | `true` | If the texture should be compressed to BC7 in published games. This uses a quarter of the memory, but the result is not exact. |

Textures are only compressed when their width and height are a multiple of 4, and at least one of them is 64 or more. Set `compress` to `false` for any textures where every pixel needs to be exact.

And `meshes` (these are also used for all meshes of a model file):

| Option | Default | Description |
|---|---|---|
| `type` | `"Static"` | The type of vertices, using the name from the enum they were registered with. |
| `physics` | `false` | If a `PhysicsShape` should be created which follows the triangles of the mesh. |
| `lods` | `4` | The maximum number of levels of detail. |
| `optimize` | `true` | If the triangles should be sorted so that they are faster to draw. |

The names for the other types are `models` (all meshes of a file), `skinned_models`, `animations`, `fonts` and `sounds`. These don't have any options of their own.

Every type also supports `"cook": false`, which will publish the original file instead of a processed one (see [Published Games](#published-games)).

The engine has its own `Nebula/assets.json` for the content it ships with.

### Engine Content

The shaders and default font of the engine live in `Nebula/Shaders` and `Nebula/Fonts`. These are copied to a `Nebula` folder in the output of every project using the engine, so your own shaders
can include them:

```slang
#include "Nebula/Shaders/Assets/core.slang"
```

If you need the path to one of these files in code, use `EngineContent.GetPath`.

### Published Games

Development builds read the source files and compile all shaders on every start. This is great when working on a game as any change is picked up straight away, but it's slow and means we would need to ship
Assimp and the shader compiler. When publishing with NativeAOT we do all of this work ahead of time instead, and write the results to a `Content` folder next to the game:

- **Shaders** are compiled into a single file
- **Textures** are compressed to BC7 and include all of their mips. Development builds will show them uncompressed
- **Models** are split into their meshes, skeletons and animations, which only need to be copied to the GPU
- **Fonts** are stored in a binary format
- **Sounds** which are not already compressed (`.wav` and `.flac`) are stored as [QOA](https://qoaformat.org). This takes a fifth of the size of 16 bit samples, but the result is not exact. They are decoded when loading, so there is no extra cost when playing them. If you can hear a difference, set `"cook": false` for the sound

Everything is compressed with Zstandard, and the original files are not published. Any other files (such as `.mp3`) are copied to `Content/Assets` as they are. The paths in your code stay the same as in
development builds and will always start with `Assets`. If you need to open a file without using an asset provider, use `AssetManager.GetFilePath` to find out where it is.

To know which shaders are needed, publishing starts your game without a window, runs `IApp.Initialize` and closes it again. If nothing has changed since the last time this step is skipped, otherwise only the assets
that have changed (or have different options) are cooked again. A change to the engine itself will cook everything.

There are a few things to keep in mind:

- Create all of your pipelines, effects and material shaders within `IApp.Initialize`. A shader which is only loaded later on will not be cooked, and the published game will throw an exception with its name.
- All textures, models and fonts within `Assets` are cooked, even if nothing is using them. It's worth removing any you don't need.
- Setting `"cook": false` for a file in `assets.json` publishes the original, which is then loaded the same way as in a development build. Doing this for a model will also publish Assimp.
- Set `CookAssets` to `false` within your project file to turn this off entirely. The source files and the shader compiler are published instead.
- The code which cooks assets and compiles shaders is left out of published games, as nothing would use it. This makes them about 1 MB smaller, but it also means that a published game cannot compile a shader itself.

### Custom Assets

To support your own asset type, inherit from `AssetProvider<TAsset, TData, TOptions>` and implement the two steps from above. `TData` is whatever you need to pass from one step to the other.

In this example we load a simple heightmap, `Heightmap` is our own class which implements `IAsset`.

```csharp
public record struct HeightmapOptions
{
    public float Scale = 1f;

    public HeightmapOptions()
    { }
}

public sealed class HeightmapData(float[] heights)
{
    public float[] Heights { get; } = heights;
}

public sealed class HeightmapProvider : AssetProvider<Heightmap, HeightmapData, HeightmapOptions>
{
    // What this type is called in assets.json
    public override string Name => "heightmaps";

    // Called for every option in assets.json, return false if it doesn't exist
    public override bool TrySetOption(ref HeightmapOptions options, string name, JsonElement value)
    {
        if (name != "scale") return false;

        options.Scale = value.GetSingle();
        return true;
    }

    // Runs on a background thread, do all of the expensive work here
    public override HeightmapData Read(AssetPath path, HeightmapOptions options)
    {
        var bytes = File.ReadAllBytes(path.GetFullPath());
        var heights = new float[bytes.Length];

        for (var i = 0; i < bytes.Length; i++)
        {
            heights[i] = bytes[i] / 255f * options.Scale;
        }

        return new HeightmapData(heights);
    }

    // Runs on the main thread, keep this as quick as possible
    public override Heightmap Create(HeightmapData data) => new(data.Heights);
}
```

You can then register the provider within your app. This will also create the storage for your asset, so there is nothing else to set up:

```csharp
public void Initialize(NebulaEngine engine)
{
    engine.Assets.RegisterAssetProvider(new HeightmapProvider());

    var heightmap = engine.Assets.Load<Heightmap>("Assets/Heightmaps/island.raw");
}
```

There are a few things to keep in mind:

- `Read` can run at the same time for multiple assets. It must not use the GPU or load other assets.
- If the file can't be loaded, throw an exception within `Read`. Nebula will log this and mark the asset as failed.
- If your asset needs other assets, load them within `Create` by using `Load`. Your asset will only be marked as loaded once these have loaded as well. Make sure to release them within `Destroy`, as every load counts as a reference.
- If your asset doesn't need any options, use `NoOptions` for `TOptions`. There is no need to override `TrySetOption` in this case, and `Name` is only needed for cooking.
- To use another asset in place of one that failed to load, override `Fallback`.
- To cook your asset, override `CookedExtensions`, `Cook` and `ReadCooked`. `Cook` writes the result of `Read` to a file when publishing, and `ReadCooked` is then used instead of `Read` in the published game.
- If a file can contain multiple assets (such as the animations of a model), override `GetLabels` so that all of them are cooked.
- If your file uses other files, override `AddDependencies`. Your asset will then be cooked again when any of these change.
- If `TData` implements `IDisposable`, it will be disposed once Nebula is done with it. This data can be quite large, so it's worth using pooled or native memory over allocating a new array each time.

### Default Supported Assets

These assets are supported out of the box:

- Font
- Texture
- Audio
- Mesh
- Skinned Model
- Model (all meshes of a model file)
- Animation Clip

Materials are created in code and added with `engine.Assets.Add`:

```csharp
var bricks = engine.Assets.Add(new PbrMaterial("bricks")
{
    DiffuseTexture = engine.Assets.Load<GpuTexture>("Assets/Textures/bricks.png"),
    NormalTexture = engine.Assets.Load<GpuTexture>("Assets/Textures/bricks_normal.png"),
    Roughness = 0.9f,
});
```

A new material is white, without any textures, so you only have to set what is different. `Sampler` changes how all of its textures are sampled, and each texture also has a sampler of its own. Set `IsUnlit` for anything that should not be affected by lights, such as a sign that
glows or a sky. To draw it in a completely different way, give it a [shader of its own](#custom-material-shaders).

The name is optional and only shows up in the debug windows, where a material without one is called by its number. A material only starts to hold references to its textures and shader once it is added, so these have to exist by then. This way it does not need to know about the engine, and one that is never added does not keep anything loaded.

### Hot Reloading

The `AssetManager` watches the `Assets` folder, and reloads an asset when its file changes. Handles stay the same, so everything using the asset gets the new version. If the new file can't be loaded, we keep the previous version.
Some programs write a file in several steps, so we wait until there have been no changes for 100 ms before loading it again.

Changing `assets.json` will reload every asset that now has different options.

Shaders are reloaded as well, including those of the engine. When a file changes we recreate every pipeline that uses it, even if it's only included by another shader. This is useful for shared files such as
`core.slang`, where a single change can affect most of the engine. Compiling shaders is slow so this happens in the background, and we continue to draw with the previous pipelines until the new ones
are ready. If a shader has an error it will be in the log, and the previous pipeline is used until you fix it.

None of this applies to published games, as they don't include the source files.

There are a few cases where the new version isn't picked up straight away:

- **Skinned Models**: Only characters created after the reload will use the new model
- **Physics**: Bodies created from a mesh will keep their previous shape
- **Audio**: Sounds which are already playing will continue to use the previous version

Paths such as `Assets/Models/house.glb` are relative to the folder of the app. We don't use the working directory, as this depends on how the app was started. A shortcut or a terminal could be in any other folder, and then nothing would be found.

This means that hot reloading looks at the copies in the output folder by default. Two environment variables make it work on the source files instead, both can be set in `launchSettings.json` (relative to the output folder):

- `NEBULA_ASSETS_PATH`: The project folder, which contains `Assets`.
- `NEBULA_ENGINE_PATH`: The root of the Nebula repository, for the shaders of the engine itself.


## Testing & Debugging

### Running Without A Window

Set `Headless` within your `EngineConfig` to run a game without showing a window. It runs as fast as it can for a number of frames, and then saves the last one as a picture:

```csharp
Headless = HeadlessConfig.FromArguments(args),
```

```powershell
MyGame.exe --headless picture.png --frames 120 --audio sound.wav
```

This is how we find out if a change broke something. Every frame takes 1/60 of a second no matter how long it really took, there is no input, and assets are loaded right away, so every run gives you the same picture. Only a few pixels along edges can change, as objects are not always drawn in the same order. Everything that
would have been heard is saved as well when using `--audio`.

### Debug View

`DebugUI` shows what is in a running game: all entities and their components, the loaded assets, how long each pass takes and the settings of the renderer. It also takes care of [ImGui](https://github.com/ocornut/imgui), so you can add windows of your own:

```csharp
_debugUI = new DebugUI(engine, _sceneRenderer) { IsVisible = false };

// Within your rendering
_debugUI.BeginFrame();
_sceneRenderer.Render(surfaceTexture, multiSampleTexture);

if (ImGui.Begin("Enemies"u8)) ImGui.Text($"Count: {_enemyCount}");
ImGui.End();

_debugUI.Render();
```

To only see how long the passes take, add them to a panel of your own [UI](#user-interface). Passes that belong together are a single line with their total, such as everything that ambient occlusion needs. Press it to see how long each of them takes. This is easier to read while playing than the full view:

```csharp
using (_ui.FrostPanel("Timings"u8, new() { Width = 240, Padding = 6, Direction = Direction.Down }))
{
    _debugUI.AddPassTimeText(_ui);
}
```

A component that implements `IDebugComponent` decides what is shown for it. This is only meant for working on a game, use our [UI](#user-interface) for anything that players get to see.

### Gizmos

A `GizmoComponent` draws the lines of a shape, for things that you can't see otherwise such as a trigger:

```csharp
trigger.Add(new GizmoComponent(GizmoType.Box, size, color));
```

The size has three numbers, and what they mean depends on the shape:

| Shape | X | Y | Z |
| ----- | - | - | - |
| `Box` | Width | Height | Depth |
| `Sphere` | Radius | | |
| `Cone` | Radius | Height | |
| `Cylinder` | Radius | Height | |
| `Line` | Where it ends, relative to the entity | | |
| `Circle` | Radius | | |
| `Quad` | Width | Height | |

Gizmos move, turn and scale with the transform of their entity, and are hidden behind objects in front of them. A cone has its tip at the top, a circle lies flat and a quad stands upright. All lines are one pixel wide, as neither Direct3D 12 nor Metal can draw wider ones.

The shape, size and color can be changed at any time. The Gizmos scene of the playground uses this for a trigger that turns red when something is in it, and a line to whatever a guard can see.

### API Reference

The [API reference](/nebula/api/) is generated from the comments in the code. Create it again after changing anything that games can use:

```bash
dotnet run tools/api-docs.cs -- ../i32labs.github.io
```

Only what games need is public, everything else in the engine is internal. This keeps the reference short, and lets us change how something works without breaking any games. If something that you need is missing, make it public along with a comment.

## Scene Format & Prefabs

This section describes the in development scene format (and prefab format). These are files, and not yet connected to the [`Scene`](#scenes) used in code.

### Prefab

```json
{
  "version": 1,
  "prefab": {
    "name": "PlayerWithGun",
    "entities": [
      {
        "EntityName": "Player",
        // GlobalTransform is added via "required components"
        "Transform3D": {
          "Translation": [0, 1, 0],
          "Rotation": [0, 0, 0, 1],
          "Scale": [1, 1, 1]
        },
        // ViewVisibility and InheritedVisibility are added via "required components"
        "Visibility": "Inherited",
        // What the renderer needs is added via "required components"
        "Renderable": {  
            // Link up assets / resources
            "Mesh": "$meshes.capsule",
            "Material": "$materials.player"
        }
      },
      {
        "EntityName": "PlayerGun",
        "Transform3D": {
          "Translation": [0.9, 0, 0.2],
          "Rotation": [0, 0.707, 0, 0.707],
          "Scale": [0.01, 0.01, 0.01]
        },
        "Visibility": "Inherited",
        "Renderable": {  
            "Mesh": "$meshes.m1911",
            "Material": "$materials.gun"
        },
        "ChildOf": { "parent": "@Player" }
      }
    ]
  },
  // All resources or 'assets' are defined here, the asset group name is registered in the engine
  "resources": {
    // Mesh
    "meshes": {
      // This mesh is defined inline, it'll be created dynamically based on the properties
      "capsule": { 
        "type": "inline", 
        // Properties is a custom object defined for each inline asset
        "properties": { 
          // A simple example, set the shape, but we could also pass extra params in here like size
          "shape": "capsule"
        } 
      },
      
      // Resources can be loaded directly from a file using the resource loader
      // We may also specify custom options
      "m1911": { "type": "file", "path": "Assets/M1911.obj", "options": {} }
    },
    // StandardMaterial
    "materials": {
      // Resources can be defined inline without loading from a file
      "gun": { 
        "type": "inline", 
        // These properties are specific to the material
        "properties": { 
          "color": [1, 0, 0, 0] 
        } 
      }
    }
  }
}

```

### Scene

```json
{
  "version": 1,
  "scene": {
    "entities": [
      {
        "EntityName": "Player",
        // GlobalTransform is added via "required components"
        "Transform3D": {
          "Translation": [0, 1, 0],
          "Rotation": [0, 0, 0, 1],
          "Scale": [1, 1, 1]
        },
        // ViewVisibility and InheritedVisibility are added via "required components"
        "Visibility": "Inherited",
        // What the renderer needs is added via "required components"
        "Renderable": {  
            "Mesh": "$meshes.capsule",
            "Material": "$materials.player"
        }
      },
      {
        "EntityName": "PlayerGun",
        "Transform3D": {
          "Translation": [0.9, 0, 0.2],
          "Rotation": [0, 0.707, 0, 0.707],
          "Scale": [0.01, 0.01, 0.01]
        },
        "Visibility": "Inherited",
        "Renderable": {  
            "Mesh": "$meshes.m1911",
            "Material": "$materials.gun"
        },
        "ChildOf": { "parent": "@Player" }
      }
    ]
  },
  "resources": {
    "meshes": {
      "capsule": { "type": "procedural", "shape": "capsule" },
      "m1911": { "type": "file", "path": "Assets/M1911.obj" }
    },
    "materials": { 
        "gun": {  "type": "inline",  "properties": { "color": [1, 0, 0, 0] } } 
    }
  }
}

```
