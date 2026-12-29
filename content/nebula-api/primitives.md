+++
title = 'Nebula.Primitives'
url = '/nebula/api/primitives/'
summary = '''[`Capsule`](/nebula/api/primitives/#capsule), [`Cone`](/nebula/api/primitives/#cone), [`Cuboid`](/nebula/api/primitives/#cuboid), [`Cylinder`](/nebula/api/primitives/#cylinder), [`LineSegment`](/nebula/api/primitives/#linesegment), [`Plane3D`](/nebula/api/primitives/#plane3d), [`Quad2D`](/nebula/api/primitives/#quad2d), [`Sphere`](/nebula/api/primitives/#sphere), [`Terrain3D`](/nebula/api/primitives/#terrain3d)'''
+++

## Capsule {#capsule}

```csharp
public static class Capsule
```

| Member | Description |
| -- | -- |
| `static bool Create(float radius, float height, Span<Vertex3D> vertices, Span<uint> indices, out int verticesLength, out int indicesLength, int stacks = 16, int sectors = 24)` |  |

## Cone {#cone}

```csharp
public static class Cone
```

| Member | Description |
| -- | -- |
| `static bool CreateLine(Span<Vertex3D> vertices, Span<uint> indices, out int verticesLength, out int indicesLength, int circleSegments = 16, int sideLineCount = 4)` | Line cone for GpuPrimitiveTopology.Line: Base circle (XZ plane) 4 side lines from base to apex Local space: base at y = -0.5 apex at y = +0.5 Scale with gizmo params/world matrix in shader. |

## Cuboid {#cuboid}

```csharp
public static class Cuboid
```

| Member | Description |
| -- | -- |
| `static bool Create(Vector3 size, Span<Vertex3D> vertices, Span<uint> indices, out int verticesLength, out int indicesLength, bool invertNormals = false)` |  |
| `static bool CreateLine(Vector3 size, Span<Vertex3D> vertices, Span<uint> indices, out int verticesLength, out int indicesLength)` | Creates a cuboid optimised for GpuPrimitiveTopology.Line (LINE\_LIST) rendering. Uses 8 unique corner vertices and 24 indices representing the 12 wireframe edges. |

## Cylinder {#cylinder}

```csharp
public static class Cylinder
```

| Member | Description |
| -- | -- |
| `static bool Create(float radius, float height, Span<Vertex3D> vertices, Span<uint> indices, out int verticesLength, out int indicesLength, int sectors = 24)` |  |

## LineSegment {#linesegment}

```csharp
public static class LineSegment
```

| Member | Description |
| -- | -- |
| `static bool Create(Vector3 start, Vector3 end, float thickness, Span<Vertex3D> vertices, Span<uint> indices, out int verticesLength, out int indicesLength)` |  |

## Plane3D {#plane3d}

```csharp
public static class Plane3D
```

| Member | Description |
| -- | -- |
| `static bool Create(Vector2 size, Vector3 upDirection, Span<Vertex3D> vertices, Span<uint> indices, out int verticesLength, out int indicesLength, int xSubdivisions = 1, int ySubdivisions = 1, int uvXSubdivisions = 1, int uvYSubdivisions = 1)` |  |

## Quad2D {#quad2d}

```csharp
public static class Quad2D
```

| Member | Description |
| -- | -- |
| `static bool Create(Vector2 size, Span<Vertex2D> vertices, Span<uint> indices, out int verticesLength, out int indicesLength, Vector2? pivot = default, Vector2? uvScale = default)` |  |

## Sphere {#sphere}

```csharp
public static class Sphere
```

| Member | Description |
| -- | -- |
| `static bool Create(Vector3 size, Span<Vertex3D> vertices, Span<uint> indices, out int verticesLength, out int indicesLength, int stacks = 12, int sectors = 24)` |  |

## Terrain3D {#terrain3d}

```csharp
public sealed class Terrain3D
```

| Member | Description |
| -- | -- |
| `Terrain3D(int seed)` |  |
| `float SamplePoint(Vector3 position)` |  |
| `Vector3 SampleAt(Vector3 position)` |  |
