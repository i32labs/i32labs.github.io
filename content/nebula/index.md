+++
title = 'Nebula'
date = 2026-02-06T00:00:00-00:00
draft = false
+++

## Introduction

![Nebula Logo Dark](nebula_logo_dark.png)

Nebula is a D3D12 based GPU driven renderer using modern bindless techniques.

## Minimum Requirements

Nebula makes use of dynamic resources, D3D12 Feature Level 12_1 and Shader Model 6.6. This places hard minimum system requirements on the engine.
The recommended requirements bring in support for Enhanced Barriers. These are not currently used, but may become minimum requirements in the future.

| GPU | Minimum | Recommended |
|---|---|---|
| AMD | GCN5 | RDNA1 |
| Nvidia | Maxwell2 | Maxwell2 |
| Intel | Gen11 | Xe-HPG |
| Qualcomm | X1 | X1 |

CPUs make use of the .NET 11 baseline.

| CPU | Minimum |
|---|---|
| x86_64 | x86-64-v2 | 
| arm64 | armv8.0-a + LSE |

Windows 10, 1909 is required (or Windows Server 2022). Please pay attention to the required revision numbers.

| Windows | Version | Revision |
|---|---|---|
| Windows 10 | 1909 | 1350 |
| Windows 10 | 2004 | 789 |
| Windows 10 | 20H2 | 789 |

## Technical Limits

The below table describes the technical limits of Nebula, you will most likely encounter GPU / CPU bottlenecks before you reach these limits.

| Area | Limit | Notes |
|---|---|---|
| Meshes | 16,384 | |
| Mesh LODs | 65,536 | Four for each mesh when all meshes are used |
| Vertices | 128 MB | About 2.1 million static or 1.4 million skinned vertices |
| Indices | 128 MB | About 33.5 million indices |
| Instances | 65,536 | All of them can be visible at once |
| Skinned Instances | 1,024 | Up to 256 bones each |
| Materials | 65,536 | |
| Mesh Types | 128 | Each can have its own scene, depth and shadow pipeline |
| Lights | 1,024 | One is reserved for the sun. Pixels only check the lights that reach their part of the view, so many small lights are a lot cheaper than large ones |
| Shadow Maps | 4 | All used by the sun, one for each cascade. Point and spot lights do not cast shadows yet |
| Gizmos | 16,384 | Up to 2,048 of each type can be visible at once |


## Useful Resources

- https://asawicki.info/articles/state_of_gpu_hardware_2025.php


## Design Goals

Nebula is designed as a modern bindless gpu driven rendering engine. What does this mean?

All scene resources are stored in persistent large buffers on the GPU. This includes things like meshes, lods, materials, instances etc. Resources interact and depend on each other via indices into the global buffers. Notably Nebula uses a global vertex and index buffers for all meshes (inspired by ID tech and other modern renderers). This allows the GPU to access all vertex data without the need of cpu side commands.

Scenes are culled on the GPU using a compute shader, draw calls are setup in draw indirect buffers. The CPU does not issue individual draw calls, but instead grouped calls based on batched passes using MultiDrawIndirect. All render pass data is sent to the GPU via a root constant (indices pointing towards the srv descriptors of the buffers).

We aim to keep pipeline counts low, and only use a single global root signature for all shaders. This follows a similar approach to Frostbite and Cyberpunk 2077. By default we allocate 128 byte for a dynamic push / root constant, and provide CBV access to shaders that may need it (such as camera position data).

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

###  `DescriptorHandle<T>`

DescriptorHandle's are a one-to-one match with slangs DescriptorHandle. They provide type safety both in c# and slang itself, with the expense of double memory usage (2 uints vs 1 uint). In most cases you should be fine to use this, and the extra type safety is a massive benefit.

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

###  `LiteDescriptorHandle<T>`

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

## Assets

### Classes & Types

#### `Assets<T>`

The assets storage is a generic collection that contains all assets for a specific asset type `T`.
Assets are ref counted and accessed via a `Handle<T>`. We also support the concept of a default asset for
cases where an asset cannot be found, is still loading or is invalid.

Assets can be added, removed and queried from the storage. Although if loading from disk, assets should be loaded
via the `AssetManager`

#### `Handle<T>`

A lightweight reference to an asset stored in `Assets<T>`. Instead of directly accessing and storing assets
we use handles. Handles also allow us to dynamically replace the asset backing the handle (such as hot reloading).

#### `AssetManager`

The AssetManager is responsible for loading assets from disk. If provided with the same uri+type it will
return the same `Handle<T>` ensuring resources are only loaded once.

Internally the asset manager will add the asset to an appropriate asset storage via `Assets<T>`.

