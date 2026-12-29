+++
title = 'Nebula.Mathematics'
url = '/nebula/api/mathematics/'
summary = '''[`Vector2i`](/nebula/api/mathematics/#vector2i), [`Vector2ui`](/nebula/api/mathematics/#vector2ui), [`Vector3i`](/nebula/api/mathematics/#vector3i), [`Vector3ui`](/nebula/api/mathematics/#vector3ui), [`Vector4i`](/nebula/api/mathematics/#vector4i), [`Vector4ui`](/nebula/api/mathematics/#vector4ui)'''
+++

## Vector2i {#vector2i}

```csharp
public record struct Vector2i
```

Vector2 with signed integer components

| Member | Description |
| -- | -- |
| `Vector2i(int X, int Y)` | Vector2 with signed integer components. `X`: The X component. `Y`: The Y component. |
| `Vector2i(int ui)` |  |
| `int X { get; set; }` | The X component. |
| `int Y { get; set; }` | The Y component. |
| `static Vector2i One { get; }` | Gets a vector whose 2 elements are equal to one. |
| `static Vector2i UnitX { get; }` | Gets the vector (1,0). |
| `static Vector2i UnitY { get; }` | Gets the vector (0,1). |
| `static Vector2i Zero { get; }` | Returns a vector whose 2 elements are equal to zero. |
| `int this[int index] { get; set; }` | Indexer for the components of this vector. `index`: The component to select. Zero based. |
| `static Vector2i operator Addition(Vector2i left, Vector2i right)` |  |
| `static Vector2i operator Subtraction(Vector2i left, Vector2i right)` |  |
| `static Vector2i operator Division(Vector2i left, Vector2i right)` |  |
| `static Vector2i operator Division(Vector2i left, int right)` |  |
| `static Vector2i operator Multiply(Vector2i left, Vector2i right)` |  |
| `static Vector2i operator Multiply(Vector2i left, int right)` |  |

## Vector2ui {#vector2ui}

```csharp
public record struct Vector2ui
```

Vector2 with unsigned integer components

| Member | Description |
| -- | -- |
| `Vector2ui(uint X, uint Y)` | Vector2 with unsigned integer components. `X`: The X component. `Y`: The Y component. |
| `Vector2ui(uint ui)` |  |
| `uint X { get; set; }` | The X component. |
| `uint Y { get; set; }` | The Y component. |
| `static Vector2ui One { get; }` | Gets a vector whose 2 elements are equal to one. |
| `static Vector2ui UnitX { get; }` | Gets the vector (1,0). |
| `static Vector2ui UnitY { get; }` | Gets the vector (0,1). |
| `static Vector2ui Zero { get; }` | Returns a vector whose 2 elements are equal to zero. |
| `uint this[int index] { get; set; }` | Indexer for the components of this vector. `index`: The component to select. Zero based. |
| `static Vector2ui operator Addition(Vector2ui left, Vector2ui right)` |  |
| `static Vector2ui operator Subtraction(Vector2ui left, Vector2ui right)` |  |
| `static Vector2ui operator Division(Vector2ui left, Vector2ui right)` |  |
| `static Vector2ui operator Division(Vector2ui left, uint right)` |  |
| `static Vector2ui operator Multiply(Vector2ui left, Vector2ui right)` |  |
| `static Vector2ui operator Multiply(Vector2ui left, uint right)` |  |

## Vector3i {#vector3i}

```csharp
public record struct Vector3i
```

Vector3 with signed integer components

| Member | Description |
| -- | -- |
| `Vector3i(int X, int Y, int Z)` | Vector3 with signed integer components. `X`: The X component. `Y`: The Y component. `Z`: The Z component. |
| `Vector3i(int ui)` |  |
| `Vector3i(Vector2i value, int z)` |  |
| `int X { get; set; }` | The X component. |
| `int Y { get; set; }` | The Y component. |
| `int Z { get; set; }` | The Z component. |
| `static Vector3i One { get; }` | Gets a vector whose 3 elements are equal to one. |
| `static Vector3i UnitX { get; }` | Gets the vector (1,0,0). |
| `static Vector3i UnitY { get; }` | Gets the vector (0,1,0). |
| `static Vector3i UnitZ { get; }` | Gets the vector (0,0,1). |
| `static Vector3i Zero { get; }` | Returns a vector whose 3 elements are equal to zero. |
| `int this[int index] { get; set; }` | Indexer for the components of this vector. `index`: The component to select. Zero based. |

