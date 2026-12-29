+++
title = 'Nebula.Meshing.VertexProcessors'
url = '/nebula/api/meshing-vertexprocessors/'
summary = '''[`IVertexProcessor`](/nebula/api/meshing-vertexprocessors/#ivertexprocessor), [`SkinnedVertexProcessor`](/nebula/api/meshing-vertexprocessors/#skinnedvertexprocessor), [`Vertex2DProcessor`](/nebula/api/meshing-vertexprocessors/#vertex2dprocessor), [`Vertex3DProcessor`](/nebula/api/meshing-vertexprocessors/#vertex3dprocessor)'''
+++

## IVertexProcessor {#ivertexprocessor}

```csharp
public interface IVertexProcessor
```

A type that can pack individual vertex attributes into a vertex buffer.

| Member | Description |
| -- | -- |
| `uint VertexStride { get; }` | Used to ensure vertex processors are not registered to the wrong types. |
| `ValueTuple<Vector3, float> CalculateFromAABB(ReadOnlySpan<byte> rawBuffer)` | Calculate bounding sphere from AABB. |
| `void PackVertices(Span<byte> rawBuffer, ReadOnlySpan<Vector3> vertices, ReadOnlySpan<Vector3> normals, ReadOnlySpan<Vector3> texCoords, ReadOnlySpan<Vector4> colors, ReadOnlySpan<Vector3> tangents)` |  |
| `void UnpackPositions(ReadOnlySpan<byte> rawBuffer, Span<Vector4> positions)` |  |

## SkinnedVertexProcessor {#skinnedvertexprocessor}

```csharp
public sealed class SkinnedVertexProcessor : IVertexProcessor
```

Vertex processor for skinned vertices.

| Member | Description |
| -- | -- |
| `uint VertexStride { get; }` | Used to ensure vertex processors are not registered to the wrong types. |
| `ValueTuple<Vector3, float> CalculateFromAABB(ReadOnlySpan<byte> rawBuffer)` | Calculate bounding sphere from AABB. |
| `void PackVertices(Span<byte> rawBuffer, ReadOnlySpan<Vector3> vertices, ReadOnlySpan<Vector3> normals, ReadOnlySpan<Vector3> texCoords, ReadOnlySpan<Vector4> colors, ReadOnlySpan<Vector3> tangents)` |  |
| `void UnpackPositions(ReadOnlySpan<byte> rawBuffer, Span<Vector4> positions)` |  |

## Vertex2DProcessor {#vertex2dprocessor}

```csharp
public sealed class Vertex2DProcessor : IVertexProcessor
```

Vertex processor for standard 2D vertices.

| Member | Description |
| -- | -- |
| `uint VertexStride { get; }` | Used to ensure vertex processors are not registered to the wrong types. |
| `ValueTuple<Vector3, float> CalculateFromAABB(ReadOnlySpan<byte> rawBuffer)` | Calculate bounding sphere from AABB. |
| `void PackVertices(Span<byte> rawBuffer, ReadOnlySpan<Vector3> vertices, ReadOnlySpan<Vector3> normals, ReadOnlySpan<Vector3> texCoords, ReadOnlySpan<Vector4> colors, ReadOnlySpan<Vector3> tangents)` |  |
| `void UnpackPositions(ReadOnlySpan<byte> rawBuffer, Span<Vector4> positions)` |  |

## Vertex3DProcessor {#vertex3dprocessor}

```csharp
public sealed class Vertex3DProcessor : IVertexProcessor
```

Vertex processor for standard 3D vertices.

| Member | Description |
| -- | -- |
| `uint VertexStride { get; }` | Used to ensure vertex processors are not registered to the wrong types. |
| `ValueTuple<Vector3, float> CalculateFromAABB(ReadOnlySpan<byte> rawBuffer)` | Calculate bounding sphere from AABB. |
| `void PackVertices(Span<byte> rawBuffer, ReadOnlySpan<Vector3> vertices, ReadOnlySpan<Vector3> normals, ReadOnlySpan<Vector3> texCoords, ReadOnlySpan<Vector4> colors, ReadOnlySpan<Vector3> tangents)` |  |
| `void UnpackPositions(ReadOnlySpan<byte> rawBuffer, Span<Vector4> positions)` |  |
