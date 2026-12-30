+++
title = 'Nebula.Meshing'
url = '/nebula/api/meshing/'
summary = '''[`Mesh`](/nebula/api/meshing/#mesh), [`MeshData`](/nebula/api/meshing/#meshdata), [`MeshHelpers`](/nebula/api/meshing/#meshhelpers), [`MeshLod`](/nebula/api/meshing/#meshlod), [`MeshLodData`](/nebula/api/meshing/#meshloddata), [`MeshOptions`](/nebula/api/meshing/#meshoptions), [`Model`](/nebula/api/meshing/#model)'''
+++

## Mesh {#mesh}

```csharp
public sealed class Mesh : IAsset
```

The triangles of an object on the GPU, along with its levels of detail. Any number of entities can use the same one.

| Member | Description |
| -- | -- |
| `static Handle<Mesh> Missing { get; }` | A box that is shown in place of models that couldn't be loaded. |
| `string Label { get; }` | Gets the readable label for this asset. |
| `uint Type { get; }` | Gets the type of mesh this is, determines the pipeline used to render it. |
| `GpuBufferHandle VertexHandle { get; }` | Gets the handle to the vertex buffer allocation. |
| `GpuBufferHandle VertexPositionHandle { get; }` | Gets the handle to the vertex positions buffer allocation. Used for depth pre-pass and shadow pass to avoid fetching unnecessary vertex attributes. |
| `MeshLod[] Lods { get; }` | Gets the LODs for this mesh, ordered from highest to lowest detail. |
| `uint VertexCount { get; }` | Gets how many vertices are currently in the vertex buffer allocation. |
| `Vector3 BoundingSphereCenter { get; init; }` | Bounding sphere center in model space. Used for frustum culling. |
| `float BoundingSphereRadius { get; init; }` | Bounding sphere radius in model space. Used for frustum culling. |
| `PhysicsShape? PhysicsShape { get; }` |  |
| `static Mesh Create<TVertex, TIndex>(string name, ReadOnlySpan<TVertex> vertexData, ReadOnlySpan<TIndex> indexData, GlobalBuffers globalBuffers, VertexLayoutRegistry vertexLayoutRegistry)` | Creates a mesh with vertices and indices. |
| `static Mesh Create<TVertex, TIndex>(string name, ReadOnlySpan<TVertex> vertexData, ReadOnlySpan<TIndex> indexData, PhysicsShape? physicsShape, GlobalBuffers globalBuffers, VertexLayoutRegistry vertexLayoutRegistry)` |  |
| `static Mesh Create(MeshData data, GlobalBuffers globalBuffers, VertexLayoutRegistry vertexLayoutRegistry)` | Creates a mesh from data that was read before. |
| `static Mesh CreateWithLods<TVertex>(string name, ReadOnlySpan<TVertex> vertexData, ReadOnlySpan<MeshLod> lods, PhysicsShape? physicsShape, GlobalBuffers globalBuffers, VertexLayoutRegistry vertexLayoutRegistry, ValueTuple<Vector3, float>? bounds = default, bool shareIndices = false)` | Creates a mesh with raw vertices, and indices that are on the GPU already. These are freed if it fails. `bounds`: The bounding sphere, by default the one around the vertices. `shareIndices`: Whether the indices are also used by other meshes. They have to be freed after all of these are gone. |
| `static Mesh CreateRaw(string name, uint typeId, ReadOnlySpan<byte> vertexData, uint vertexStride, ReadOnlySpan<byte> indexData, uint indexStride, PhysicsShape? physicsShape, GlobalBuffers globalBuffers, VertexLayoutRegistry vertexLayoutRegistry)` | Creates a mesh with raw vertices and indices. |
| `static Mesh CreateRawWithLods(string name, uint typeId, ReadOnlySpan<byte> vertexData, uint vertexStride, ReadOnlySpan<MeshLod> lods, PhysicsShape? physicsShape, GlobalBuffers globalBuffers, VertexLayoutRegistry vertexLayoutRegistry, ValueTuple<Vector3, float>? bounds = default, bool shareIndices = false)` | Creates a mesh with raw vertices, and indices that are on the GPU already. These are freed if it fails. `bounds`: The bounding sphere, by default the one around the vertices. `shareIndices`: Whether the indices are also used by other meshes. They have to be freed after all of these are gone. |
| `void Destroy()` | Called when this specific instance of the asset is destroyed. |

## MeshData {#meshdata}

```csharp
public sealed class MeshData
```