## Vector3ui {#vector3ui}

```csharp
public record struct Vector3ui
```

Vector3 with unsigned integer components

| Member | Description |
| -- | -- |
| `Vector3ui(uint X, uint Y, uint Z)` | Vector3 with unsigned integer components. `X`: The X component. `Y`: The Y component. `Z`: The Z component. |
| `Vector3ui(uint ui)` |  |
| `Vector3ui(Vector2ui value, uint z)` |  |
| `uint X { get; set; }` | The X component. |
| `uint Y { get; set; }` | The Y component. |
| `uint Z { get; set; }` | The Z component. |
| `static Vector3ui One { get; }` | Gets a vector whose 3 elements are equal to one. |
| `static Vector3ui UnitX { get; }` | Gets the vector (1,0,0). |
| `static Vector3ui UnitY { get; }` | Gets the vector (0,1,0). |
| `static Vector3ui UnitZ { get; }` | Gets the vector (0,0,1). |
| `static Vector3ui Zero { get; }` | Returns a vector whose 3 elements are equal to zero. |
| `uint this[int index] { get; set; }` | Indexer for the components of this vector. `index`: The component to select. Zero based. |

## Vector4i {#vector4i}

```csharp
public record struct Vector4i
```

Vector4 with signed integer components

| Member | Description |
| -- | -- |
| `Vector4i(int X, int Y, int Z, int W)` | Vector4 with signed integer components. `X`: The X component. `Y`: The Y component. `Z`: The Z component. `W`: The W component. |
| `Vector4i(int ui)` |  |
| `Vector4i(Vector2i value, int z, int w)` |  |
| `Vector4i(Vector3i value, int w)` |  |
| `int X { get; set; }` | The X component. |
| `int Y { get; set; }` | The Y component. |
| `int Z { get; set; }` | The Z component. |
| `int W { get; set; }` | The W component. |
| `static Vector4i One { get; }` | Gets a vector whose 4 elements are equal to one. |
| `static Vector4i UnitX { get; }` | Gets the vector (1,0,0,0). |
| `static Vector4i UnitY { get; }` | Gets the vector (0,1,0,0). |
| `static Vector4i UnitZ { get; }` | Gets the vector (0,0,1,0). |
| `static Vector4i UnitW { get; }` | Gets the vector (0,0,0,1). |
| `static Vector4i Zero { get; }` | Returns a vector whose 4 elements are equal to zero. |
| `int this[int index] { get; set; }` | Indexer for the components of this vector. `index`: The component to select. Zero based. |

## Vector4ui {#vector4ui}

```csharp
public record struct Vector4ui
```

Vector4 with unsigned integer components

| Member | Description |
| -- | -- |
| `Vector4ui(uint X, uint Y, uint Z, uint W)` | Vector4 with unsigned integer components. `X`: The X component. `Y`: The Y component. `Z`: The Z component. `W`: The W component. |
| `Vector4ui(uint ui)` |  |
| `Vector4ui(Vector2ui value, uint z, uint w)` |  |
| `Vector4ui(Vector3ui value, uint w)` |  |
| `uint X { get; set; }` | The X component. |
| `uint Y { get; set; }` | The Y component. |
| `uint Z { get; set; }` | The Z component. |
| `uint W { get; set; }` | The W component. |
| `static Vector4ui One { get; }` | Gets a vector whose 4 elements are equal to one. |
| `static Vector4ui UnitX { get; }` | Gets the vector (1,0,0,0). |
| `static Vector4ui UnitY { get; }` | Gets the vector (0,1,0,0). |
| `static Vector4ui UnitZ { get; }` | Gets the vector (0,0,1,0). |
| `static Vector4ui UnitW { get; }` | Gets the vector (0,0,0,1). |
| `static Vector4ui Zero { get; }` | Returns a vector whose 4 elements are equal to zero. |
| `uint this[int index] { get; set; }` | Indexer for the components of this vector. `index`: The component to select. Zero based. |
