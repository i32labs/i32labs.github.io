+++
title = 'Nebula.Primitives'
url = '/nebula/api/primitives/'
summary = '''[`Capsule`](/nebula/api/primitives/#capsule), [`Cone`](/nebula/api/primitives/#cone), [`Cuboid`](/nebula/api/primitives/#cuboid), [`Cylinder`](/nebula/api/primitives/#cylinder), [`LineSegment`](/nebula/api/primitives/#linesegment), [`Plane3D`](/nebula/api/primitives/#plane3d), [`Quad2D`](/nebula/api/primitives/#quad2d), [`Sphere`](/nebula/api/primitives/#sphere), [`Terrain3D`](/nebula/api/primitives/#terrain3d)'''
+++

## Capsule {#capsule}

```csharp
public static class Capsule
```

A cylinder with a half sphere at each end, standing upright. The height includes both ends. This only writes to your own memory, use [`MeshData.Capsule`](/nebula/api/meshing/#meshdata) for a mesh.

| Member | Description |
| -- | -- |
| `static bool Create(float radius, float height, Span<Vertex3D> vertices, Span<uint> indices, out int verticesLength, out int indicesLength, int stacks = 16, int sectors = 24)` |  |

## Cone {#cone}

```csharp
public static class Cone
```

The lines of a cone, for the gizmo. There is no solid version.

| Member | Description |
| -- | -- |
| `static bool CreateLine(Span<Vertex3D> vertices, Span<uint> indices, out int verticesLength, out int indicesLength, int circleSegments = 16, int sideLineCount = 4)` | Line cone for GpuPrimitiveTopology.Line: Base circle (XZ plane) 4 side lines from base to apex Local space: base at y = -0.5 apex at y = +0.5 Scale with gizmo params/world matrix in shader. |

## Cuboid {#cuboid}

```csharp
public static class Cuboid
```

A box with four vertices for each side, so that every edge is sharp. This only writes to your own memory, use [`MeshData.Cuboid`](/nebula/api/meshing/#meshdata) for a mesh.

| Member | Description |
| -- | -- |
| `static bool Create(Vector3 size, Span<Vertex3D> vertices, Span<uint> indices, out int verticesLength, out int indicesLength, bool invertNormals = false)` |  |
| `static bool CreateLine(Vector3 size, Span<Vertex3D> vertices, Span<uint> indices, out int verticesLength, out int indicesLength)` | Creates a cuboid optimised for GpuPrimitiveTopology.Line (LINE\_LIST) rendering. Uses 8 unique corner vertices and 24 indices representing the 12 wireframe edges. |

## Cylinder {#cylinder}

```csharp
public static class Cylinder
```

A closed cylinder, standing upright. This only writes to your own memory, use [`MeshData.Cylinder`](/nebula/api/meshing/#meshdata) for a mesh.

| Member | Description |
| -- | -- |
| `static bool Create(float radius, float height, Span<Vertex3D> vertices, Span<uint> indices, out int verticesLength, out int indicesLength, int sectors = 24)` |  |

## LineSegment {#linesegment}

```csharp
public static class LineSegment
```

A line with a thickness, as a thin box. This isn't finished: [`LineSegment.Create`](/nebula/api/primitives/#linesegment) always returns false and writes no vertices.

| Member | Description |
| -- | -- |
| `static bool Create(Vector3 start, Vector3 end, float thickness, Span<Vertex3D> vertices, Span<uint> indices, out int verticesLength, out int indicesLength)` |  |

## Plane3D {#plane3d}

```csharp
public static class Plane3D
```

A flat rectangle that is only visible from the side it faces. More subdivisions are for shaders that move its vertices. This only writes to your own memory, use [`MeshData.Plane`](/nebula/api/meshing/#meshdata) for a mesh.

| Member | Description |
| -- | -- |
| `static bool Create(Vector2 size, Vector3 upDirection, Span<Vertex3D> vertices, Span<uint> indices, out int verticesLength, out int indicesLength, int xSubdivisions = 1, int ySubdivisions = 1, int uvXSubdivisions = 1, int uvYSubdivisions = 1)` |  |

## Quad2D {#quad2d}

```csharp
public static class Quad2D
```

A flat rectangle of [`Vertex2D`](/nebula/api/meshing-vertices/#vertex2d), for billboards. This only writes to your own memory, use [`MeshData.Quad`](/nebula/api/meshing/#meshdata) for a mesh.

| Member | Description |
| -- | -- |
| `static bool Create(Vector2 size, Span<Vertex2D> vertices, Span<uint> indices, out int verticesLength, out int indicesLength, Vector2? pivot = default, Vector2? uvScale = default)` |  |

## Sphere {#sphere}

```csharp
public static class Sphere
```

A sphere, or an ellipsoid if the size isn't the same in all directions. This only writes to your own memory, use [`MeshData.Sphere`](/nebula/api/meshing/#meshdata) for a mesh.

| Member | Description |
| -- | -- |
| `static bool Create(Vector3 size, Span<Vertex3D> vertices, Span<uint> indices, out int verticesLength, out int indicesLength, int stacks = 12, int sectors = 24)` |  |

## Terrain3D {#terrain3d}

```csharp
public sealed class Terrain3D
```

Heights for a landscape made of noise. It's mostly flat within 100 units of the origin, with mountains of up to 200 units further out. The same seed always gives the same landscape.

| Member | Description |
| -- | -- |
| `Terrain3D(int seed)` |  |
| `float SamplePoint(Vector3 position)` |  |
| `Vector3 SampleAt(Vector3 position)` |  |
