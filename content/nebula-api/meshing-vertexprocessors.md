+++
title = 'Nebula.Meshing.VertexProcessors'
url = '/nebula/api/meshing-vertexprocessors/'
summary = '''[`IVertexProcessor`](/nebula/api/meshing-vertexprocessors/#ivertexprocessor), [`SkinnedVertexProcessor`](/nebula/api/meshing-vertexprocessors/#skinnedvertexprocessor), [`Vertex2DProcessor`](/nebula/api/meshing-vertexprocessors/#vertex2dprocessor), [`Vertex3DProcessor`](/nebula/api/meshing-vertexprocessors/#vertex3dprocessor)'''
+++

## IVertexProcessor {#ivertexprocessor}

```csharp
public interface IVertexProcessor
```

Knows how the vertices of a type of mesh are stored.

| Member | Description |
| -- | -- |
| `uint VertexStride { get; }` | Used to ensure vertex processors are not registered to the wrong types. |
| `float MaxMovement { get; }` | How far the shader moves vertices at most, in the units of the mesh. Without this, meshes disappear while a part of them can still be seen. |
| `ValueTuple<Vector3, float> CalculateFromAABB(ReadOnlySpan<byte> rawBuffer)` | Gets a sphere with all vertices inside of it, which decides whether a mesh can be seen. |
| `void PackVertices(Span<byte> rawBuffer, ReadOnlySpan<Vector3> vertices, ReadOnlySpan<Vector3> normals, ReadOnlySpan<Vector3> texCoords, ReadOnlySpan<Vector4> colors, ReadOnlySpan<Vector3> tangents)` | Creates vertices from those of a model, only needed for loading meshes from files. Texture coordinates, colors and tangents are empty if the model has none. |
| `void UnpackPositions(ReadOnlySpan<byte> rawBuffer, Span<Vector4> positions)` | Gets where each vertex is, with a W of 1. |

## SkinnedVertexProcessor {#skinnedvertexprocessor}

```csharp
public sealed class SkinnedVertexProcessor : IVertexProcessor
```

Vertex processor for skinned vertices.

| Member | Description |
| -- | -- |
| `uint VertexStride { get; }` | Used to ensure vertex processors are not registered to the wrong types. |
| `ValueTuple<Vector3, float> CalculateFromAABB(ReadOnlySpan<byte> rawBuffer)` | Gets a sphere with all vertices inside of it, which decides whether a mesh can be seen. |
| `void PackVertices(Span<byte> rawBuffer, ReadOnlySpan<Vector3> vertices, ReadOnlySpan<Vector3> normals, ReadOnlySpan<Vector3> texCoords, ReadOnlySpan<Vector4> colors, ReadOnlySpan<Vector3> tangents)` | Creates vertices from those of a model, only needed for loading meshes from files. Texture coordinates, colors and tangents are empty if the model has none. |
| `void UnpackPositions(ReadOnlySpan<byte> rawBuffer, Span<Vector4> positions)` | Gets where each vertex is, with a W of 1. |

## Vertex2DProcessor {#vertex2dprocessor}

```csharp
public sealed class Vertex2DProcessor : IVertexProcessor
```

Vertex processor for standard 2D vertices.

| Member | Description |
| -- | -- |
| `uint VertexStride { get; }` | Used to ensure vertex processors are not registered to the wrong types. |
| `ValueTuple<Vector3, float> CalculateFromAABB(ReadOnlySpan<byte> rawBuffer)` | Gets a sphere with all vertices inside of it, which decides whether a mesh can be seen. |
| `void PackVertices(Span<byte> rawBuffer, ReadOnlySpan<Vector3> vertices, ReadOnlySpan<Vector3> normals, ReadOnlySpan<Vector3> texCoords, ReadOnlySpan<Vector4> colors, ReadOnlySpan<Vector3> tangents)` | Creates vertices from those of a model, only needed for loading meshes from files. Texture coordinates, colors and tangents are empty if the model has none. |
| `void UnpackPositions(ReadOnlySpan<byte> rawBuffer, Span<Vector4> positions)` | Gets where each vertex is, with a W of 1. |

## Vertex3DProcessor {#vertex3dprocessor}

```csharp
public sealed class Vertex3DProcessor : IVertexProcessor
```

Vertex processor for standard 3D vertices.

| Member | Description |
| -- | -- |
| `uint VertexStride { get; }` | Used to ensure vertex processors are not registered to the wrong types. |
| `ValueTuple<Vector3, float> CalculateFromAABB(ReadOnlySpan<byte> rawBuffer)` | Gets a sphere with all vertices inside of it, which decides whether a mesh can be seen. |
| `void PackVertices(Span<byte> rawBuffer, ReadOnlySpan<Vector3> vertices, ReadOnlySpan<Vector3> normals, ReadOnlySpan<Vector3> texCoords, ReadOnlySpan<Vector4> colors, ReadOnlySpan<Vector3> tangents)` | Creates vertices from those of a model, only needed for loading meshes from files. Texture coordinates, colors and tangents are empty if the model has none. |
| `void UnpackPositions(ReadOnlySpan<byte> rawBuffer, Span<Vector4> positions)` | Gets where each vertex is, with a W of 1. |