#### `AssetProvider<TAsset, TOptions>`

The asset provider is registered for each supported asset type. It is responsible for the actual loading of the asset.

Assets are currently processed every time they are loaded. "Cooking" them into files which Nebula can load without any processing is planned.

When providing a custom asset you will need to implement an asset provider for your type.


### Default Supported Assets

These assets are supported out of the box:

- Font
- Texture
- Audio
- Mesh
- Scene (only the meshes of a model file)
- Animation Clip

Materials are created in code and added to `Assets<PbrMaterial>`. Skinned models are loaded with `SkinnedModels`.

### Asset Storage

- Assets/


### Hot Reloading

The `AssetManager` watches the `Assets` folder, and reloads an asset when its file changes. Handles stay the same, so everything using the asset gets the new version.

By default this is the folder in the working directory. Two environment variables make it work on the source files instead, both can be set in `launchSettings.json`:

- `NEBULA_ASSETS_PATH`: The project folder, which contains `Assets`.
- `NEBULA_ENGINE_PATH`: The root of the Nebula repository, for the shaders of the engine itself.

### TODO:

- Asset Dependencies (e.g., Material -> Shader, Texture)


## Scene Format & Prefabs

This section describes the in development scene format (and prefab format)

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
        // GpuInstanceData, GpuInstanceDirty, GpuInstanceId are added via "required components"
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
        // GpuInstanceData, GpuInstanceDirty, GpuInstanceId are added via "required components"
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

## Global Buffers

These core buffers are used throughout Nebula. A subset of these are passed to the graphics shader via a root constant.

### Meshes

Provides information necessary for the global vertices buffer to render a mesh (`VertexStride`, and `VertexByteOffset`). Also contains bounding information for compute based culling (`BoundingSphereCenter` and `BoundingSphereRadius`).

Points towards one or more mesh lods for actual index data  for rendering the mesh as various levels of detail (via `LodCount` and `LodBaseIndex`).

### MeshLODs

Provides information necessary for interpretation of the global index buffer (`IndexElementOffset` and `IndexElementCount`).

Also contains `ScreenSizeThreshold` used to determine when the LOD should be active.

### Vertices

Global byte buffer containing all vertices of varying strides. 

### Vertex Positions

Global Vector4 buffer containing position data for all vertices. Used during depth pre-pass and shadow mapping to reduce memory bandwidth within the shaders.

### Indices

Global `uint` buffer containing all indices.

### Instances

Every instance in the scene will have an item in this buffer. This determines where a mesh should be rendered alongside the material, optional skinning transforms, flags and the render pipeline.

The render pipeline can override the pbr material if needed (in that case, just set it to 0).

### Visible Scene Instances

The index of the instance for each draw of the scene, written by the culling compute shader.

### Visible Shadow Instances

The same for shadows, with a block of `MaxInstances` for each cascade.

### Materials

PBR based material properties. 

### Lights

All lights within the scene, the first one is always the sun. This is a constant buffer, as reading several lights for each pixel is a lot faster from one. This also limits how many lights there can be, as a constant buffer can be 64 KB at most.

The `Range` of a point or spot light is where it ends. It fades out towards that, and is at about half brightness at a quarter of it.

### Light Clusters

Which lights reach each part of what the camera sees, written by the light culling compute shader (clustered forward rendering). The view is split into 16 x 9 x 24 cells, which get deeper with the distance to the camera.

Each cell has a bit for every light, so there is no limit to how many lights can overlap. In front of those is one more number with a bit for each group of 32 lights, so that pixels can skip the empty ones. The sun isn't part of this, as every pixel checks it.

### Bone Matrices

Bone transforms for skinning.

### Indirect Scene Arguments

The draw arguments for the scene, written by the culling compute shader. There is room for `MaxInstances` draws, shared by all pipelines.

### Indirect Shadow Arguments

The draw arguments for shadows, with a block of `MaxInstances` for each cascade.

### Draw Offsets

Where the draws of each pipeline start within the indirect arguments. This is calculated on the CPU each frame from how many instances each pipeline has, so there is always enough room for all of them to be visible.

### Indirect Count

A global indirect count buffer for all passes to write to. 
The first 8 counts are reserved for specialized passes.

The next block of `MaxPipelines` is reserved for the scene compute shader and rendering.

Afterwards there is a block of `MaxPipelines` for each shadow cascade.

### Draw Ids

Counts up from 0 to `MaxInstances`. It is bound as a per instance vertex buffer, so together with the first instance of a draw, the vertex shader knows which draw it belongs to. That is used to look up the instance in the visible instances.