Everything a [`Mesh`](/nebula/api/meshing/#mesh) is created from, before any of it is on the GPU. Add it to the [`AssetManager`](/nebula/api/assets/#assetmanager) to create the mesh. The buffers are reused once it's disposed.

| Member | Description |
| -- | -- |
| `required string Name { get; init; }` |  |
| `required uint MeshType { get; init; }` | Gets the type of mesh this is, which the vertices are packed for. |
| `required MemoryOwner<byte> Vertices { get; init; }` |  |
| `required uint VertexStride { get; init; }` |  |
| `required MemoryOwner<uint> Indices { get; init; }` | Gets the indices of all levels of detail, one after the other. |
| `required MeshLodData[] Lods { get; init; }` | Gets the levels of detail, ordered from highest to lowest. |
| `ValueTuple<Vector3, float>? Bounds { get; init; }` | Gets a sphere with all vertices inside of it, null to find it once the mesh is created. |
| `PhysicsShape? PhysicsShape { get; }` | Gets the shape for physics. The mesh takes it from here. |
| `static MeshData Create<TVertex, TMeshType>(string name, TMeshType meshType, ReadOnlySpan<TVertex> vertices, ReadOnlySpan<uint> indices, ReadOnlySpan<MeshLodData> lods = default)` | Creates a mesh from vertices of any type, see [`SceneRenderer.RegisterMeshType`](/nebula/api/rendering/#scenerenderer) for your own. `indices`: Three for each triangle, counterclockwise when seen from the front. `lods`: Which of the indices each level of detail uses, starting with the most detailed one. All of them are for the mesh itself by default. |
| `void Dispose()` |  |
| `static MeshData Quad(Vector2 size, string name = "quad")` | Creates a flat rectangle that faces the camera, for use with [`MeshType.Billboard`](/nebula/api/rendering/#meshtype). |
| `static MeshData Plane(Vector2 size, int uvRepeat = 1, bool generatePhysicsMesh = false, string name = "plane")` | Creates a horizontal plane that faces up. `size`: The size along X and Z. `uvRepeat`: How many times the texture repeats along each side. `generatePhysicsMesh`: Whether to create [`MeshData.PhysicsShape`](/nebula/api/meshing/#meshdata). |
| `static MeshData Sphere(Vector3 size, int segments = 24, string name = "sphere")` | `size`: The diameter along each axis. `segments`: How many segments there are around the sphere, more make its outline rounder. There are fewer when it's small on screen. |
| `static MeshData Cuboid(Vector3 size, bool invertNormals = false, string name = "cuboid")` | `invertNormals`: Makes the inside visible instead of the outside, such as for a skybox. |
| `static MeshData Line(Vector3 start, Vector3 end, float thickness, string name = "line")` | Creates a straight line between two points, such as for a rope or a beam. It has a thickness in the world, so it gets thinner with distance. |
| `static MeshData Capsule(float radius, float height, string name = "capsule")` |  |
| `static MeshData Cylinder(float radius, float height, string name = "cylinder")` |  |

## MeshHelpers {#meshhelpers}

```csharp
public class MeshHelpers
```

For meshes that are created in code.

| Member | Description |
| -- | -- |
| `static void RecalculateNormals(Span<Vertex3D> vertices, ReadOnlySpan<uint> indices)` |  |

## MeshLod {#meshlod}

```csharp
public record struct MeshLod
```

A version of a mesh, usually with fewer triangles for when it is further away. All of them share the same vertices.

| Member | Description |
| -- | -- |
| `MeshLod(GpuBufferHandle IndexHandle, float ScreenSizeThreshold)` | A version of a mesh, usually with fewer triangles for when it is further away. All of them share the same vertices. |
| `GpuBufferHandle IndexHandle { get; set; }` |  |
| `float ScreenSizeThreshold { get; set; }` |  |
| `static float GetThreshold(float error, float boundingRadius)` | Gets the threshold for something that isn't exact, so that the difference is less than half a pixel. `error`: How far this is away from the real shape at most. `boundingRadius`: The radius of the bounding sphere of the mesh. |

## MeshLodData {#meshloddata}

```csharp
public readonly record struct MeshLodData
```

| Member | Description |
| -- | -- |
| `MeshLodData(int FirstIndex, int IndexCount, float ScreenSizeThreshold)` | `FirstIndex`: Where its indices start in [`MeshData.Indices`](/nebula/api/meshing/#meshdata). `ScreenSizeThreshold`: It's used when the bounding sphere is smaller than this on the screen, where a radius of 1 is half of the height. Ignored for the first one, and [`MeshLod.GetThreshold`](/nebula/api/meshing/#meshlod) finds one for how far off it is. |
| `int FirstIndex { get; init; }` | Where its indices start in [`MeshData.Indices`](/nebula/api/meshing/#meshdata). |
| `int IndexCount { get; init; }` |  |
| `float ScreenSizeThreshold { get; init; }` | It's used when the bounding sphere is smaller than this on the screen, where a radius of 1 is half of the height. Ignored for the first one, and [`MeshLod.GetThreshold`](/nebula/api/meshing/#meshlod) finds one for how far off it is. |

## MeshOptions {#meshoptions}

```csharp
public record struct MeshOptions
```

How a mesh is imported from a file.

| Member | Description |
| -- | -- |
| `MeshOptions()` |  |
| `uint MeshType` | Which vertices it has, as registered in [`VertexLayoutRegistry`](/nebula/api/registry/#vertexlayoutregistry). Static ones by default. |
| `bool GeneratePhysicsMesh` |  |
| `uint LodCount` |  |
| `bool OptimizeMesh` |  |

## Model {#model}

```csharp
public sealed class Model : IAsset
```

All meshes of a model file.

| Member | Description |
| -- | -- |
| `required string Label { get; init; }` | Gets the readable label for this asset. |
| `required IReadOnlyDictionary<string, Handle<Mesh>> Meshes { get; init; }` | The meshes, which are released together with this. |
| `void Destroy()` | Called when this specific instance of the asset is destroyed. |
